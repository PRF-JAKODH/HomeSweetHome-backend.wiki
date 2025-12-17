## 1. 조회 성능 개선기
정산 조회 API는 판매자 화면에서 가장 빈번하게 호출되는 API로,  
일 / 주 / 월 / 연도별 정산 내역과 통계 정보를 동시에 제공해야 했습니다. 
정산 조회는 단순한 SELECT가 아니라 다음과 같은 특성을 가집니다.
- 날짜 RANGE 기반 조회
- 다수의 JOIN
- COUNT, SUM 기반 통계 쿼리 포함
- 동일 조건 조회의 반복 발생  

그 결과, 트래픽이 증가할 수록 응답 지연 -> DB Connection Pool 고갈 -> 요청 실패가 연쇄적으로 발생했습니다.  
본 문서는 정산 조회 API를 기준으로, 성능 병목을 분석하고, Redis 캐싱을 통해 개선한 과정을 정리한 문서입니다.

## 2. 기존 정산 조회 구조
정산 조회 API는 다음과 같은 흐름으로 동작하고 있었습니다.
1. 정산 목록 조회
2. 동일 조건으로 COUNT 쿼리 실행
3. 통계 정보 계산을 위한 추가 쿼리 실행  

즉, **하나의 요청당 최소 3 ~ 4개의 DB 쿼리가 실행**되는 구조였습니다.

### 2.1 기존 구조의 특징
- 모든 요청이 DB 직접 조회
- Pageable 사용으로 인해 COUNT(*) + CONTENT 쿼리 동시 실행
- 일 / 주 / 월 / 연 조회가 동시에 들어요면 DB 부하 급증
- 동일 조건 조회가 반복되어도 매번 동일 쿼리 재실행

## 3. 문제 증상
### 3.1 실제 장애 징후
``` yaml
checks_total.......: 20873  69.062219/s
checks_succeeded...: 21.56% 4502 out of 20873
checks_failed......: 78.43% 16371 out of 20873

✓ monthly status 200
✓ yearly status 200
✗ daily status 200
  ↳  0% — ✓ 0 / ✗ 14940
✗ weekly status 200
  ↳  0% — ✓ 0 / ✗ 1431

HTTP
http_req_duration..............: avg=1.56s    min=6.81ms med=1.03s   max=20.64s p(90)=1.86s    p(95)=8.74s
  { expected_response:true }...: avg=115.15ms min=6.81ms med=84.26ms max=1.3s   p(90)=231.71ms p(95)=325.43ms
http_req_failed................: 78.43% 16371 out of 20873
http_reqs......................: 20873  69.062219/s

EXECUTION
dropped_iterations.............: 1630   5.393159/s
iteration_duration.............: avg=1.56s    min=6.88ms med=1.03s   max=20.64s p(90)=1.86s    p(95)=8.74s
iterations.....................: 20873  69.062219/s
vus............................: 1      min=1              max=157
vus_max........................: 191    min=100            max=191

NETWORK
data_received..................: 12 MB  40 kB/s
data_sent......................: 9.2 MB 30 kB/s
```
- 응답 시간 p95 기준 최대 60초
- 요청 실패율 최대 75%
- k6 테스트 중 dropped iteration 대량 발생
- Docker 내 MySQL `SHOW FULL PROCESSLIST` 확인 시 대기 쿼리 폭증
- Hikari Connection Pool 고갈  

## 4. 문제 원인 분석
### 4.1 모든 조회가 DB 직접 호출
- 동일한 날짜 범위
- 동일한 판매자
- 동일한 정산 상태  
-> 조건이 같아도 매번 DB 조회
### 4.2 통계 계산 로직의 중복 DB 접근
``` java
public SettlementStats calculateStats(
        Long userId,
        LocalDate startDate,
        LocalDate endDate
) {
    LocalDateTime start = startDate.atStartOfDay();
    LocalDateTime end = endDate.plusDays(1).atStartOfDay();

    SettlementStatsDto stats =
            settlementRepository.findStats(userId, start, end);

    long totalCount = stats.totalCount();
    long completedCount = stats.completedCount();

    double completedRate = totalCount == 0
            ? 0.0
            : Math.round((completedCount * 1000.0 / totalCount)) / 10.0;

    return new SettlementStats(totalCount, completedCount, completedRate);
}
```

