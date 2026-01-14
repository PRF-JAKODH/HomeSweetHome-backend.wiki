## 1. 정산 배치 성능 개선기
이번 프로젝트에서 정산 도메인을 담당하며, 대량 주문 환경에서의 정산 배치 성능 개선을 주요 과제로 삼았습니다.  
정산은 단순 조회가 아니라 
- 대량 주문 데이터 처리
- 금액 정합성 보장
- SLA*(10초) 만족  
_*SLA(Service Level Agreement): 시스템이 반드시 만족해야 하는 최소 성능 기준_

이라는 요구사항을 동시에 충족해야 하는 영역이었고, 기존 구조에서는 트래픽 증가 시 심각한 성능 및 안정성 문제가 발생했습니다.  
본 문서는 정산 배치를 기준으로 진행한 성능 분석과 개선 과정을 정리한 내용입니다. 
## 2. 기존 정산 배치 구조  
기존 정산 배치는 **일반적인 JPA 기반**의 `ItemReader`를 사용하여 정산 대상 주문을 한 번에 조회한 뒤, `ListItemReader`를 통해 주문을 하나씩 처리하는 구조였습니다.  
``` java 
@Component
@StepScope
@RequiredArgsConstructor
public class SettlementCreateReader implements ItemReader<Order> {

    private final SettlementRepository settlementRepository;

    @Value("#{jobParameters['cutoff']}")
    private String cutoffString;

    private ListItemReader<Order> orderListItemReader;

    @Override
    public Order read() {
        if (orderListItemReader == null) {
            LocalDateTime cutoff = LocalDateTime.parse(cutoffString);
            List<Order> orders =
                settlementRepository.findUnSettlementOrders(
                    OrderStatus.COMPLETED, cutoff
                );
            orderListItemReader = new ListItemReader<>(orders);
        }
        return orderListItemReader.read();
    }
}

```  
이후 `ListItemReader`가 내부 리스트를 순회하며 Order 엔티티를 하나씩 반환하는 방식으로 배치가 수행되었습니다.
## 3. 기존 구조의 문제점
### 3.1 실행 시간 및 메모리 문제
- 배치 실행 시간 1시간 이상 소요
- Java Heap 메모리 부족
- 대량 주문 환경에서 배치 정상 완료 불가
<img width="549" height="250" alt="batchrun" src="https://github.com/user-attachments/assets/8fd72a98-fad7-4b65-9b8b-2ab942ec39f7" />

<img width="369" height="94" alt="image (1)" src="https://github.com/user-attachments/assets/e0691dc6-4250-46ef-9edd-fef1f117055c" /><br/>
### 3.2 문제 원인
- Reader 단계에서 전체 데이터 로딩
- Offset 기반 조회로 페이지 후반부 성능 급락
- 영속성 컨텍스트 과도한 유지  
**-> 대량 데이터를 전제로 한 배치 구조로는 부적합**  
## 4. 1차 - ZeroOffsetItemReader 도입  
### 4.1 개선 방향  
기존 구조의 문제는 **너무 많은 데이터를 한 번에 읽는다**는 점이었습니다.  
이를 해결하기 위해 **Offset 기반 조회를 제거**하고, **ID 기반 Cursor 방식인 ZeroOffsetItemReader**를 도입했습니다.  
- 마지막으로 처리한 ID 이후 데이터만 조회
- chunk 단위로 필요한 데이터만 로딩
- Reader 단계 메모리 사용량 최소화  
### 4.2 개선 결과
- Reader 단계 메모리 안정화
- 배치 실행 시간: 시간 단위 -> 분 단위
- 대량 주문 데이터 처리 가능 구조 확보 
## 5. 1차 개선 이후 발생한 문제
ZeroOffsetItemReader 도입 이후, Processor 단계에서 다음과 같은 오류가 발생했습니다.

