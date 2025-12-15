## 1. 3차 성능 개선 배경
2차 성능 개선을 통해 다음과 같은 구조적 개선을 수행했습니다.
- Reader JOIN 구조 분리
- Hibernate Batch Insert 옵션 활성화
- Processor 내부 캐싱 적용
- 대량 Update 구조 개선
- 중복 인덱스 제거 및 Cursor Scan 전용 인덱스 유지  

이를 통해 배치 실행 시간은 수 시간 -> 수십 분 단위로 감소했지만,
데이터 규모가 100만 건 이상으로 증가하는 환경에서 여전히 다음과 같은 문제가 남아있었습니다.
- `settlementCreateStep` 실행 시간이 수십 분 ~ 1시간
- 실행 시점에 따라 성능 편차가 크게 발생
- SLA(10초)를 구조적으로 만족하기 어려운 상태  

이 시점에서 문제는 더 이상 쿼리 튜닝이나 배치 설정 문제가 아닌 JPA Hibernate 기반 쓰기 구조 자체의 한계라고 판단하게 되었습니다. 
## 2. ORM 기반 쓰기 구조란?
ORM(Object-Relational Mapping)은 객체와 관계형 데이터베이스 테이블을 매핑하여 객체 중심으로 데이터를 다룰 수 있게 해주는 기술입니다.  
Spring + JPA + Hibernate 환경에서의 ORM 기반 쓰기 구조는 다음 흐름을 전제로 동작합니다.  
1. 엔티티 객체 생성
2. 영속성 컨텍스트에 등록
3. 엔티티 상태 관리 (Managed)
4. 트랜잭션 종료 시 Dirty Checking 수행
5. 변경 감지 후 SQL 생성
6. flush → DB 반영  

즉, 쓰기 작업 하나하나가 엔티티 생명주기 관리 비용을 동반합니다.
### 2.1 ORM 기반 쓰기의 장점과 전제 조건
ORM 기반 쓰기는 일반적인 서비스 로직에서는 매우 강력합니다. 
- 객체 중심 도메인 설계
- 연관관계 자동 정리
- 트랜잭션 단위 정합성 보장  

다만 이러한 장점은 **엔티티 단위의 상태 관리와 변경 추적이 의미 있는 경우**를 전제로 합니다.
## 3. Batch Insert의 실제 동작 방식 이해
Hibernate의 Batch Insert는 다음과 같은 특징을 가집니다.
### 3.1 Batch Insert란?
- 여러 개의 INSERT SQL을 네트워크 단위로 묶어서 전송
- SQL 실행 횟수는 줄어듬
- 엔티티 생명주기 자체는 그대로 유지  

즉, Batch Insert를 적용해도 다음 작업은 여전히 발생합니다.
- 엔티티 생성
- 영속성 컨텍스트 등록
- Dirty Checking
- flush / clear 타이밍 관리
- 1차 캐시 메모리 점유
### 3.2 정산 배치와의 구조적 불일치
정산 배치는 다음과 같은 특성을 가집니다.
- 읽기 -> 계산 -> 대량 쓰기 중심
- 엔티티 상태 변경이나 트래킹이 필요 X
- 단방향 데이터 생성 파이프라인  

하지만 Hibernate Batch Insert는 여전히 엔티티 중심 CRUD 모델 위에서 동작했습니다.  
즉, 정산 배치의 성격과 ORM의 추상화 모델이 근본적으로 맞지 않았습니다.  
이로 인해 쓰기 성능은 데이터 규모가 증가할수록 악화되었습니다. 
## 4. Batch Insert가 SLA를 만족하지 못한 이유
Batch Insert는 SQL 전송 횟수를 줄이는 데에는 효과적이었지만, 엔티티 생성, 영속성 컨텍스트 관리, Dirty Checking과 같은 ORM 내부 비용은 그대로 유지되었습니다.  
그 결과, 처리 데이터가 증가할수록 flush 시점에 비용이 집중되었고, GC 및 메모리 상태에 따라 실행 시간이 크게 요동치는 현상이 발생했습니다.  
즉, Batch Insert는 평균 성능은 개선했지만, 정산 배치에서 가장 중요한 SLA 안정성 문제를 해결하지는 못했습니다.
### 4.1 성능 병목 요약
SLA 모니터링 결과 병목은 명확히 `settlementCreateStep`에 집중되어 있었습니다.
- Insert 쿼리는 Batch로 묶여있음
- 엔티티 관리 비용은 누적
- flush 시점마다 GC 압박 증가
- 트랜잭션 메모리 점유 시간 증가
### 4.2 IDENTITY 제거 이후에도 남은 문제
2차 개선에서 다음과 같은 조치를 수행했습니다.
- GenerationType.IDENTITY 제거
- UUID 기반 PK 전환
- Hibernate.jdbc.batch_size 활성화  

