## 1. Elasticsearch 도입으로 인한 데이터 이관 (Data Migration)
조회용 DB로 `Elasticsearch`를 도입하게 되면서, 메인 데이터베이스(MySQL)에서 데이터 이관 작업을 진행했습니다.

이 과정을 `전체 색인` 과정이라고 부르기도 합니다.

### 1.1 전체 색인 구조

<img width="460" height="305" alt="전체색인 drawio" src="https://github.com/user-attachments/assets/c9136b87-8a3c-4b7c-96c8-eb18df273e83" />

* input: MySQL로부터 데이터를 가져옵니다.
* filter: 입력 받은 데이터 중 필요한 데이터만 가져옵니다. (Document <-> Entity 매핑)
* output: 필터링 한 데이터를 Elasticsearch에 저장합니다.

### 1.1.1 Bulk API
전체 색인 과정에서 `Bulk API`를 사용하였습니다.

`Bulk API`는 데이터 CRUD 작업 시에 REST API를 호출해 하나하나 도큐먼트를 요청하는 것이 아닌, `BULK`로 한 번에 요청하는 것을 의미합니다.

데이터 색인 속도를 높이기 위해서 1000개의 데이터를 묶어서 한 번에 저장이 되도록 했습니다.

### 1.2 부분 색인
Elasticsearch 동기화 과정은 전체 색인 뿐만 아니라 부분 색인 과정도 필수적입니다.

부분 색인이란, 상품 생성, 수정, 삭제와 같은 작업으로 발생한 변경 사항을 Elasticsearch에도 동기화 해주는 작업을 의미합니다.

초기 모놀로식 서버에서는 `Spring Event`를 이용하여 실시간 부분 색인을 구현하였습니다.

하지만 이후 검색 서버를 분리하여 `Kafka`를 이용하여 실시간 부분 색인을 구현하였습니다.

### 1.2.1 부분 색인 구조
<img width="601" height="70" alt="부분색인 drawio" src="https://github.com/user-attachments/assets/afad317f-ff58-48e2-973a-819f50d5cfa6" />

## 2. 성능 테스트에 앞서
Elasticsearch는 노드의 개수를 늘리거나, 샤드의 개수를 늘리는 `Scale-Out`(수평 확장)으로 인한 병렬 처리에 최적화 되어 있습니다.

단건 쿼리 요청 시 기존 100 ~ 200ms에서 30 ~ 50ms로 크게 응답 속도가 줄어들었으나, 부하 테스트에서도 결과가 개선되었는지 살펴보겠습니다.

### 2.1 부하 테스트 목표
<img width="623" height="263" alt="image" src="https://github.com/user-attachments/assets/c6a280e5-1ca5-40db-bf4a-78d83c51dfbf" />

이번 프로젝트는 **오늘의 집** 이커머스 서비스와 같이 대규모 트래픽에서의 안정적인 성능을 목표로 했기 때문에 오늘의 집 **MAU와 비슷한 기준**으로 설정했습니다.

첨부한 사진에 따르면 오늘의 집은 코로나 시기 `MAU`가 590만 정도 추정이 된다는 것을 알게 되었습니다.

이때 평균적으로 `MAU` 사용자의 20%를 `DAU`로 설정하여 약 100만으로 DAU를 설정했습니다.

이후 `RPS`를 계산하기 위해 1명당 평균 10회의 상품 검색을 한다고 가정을 하였습니다.

이때 1일 평균 `RPS`를 계산해보면 100만 * 10(회) / 86400 = 115 rps

최종적으로는 평균 `RPS`를 100으로 잡고 부하 테스트를 진행하도록 결정했습니다.

- `하드웨어 스펙`: 테스트를 진행하면서 계속 변경되어 각 테스트 별로 기재할 예정
- `1일 평균 RPS`: 100회
- `목표 상품 데이터 개수`: 5000만개
- `목표 P95 응답속도`: 2초 이내

### 2.2 단일 노드 조건에서 부하 테스트
Elasticsearch는 하드웨어 조건이 상당히 중요합니다. 

그렇게 때문에 각 부하 테스트 별로 하드웨어 스펙을 기재하도록 하겠습니다.

**하드웨어 스펙**

* `Spring Server` : m7i.large
* `Elasticsearch DB` : t3.medium
* `Document` : 1000만개
* `Node` : 단일 노드
* `Shard` : 단일 샤드

**테스트 시나리오**

```javascript
export const options = {
    scenarios: {
        average_rps: {
            executor: "constant-arrival-rate",
            rate: 100,
            timeUnit: "1s",
            duration: "3m",
            preAllocatedVUs: 600,
            maxVUs: 2000
        }
    }
};
```

- 1초마다 100 rps를 꾸준히 보내는 테스트 시나리오
- 검색어는 짧은 검색어(60%), 중간 길이 검색어(30%), 롱테일 검색어(10%)로 설정
- 총 검색어 개수는 62,500개의 임의의 검색어풀에서 요청을 보내도록 설정

**테스트 결과**
- k6
<img width="600" height="500" alt="image" src="https://github.com/user-attachments/assets/9115f775-ca84-481d-9f8c-cc0d8be616c6" />

- Spring Boot
<img width="1000" height="300" alt="image" src="https://github.com/user-attachments/assets/ce221f7e-875d-4a98-8a6e-18bb0425d3b1" />

- ElasticSearch
<img width="300" height="250" alt="image" src="https://github.com/user-attachments/assets/70e4965a-bb09-46e1-874b-d00da8eca1a3" />
<img width="450" height="250" alt="image" src="https://github.com/user-attachments/assets/1e5fc6e4-91d0-4547-bb5c-e7faa97955ae" />

