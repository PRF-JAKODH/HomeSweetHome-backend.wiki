## 1. 정산 배치 성능 개선기
이번 프로젝트에서 정산 도메인을 담당하며, 대량 주문 환경에서의 정산 배치 성능 개선을 주요 과제로 삼았습니다.  
정산은 단순 조회가 아니라 
- 대량 주문 데이터 처리
- 금액 정합성 보장
- SLA(10초) 만족

이라는 요구사항을 동시에 충족해야하는 영역이었고, 기존 구조에서는 트래픽 증가 시 심각한 성능 및 안정성 문제가 발생했습니다.  
본 문서는 정산 배치를 기준으로 진행한 성능 분석과 개선 과정을 정리한 내용입니다. 
## 2. 기존 정산 배치 구조  
기존 정산 배치는 **일반적인 JPA 기반의 `ItemReader`**를 사용하여 정산 대상 주문을 한 번에 조회한 뒤, `ListItemReader`를 통해 주문을 하나씩 처리하는 구조였습니다.
`List<Order> unSettledOrders = settlementRepository.findUnSettlementOrders(OrderStatus.COMPLETED, cutoff);
orderListItemReader = new ListItemReader<>(unSettledOrders);`  
이후 `ListItemReader`가 내부 리스트를 순회하며 Order 엔티티를 하나씩 반환하는 방식으로 배치가 수행되었습니다.
## 3. 기존 구조의 문제점
### 3-1. 실행 시간 및 메모리 문제
- 배치 실행 시간 1시간 이상 소요
- Java Heap 메모리 부족
- 대량 주문 환경에서 배치 정상 완료 불가
<img width="549" height="250" alt="batchrun" src="https://github.com/user-attachments/assets/8fd72a98-fad7-4b65-9b8b-2ab942ec39f7" />

<img width="369" height="94" alt="image (1)" src="https://github.com/user-attachments/assets/e0691dc6-4250-46ef-9edd-fef1f117055c" />
