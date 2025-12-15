## 1. `Elasticsearch` 도입으로 인한 데이터 이관 (Data Migration)
조회용 DB로 `Elasticsearch`를 도입하게 되면서, 메인 데이터베이스(MySQL)에서 데이터 이관 작업을 진행했습니다.

이 과정을 `전체 색인` 과정이라고 부르기도 합니다.

### 1.1 전체 색인 구조

<img width="460" height="305" alt="전체색인 drawio" src="https://github.com/user-attachments/assets/c9136b87-8a3c-4b7c-96c8-eb18df273e83" />

* input: MySQL로부터 데이터를 가져옵니다.
* filter: 입력 받은 데이터 중 필요한 데이터만 가져옵니다. (Document <-> Entity 매핑)
* output: 필터링 한 데이터를 Elasticsearch에 저장합니다.

### 1.1.1 Bulk API
전체 색인 과정에서 Bulk API를 사용하였습니다.

`Bulk API`는 데이터 CRUD 작업 시에 REST API를 호출해 하나하나 도큐먼트를 요청하는 것이 아닌, `BULK`로 한 번에 요청하는 것을 의미합니다.

데이터 색인 속도를 높이기 위해서 1000개의 데이터를 묶어서 한 번에 저장이 되도록 했습니다.

### 1.2 부분 색인
Elasticsearch 동기화 과정은 전체 색인 뿐만 아니라 부분 색인 과정도 필수적입니다.

부분 색인이란, 상품 생성, 수정, 삭제와 같은 작업으로 발생한 변경 사항을 Elasticsearch에도 동기화 해주는 작업을 의미합니다.

초기 모놀로식 서버에서는 `Spring Event`를 이용하여 실시간 부분 색인을 구현하였습니다.

하지만 이후 검색 서버를 분리하여 `Kafka`를 이용하여 실시간 부분 색인을 구현하였습니다.

### 1.2.1 부분 색인 구조
<img width="601" height="70" alt="부분색인 drawio" src="https://github.com/user-attachments/assets/afad317f-ff58-48e2-973a-819f50d5cfa6" />

## 2. 성능 테스트