`calculateStats()` 내부에서 
- 총 건수
- 완료 건수
- 금액 합계  
등을 위해 3 ~ 4회의 쿼리가 추가로 실행됨  
-> 조회 트래픽 X 통계 쿼리 수만큼 DB 부하 증폭  
### 4.3 Pageable + RANGE 쿼리의 구조적 한계 
- COUNT(*) RANGE 쿼리는 매우 비용이 큼
- LIMIT + ORDER BY 역시 인덱스 미스 시 큰 비용 발생
- 조회량 증가시 성능이 급격히 붕괴  
### 4.4 정산 데이터 특성과 불일치
- 10초 단위 배치로만 변경
- 그 사이의 값은 변하지 않음
- 조회 빈도는 매우 높음  

-> 매 요청마다 DB 조회를 할 필요가 전혀 없음!

## 5. 개선 방향 - Redis 캐싱 도입
### 5.1 Redis 캐싱을 선택한 이유
1. DB 반복 조회 부하 제거
2. 동일 조건 조회가 반복되는 UI 패턴
3. 정산 데이터는 10초단위로만 변경
4. 대규모 RPS 상황에서 DB 보호 필요
### 5.2 캐싱 전략
- 캐싱 대상: 정산 조회 결과 + 통계 정보
- Key
`settlement:{userId}:{period}:{dateRange}:{status}:{page}`

## 6. 기술적 이슈와 해결
### 6.1 Page 객체 캐싱 문제
- PageImpl을 Redis(JSON)로 직렬화시
- 역직렬화 과정에서 LinkedHashMap으로 깨짐
- ClassCastException 발생  

### 6.2 해결 방안
- Page 전체를 캐싱하지 않음
- CONTENT(list) + meta 정보 분리
- Redis에는 content만 저장
- API 응답 시 Page 객체 재조립

### 6.3 Projection 기반 통계 DTO 적용
기존에는 Entity 대신 Projection 인터페이스로 처리했습니다.
``` java
public interface SettlementStatsProjection {
    Long getTotalCount();
    Long getCompletedCount();
}
```
실제 데이터가 없는 경우 다음과 같은 오류가 발생했습니다.
``` sql
Null return value from advice does not match primitive return type
SettlementStatsProjection.getTotalCount() returned null
```
문제 원인
- DB 집계 결과가 null인 경우
- AOP/Proxy 계층에서 예외 발생

### 6.4 DTO기반 통계 구조로 전환
``` java
public record SettlementStatsDTO (
     long totalCount,
     long completedCount
){}
```
개선 효과  
- null 반환 이슈 제거
- Redis 직렬화/역직렬화 안정성 확보
- 통계 데이터 캐싱에 적합한 구조로 개선  
## 7. 개선 결과
### 7.1 성능 비교
항목 | 개선 전 | 개선 후
-- | -- | --
p95 응답 시간 | 최대 60초 | 30ms
실패율 | 최대 75% | 0%
RPS | 6~8/s | 75/s 이상 안정
DB Connection | 고갈 | 안정
Dropped Iteration | 다수 | 없음

### 7.2 Redis 캐싱 적용 후
``` yaml
checks_total.......: 22503   75.004625/s
checks_succeeded...: 100.00% 22503 out of 22503
checks_failed......: 0.00%   0 out of 22503

✓ monthly status 200
✓ yearly status 200
✓ daily status 200
✓ weekly status 200

HTTP
http_req_duration..............: avg=21.18ms min=10.76ms med=18.41ms max=1.37s p(90)=25.63ms p(95)=30.03ms
  { expected_response:true }...: avg=21.18ms min=10.76ms med=18.41ms max=1.37s p(90)=25.63ms p(95)=30.03ms
http_req_failed................: 0.00%  0 out of 22503
http_reqs......................: 22503  75.004625/s

EXECUTION
iteration_duration.............: avg=21.34ms min=10.81ms med=18.55ms max=1.37s p(90)=25.83ms p(95)=30.25ms
iterations.....................: 22503  75.004625/s
vus............................: 1      min=1          max=12
vus_max........................: 100    min=100        max=100

NETWORK
data_received..................: 21 MB  70 kB/s
data_sent......................: 9.9 MB 33 kB/s
```

## 8. 최종 결론
- 정산 조회는 DB 조회 중심 구조에 적합하지 않은 영역
- 데이터 변경 주기와 조회 패턴을 고려한 Redis 캐싱이 필수
- 캐싱 + DTO 기반 구조 전환으로  
  - 성능
  - 안정성
  - SLA(p95 < 1500ms)  
를 모두 만족
