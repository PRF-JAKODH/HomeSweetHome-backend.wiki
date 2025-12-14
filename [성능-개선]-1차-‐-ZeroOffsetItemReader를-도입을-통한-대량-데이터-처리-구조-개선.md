## 1. 정산 배치 성능 개선기
이번 프로젝트에서 정산 도메인을 담당하며, 대량 주문 환경에서의 정산 배치 성능 개선을 주요 과제로 삼았습니다.  
정산은 단순 조회가 아니라 
- 대량 주문 데이터 처리
- 금액 정합성 보장
- SLA(10초) 만족

이라는 요구사항을 동시에 충족해야하는 영역이었고, 기존 구조에서는 트래픽 증가 시 심각한 성능 및 안정성 문제가 발생했습니다.  
본 문서는 정산 배치를 기준으로 진행한 성능 분석과 개선 과정을 정리한 내용입니다. 
## 2. 기존 정산 배치 구조  
기존 정산 배치는 **일반적인 JPA 기반**의 `ItemReader`를 사용하여 정산 대상 주문을 한 번에 조회한 뒤, `ListItemReader`를 통해 주문을 하나씩 처리하는 구조였습니다.  
``` java 
List<Order> unSettledOrders = settlementRepository.findUnSettlementOrders(OrderStatus.COMPLETED, cutoff);
orderListItemReader = new ListItemReader<>(unSettledOrders);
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
이를 해결하기 위해 **Offset기반 조회를 제거**하고, **ID기반 Cursor 방식인 ZeroOffsetItemReader**을 도입했습니다.  
- 마지막으로 처리한 ID 이후 데이터만 조회
- chunk 담위로 필요한 데이터만 로딩
- Reader 단계 메모리 사용량 최소화  
### 4.2 개선 결과
- Reader 단계 메모리 안정화
- 배치 실행 시간 시간 -> 분 단위
- 대량 주문 데이터 처리 가능 구조 확보 
## 5. 1차 개선 이후 발생한 문제
ZeroOffsetItemReader 도입 이후, Processor 단계에서 다음과 같은 오류가 발생했습니다.

```
Rollback for RuntimeException: org.hibernate.LazyInitializationException: failed to lazily initialize a collection of role: com.homesweet.homesweetback.domain.order.entity.Order.orderItems: could not initialize proxy - no Session
[2025-12-03 08:56:32] ERROR [Test worker] c.h.h.d.s.b.l.SettlementChunkListener    - Chunk Error
[2025-12-03 08:56:32] DEBUG [Test worker] o.s.b.repeat.support.RepeatTemplate      - Handling exception: org.hibernate.LazyInitializationException, caused by: org.hibernate.LazyInitializationException: failed to lazily initialize a collection of role: com.homesweet.homesweetback.domain.order.entity.Order.orderItems: could not initialize proxy - no Session
```
### 발생 지점
<img width="635" height="279" alt="order" src="https://github.com/user-attachments/assets/d79656ac-ae28-49b9-bad8-1fd120b0d5d8" /><br/>
## 6. 원인 분석
### Spring Batch와 Lazy Loading
Spring Batch의 Chunk 기반 실행 구조에서는 Reader -> Processor -> Writer가 동일한 영속성 컨텍스트를 공유하지 않습니다.
- Reader 시점에서 조회된 Order 엔티티는 Processor 시점에 detached 상태
- Processor에서 Lazy 연관 관계 접근 시 Hibernate는 Proxy 초기화 시도, 이미 Session 종료 -> 예외 발생  
**-> Batch에서는 Lazy Loading 체인 방식이 동작하지 않음**
## 7. 1차 개선의 해결 전략
### 7.1 DTO 기반 처리 구조 전환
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