```
Rollback for RuntimeException: org.hibernate.LazyInitializationException: failed to lazily initialize a collection of role: com.homesweet.homesweetback.domain.order.entity.Order.orderItems: could not initialize proxy - no Session
[2025-12-03 08:56:32] ERROR [Test worker] c.h.h.d.s.b.l.SettlementChunkListener    - Chunk Error
[2025-12-03 08:56:32] DEBUG [Test worker] o.s.b.repeat.support.RepeatTemplate      - Handling exception: org.hibernate.LazyInitializationException, caused by: org.hibernate.LazyInitializationException: failed to lazily initialize a collection of role: com.homesweet.homesweetback.domain.order.entity.Order.orderItems: could not initialize proxy - no Session
```
### 5.1 발생 지점
<img width="635" height="113" alt="image" src="https://github.com/user-attachments/assets/a02e1350-7e17-4f56-9fbf-93702fc55e82" /><br/>
### 5.2 원인 분석 - Spring Batch와 Lazy Loading
Spring Batch의 Chunk 기반 실행 구조에서는 Reader -> Processor -> Writer가 동일한 영속성 컨텍스트를 공유하지 않습니다.
- Reader 시점에서 조회된 Order 엔티티는 Processor 시점에 detached 상태
- Processor에서 Lazy 연관 관계 접근 시 Hibernate는 Proxy 초기화 시도, 이미 Session 종료 -> 예외 발생  
**-> Batch에서는 Lazy Loading 체인 방식이 동작하지 않음**
## 6. 1차 개선의 해결 전략
### 6.1 DTO 기반 처리 구조 전환
Reader 단계에서 엔티티 대신에 **정산 생성에 필요한 데이터만 Flat한 DTO**로 조회하도록 변경했습니다.  
``` java
public record SettlementCreateDto(
    Long orderId,
    Long sellerId,
    Long totalAmount,
    BigDecimal refundAmount,
    BigDecimal feeRate,
    BigDecimal vatRate,
    LocalDateTime orderedAt
) {}
```
- Processor에서 Lazy 접근 제거
- 엔티티 의존성 최소화
### 6.2 최종 개선 코드
``` java
@StepScope
@RequiredArgsConstructor
public class ZeroOffsetItemReader implements ItemReader<SettlementCreateDto> {
    private final CustomSettlementRepository customSettlementRepository;
    private final LocalDateTime cutoff;
    private final MeterRegistry meterRegistry;

    private static final int PAGE_SIZE = 1000;

    private boolean initialized = false;
    private Long lastId = 0L;

    private List<SettlementCreateDto> buffer = new ArrayList<>();
    private int bufferIdx = 0;

    public ZeroOffsetItemReader(
            @Value("#{jobParameters['cutoff']}") String cutoffString,
            CustomSettlementRepository customSettlementRepository,
            MeterRegistry meterRegistry
    ) {
        this.customSettlementRepository = customSettlementRepository;
        LocalDateTime parsed = LocalDateTime.parse(cutoffString);
        this.cutoff = parsed.withNano(0);
        this.meterRegistry = meterRegistry;

    }

    @Override
    @Transactional(readOnly = true)
    public SettlementCreateDto read() {
        long start = System.currentTimeMillis();

        try {
            if (!initialized) {
                log.info("[ZeroOffsetItemReader] 최초 실행 cutoff={}", cutoff);
                initialized = true;
            }

            if (bufferIdx >= buffer.size()) {
                fillBuffer();
                if (buffer.isEmpty()) {
                    return null;
                }
            }

            SettlementCreateDto dto = buffer.get(bufferIdx++);
            meterRegistry.counter("batch_reader_item_count").increment();

            return dto;

        } finally {
            long duration = System.currentTimeMillis() - start;
            meterRegistry.timer("batch_reader_read_duration",
                            Tags.of("reader", "ZeroOffsetItemReader"))
                    .record(duration, java.util.concurrent.TimeUnit.MILLISECONDS);
        }
    }

    private void fillBuffer() {
        long startFill = System.currentTimeMillis();
        try {
            // 1) ID 조회 시간 측정
            long startIds = System.currentTimeMillis();
            List<Long> ids = customSettlementRepository.findUnsettledOrderIds(
                    OrderStatus.COMPLETED,
                    cutoff,
                    lastId,
                    PAGE_SIZE
            );
            log.info("ids={}",ids.toString());
            long idDuration = System.currentTimeMillis() - startIds;
            meterRegistry.timer("batch_reader_query_ids_duration",
                            Tags.of("reader", "ZeroOffsetItemReader"))
                    .record(idDuration, java.util.concurrent.TimeUnit.MILLISECONDS);


            if (ids.isEmpty()) {
                buffer = List.of();
                return;
            }

            // 2) JOIN 조회 시간 측정
            long startJoin = System.currentTimeMillis();
            buffer = customSettlementRepository.findOrdersByIds(ids);
            long joinDuration = System.currentTimeMillis() - startJoin;
            meterRegistry.timer("batch_reader_query_join_duration",
                            Tags.of("reader", "ZeroOffsetItemReader"))
                    .record(joinDuration, java.util.concurrent.TimeUnit.MILLISECONDS);


            // cursor 업데이트
            lastId = ids.get(ids.size() - 1);
            bufferIdx = 0;

            log.info("[ZeroOffsetItemReader] Loaded chunk: size={} lastId={}", buffer.size(), lastId);

            // buffer size gauge 기록
            meterRegistry.gauge(
                    "batch_reader_buffer_size",
                    Tags.of("reader", "zero_offset"),
                    buffer,
                    List::size
            );


        } finally {
            long duration = System.currentTimeMillis() - startFill;
            meterRegistry.timer("batch_reader_buffer_load_duration",
                            Tags.of("reader", "ZeroOffsetItemReader"))
                    .record(duration, java.util.concurrent.TimeUnit.MILLISECONDS);
        }
    }
}
```
### 6.2 엔티티가 필요한 경우
- Processor에서 **getReferenceById()** 사용
- Proxy를 이용해 FK 연결만 수행하고, 불필요한 엔티티 조회 및 Lazy Loading 방지
### 6.3 의도적으로 선택하지 않은 방법
- **Fetch Join**: 대량 배치에는 부적합(메모리 사용량 급증)
- **Hibernate.initialize()**: 예외는 회피가 가능하나 성능 악화
## 7. 1차 개선 이후 남은 한계
ZeroOffsetItemReader와 DTO 기반 처리 구조를 적용하면서, Reader 단계의 메모리 사용량과 Lazy Loading 문제는 해결할 수 있었습니다.  
그러나 데이터 규모가 100만 건 이상으로 증가하는 경우, 배치 실행 시간이 특정 Step에서 급증하며 정산 배치 SLA(10초)를 안정적으로 만족하지 않았습니다.  
특히, 정산 생성 및 일·주·월·연별 집계 단계에서 실행 시간이 데이터 분포 및 실행 시점에 따라 편차를 보였으며, 일부 Step에서는 SLA를 초과하는 케이스가 반복적으로 발생했습니다.  
이는 단순히 조회 구조 개선만으로는 해결되지 않는 Writer 및 집계 로직 전반에 추가적인 병목이 존재함을 의미했으며, 이에 따라 2차 성능 개선 단계로 문제 범위를 확장하게 되었습니다.