그럼에도 불구하고, 
- 엔티티 생성 비용
- persistence context 관리 비용
- dirty checking 비용  
은 제거되지 않았고, 100만 건 이상에서의 SLA를 안정적으로 만족하지 못했습니다.
## 5. 전환 결정 - Batch Insert -> Bulk Insert
이 시점에서 다음과 같은 결론에 도달했습니다. 
> 정산 배치는 더 이상 ORM 기반 쓰기 구조로 최적화할 수 없다.
## 6. Bulk Insert란 무엇인가?
Bulk Insert는 다음과 같은 특징을 가집니다.
- 엔티티 미사용
- 영속성 컨텍스트 미개입
- Dirty Checking 없음
- SQL을 직접 제어
- 실행 시간 예측 가능  

즉, 순수한 데이터 쓰기에만 집중하는 방식입니다. 
## 7. 적용 방식
### 7.1 JdbcTemplate 기반 Bulk Insert
``` java
@Repository
@RequiredArgsConstructor
public class SettlementBulkRepository {
    private final JdbcTemplate jdbc;
    public void bulkInsert(List<? extends Settlement> list) {
        if (list.isEmpty()) return;

        jdbc.batchUpdate(
                "INSERT INTO settlement(" +
                        "settlement_id, order_id, user_id, settlement_status, " +
                        "sales_amount, fee, vat, refund_amount, settlement_amount, settlement_date" +
                        ") VALUES (?, ?, ?, ?, ?, ?, ?, ?,?, ?)" +
                        "ON DUPLICATE KEY UPDATE " + "settlement_id = settlement_id",
                list,
                1000,
                (ps, s) -> {

                    ps.setBytes(1, uuidToBytes(s.getSettlementId())); // 신규 추가
                    ps.setLong(2, s.getOrderId());
                    ps.setLong(3, s.getUserId());
                    ps.setString(4, s.getSettlementStatus());
                    ps.setBigDecimal(5, s.getSalesAmount());
                    ps.setBigDecimal(6, s.getFee());
                    ps.setBigDecimal(7, s.getVat());
                    ps.setBigDecimal(8, s.getRefundAmount());
                    ps.setBigDecimal(9, s.getSettlementAmount());
                    ps.setTimestamp(10, Timestamp.valueOf(s.getSettlementDate()));
                }
        );
    }
    private byte[] uuidToBytes(UUID uuid) {
        ByteBuffer buf = ByteBuffer.wrap(new byte[16]);
        buf.putLong(uuid.getMostSignificantBits());
        buf.putLong(uuid.getLeastSignificantBits());
        return buf.array();
    }
}
```
- DTO -> SQL 직접 매핑
- Batch Size 제어
- flush 제거  

위 구조에서는 Settlement 엔티티를 영속화하지 않고,
정산 계산이 완료된 결과만을 DTO 성격의 객체로 전달받아
JdbcTemplate을 통해 직접 INSERT를 수행합니다.  
이 객체는 엔티티가 아닌 순수 데이터 전달용 객체로, 영속성 컨텍스트와 완전히 분리된 상태로 처리됩니다.

## 8. 개선 결과
Bulk Insert 전환 이후 다음과 같은 변화가 발생했습니다.
- 실행 시간 편차 제거
- Step별 실행 시간 안정화
- 100만 건 이상에서도 SLA 안정적 만족
- 배치 실행 시간 예측 가능  
> 즉, 성능이 안정적이 되었습니다.  

이는 엔티티 생명주기 관리 비용과 flush 타이밍에 따른 변동성이 제거되었기 때문입니다.
## 9. 최종 결론 
> ORM을 버린 것이 아니라 ORM이 잘 맞는 영역과 잘 맞지 않는 영역을 분리
- 조회: JPA / QueryDSL
- 계산: 도메인 로직
- 쓰기: JDBC Bulk Insert  
정산 배치라는 문제의 특성에 맞게 기술을 선택하고 구조를 재설계한 과정이 이번 성능 개선의 가장 중요한 부분이었습니다.