**k6 결과**
- `min` = 785.63ms
- `P(95)` = 59.99s
- `dropped_iterations` = 54364


**부하 원인**
우선 `Spring Server`가 요청량을 버티지 못하는 것인지 확인했습니다.

이때 `Spring Server`의 `CPU 사용량`은 0.03 이하였고, `Heap Used` 지표도 매우 정상적이었습니다.

유일한 부하 지점은 Elasticsearch의 `CPU 사용률`이었습니다.

`CPU 사용률`은 **100**%에 근접하고 있었고, 원인은 `Search Worker Thread`를 모두 할당하고 있음을 지표를 통해 알게 되었습니다.

### 2.3 검색 스레드?
`Elasticsearch Exporter` 지표에서 나왔던 `Search Thread`가 어떻게 할당되는지 **Elasticsearch 구조**를 통해 알아봅시다.

<img width="521" height="245" alt="검색스레드 drawio" src="https://github.com/user-attachments/assets/5fb173e0-e4a6-44ef-8196-42e60d8242d5" />

위 구조는 부하 테스트에서 쿼리를 일정하게 요청했을 때 Elasticsearch가 쿼리를 처리하는 과정을 보여주고 있습니다.

Search Worker는 검색 요청을 실제로 실행하는 CPU 스레드입니다.

```yaml
thread_pool:
  search:
    type: fixed
    size: (CPU 코어 수 * 3 / 2) + 1
    queue_size: 1000
```

위 설정은 `thread_pool` 구조로, `type`은 `fixed`, `size`는 `(CPU 코어 수 * 3 / 2) + 1`임을 알 수 있습니다.

왜 search thread는 `fixed` 타입일까요?

우선 type에는 `fixed(고정)`, `scaling(가변)`이 있습니다.

만일 `search worker`의 타입을 `scaling`으로 한다면, 부하에 따라 스레드를 늘렸다가 줄일 수 있게 되는데요

이때 트래픽이 순간 폭증하게 되면 `search worker` 수가 급증하게 되면서, context switching 작업이 증가하게 되고 이는 전체 노드를 다운시킬 수 있습니다.

이러한 문제를 방지하기 위해 `search worker` 수를 고정시키고 `thread queue`를 두어 응답 속도가 느려지더라도 노드가 다운되지 않게 설정이 되어 있다는 것을 알게 되었습니다.

### 2.4 샤드 설정
Search worker의 개수가 `fixed`로 정해져 있기 때문에 처리량을 늘리기 위해서는 `스레드의 개수`를 조절할 수 없다는 것을 알게 되었습니다.

이때 할 수 있는 방법이 바로 **샤드의 개수**를 늘려 **병렬 처리**를 하는 것입니다!

분산 처리 시스템인 엘라스틱서치는 여러 대의 노드를 효율적으로 활용하기 위해 데이터를 샤드라는 단위로 나누어 분산 저장을 합니다.

<img width="521" height="245" alt="샤드2개 drawio" src="https://github.com/user-attachments/assets/8ae3f342-ee2f-4d6a-8f8a-778c8eba03f2" />

샤드를 1개 더 추가했을 때 위 구조처럼 검색 스레드가 병렬로 요청을 처리하는 것을 확인할 수 있습니다.

**샤드 종류**
- `Primary shard`: 데이터 원본 저장 (병렬 처리를 위해)
- `Replica shard`: 데이터 복제본 저장 (가용성 확보를 위해)

초기 진행했던 부하 테스트와 동일한 조건에서 Replica, Primary 샤드를 추가한 이후 결과를 확인했습니다.

**테스트 결과**
- `1 Node`, `1 primary`, `1 replica`
<img width="1026" height="156" alt="image" src="https://github.com/user-attachments/assets/9d24f365-8d3e-4639-b882-34b5504ca5e9" />


<img width="600" height="500" alt="image" src="https://github.com/user-attachments/assets/76f2fd6c-e3f2-41e3-8f23-b786f4c0c6ee" />

- 이전 P(95) = 59s
- 이후 P(95) = 3.79s

Replica 노드 1개만 추가하더라도 압도적인 성능 차이를 확인할 수 있었습니다.
이후 프라이머리 샤드도 추가해보았습니다.

### 2.5 프라이머리 샤드 설정

**테스트 조건**

* `Spring Server` : m7i.large
* `Elasticsearch DB` : t3.medium
* `Document` : 1000만개
* `Node` : 단일 노드
* `Shard` : `2 Primary`, `2 Replica`

**테스트 결과**

<img width="600" height="500" alt="image" src="https://github.com/user-attachments/assets/c815099e-e208-4f46-aca2-5d3a5a20772f" />

이전 P95 = 3.79s에서 P95 = 1.43s까지 개선됨을 확인할 수 있었습니다.

이후에는 데이터의 개수를 선형적으로 늘리면서 부하 테스트를 진행해보았습니다.

**테스트 조건**

* `Spring Server` : m7i.large
* `Elasticsearch DB` : t3.medium
* `Document` : 2500만개
* `Node` : 단일 노드
* `Shard` : `2 Primary`, `2 Replica`

<img width="600" height="500" alt="image" src="https://github.com/user-attachments/assets/c055fdb3-8b23-4262-a843-33c802796348" />

데이터의 개수를 2500만개로 올리고 동일한 시나리오로 테스트를 진행했습니다.

위와 같이 k6 테스트 결과 P95 = 15.14s를 확인할 수 있었습니다.

_Elasticsearch 도입으로 인한 검색 성능 개선 2부에서 계속....._

