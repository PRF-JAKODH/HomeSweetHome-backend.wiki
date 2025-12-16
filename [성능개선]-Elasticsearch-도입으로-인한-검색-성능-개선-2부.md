### 2.6 샤드는 많을수록 좋을까?
1부에서 샤드의 개수를 `primary * 2`, `replica * 2`로 늘렸을 때 응답 속도가 1초대로 크게 줄어든 것을 확인할 수 있었습니다.

하지만 데이터의 개수가 크게 증가하면서 (1000만개 -> 2500만개) P95 응답 속도는 다시 느려졌습니다..

그렇다면 샤드의 개수를 계속해서 늘리면 좋은 방법일까요?

또 샤드의 크기는 어떻게 설정하는 것이 좋을까요?

저는 이것을 테스트 해보기 위해 `ILM 설정`을 진행했습니다.

`ILM`이란 `Index Lifecycle Management`의 줄임말로 인덱스의 생명 주기를 관리하는 기능입니다.

인덱스가 생성되면 이후 크기가 계속해서 증가하게 되며, 점점 시간이 지나면 오래된 데이터로 남아버리는데요,

이럴 때 `ILM` 기능을 통해 인덱스 분할 및 `hot/cold` 노드 지정 등 설정을 할 수 있게 됩니다.

**실제 적용**

```http
PUT _ilm/policy/products_policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_size": "5gb",
            "max_docs": 10000000,
            "max_age": "30d"
          }
        }
      }
    }
  }
}
```

- 30일 이상, 데이터의 개수 1000만개 이상, 데이터의 크기가 5GB 3가지 조건 중 하나라도 해당하면 인덱스가 새로 생성됨

데이터 1000만 개 기준으로 1초대의 성능을 보였기 때문에 인덱스의 크기를 1000만개로 설정하기로 결정했습니다.

<img width="318" height="138" alt="image" src="https://github.com/user-attachments/assets/79fb6b70-ddd0-4885-97c2-ba8486bfaccd" />

설정 이전에는 위와 같이 하나에 인덱스에 쓰기 작업과 읽기 작업을 모두 진행하였습니다.

<img width="487" height="212" alt="image" src="https://github.com/user-attachments/assets/dca562ba-c84b-47eb-a858-d9b288b26817" />

ILM 설정 이후에는 조건 3개 중 하나라도 만족하면 위와 같이 새로운 인덱스(별칭)가 생성되며, 생성된 인덱스만 쓰기 작업이 진행되며, 읽기 작업은 모든 인덱스에서 진행되게 됩니다.

이러한 설정으로 저는 **샤드의 크기를 모두 동일하게 설정**할 수 있었고, 2500만개 데이터 기준 3개의 인덱스가 생성되어 최종적으로 샤드 개수는 아래와 같습니다.

- `6 * primary`, `6 * replica`

**테스트 결과**

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/7c2828f8-5a24-410b-bf47-cd3ef65b7ffc" />

테스트 결과 P95는 15초대에서 33초로 크게 증가하게 되었습니다.

**원인 분석**

엘라스틱서치에서 `Primary 샤드`를 많이 설정하면 인덱스가 너무 작게 나뉘게 되어 성능 문제가 발생하는데요,

이러한 문제의 원인은 바로 `오버샤딩(Oversharding)`입니다.

샤드의 개수가 많아지면 다음과 같은 문제가 발생하게 됩니다.

- 각 샤드는 개별적으로 리소스를 소비하기 때문에 샤드가 늘어날수록 시스템 성능에 좋지 않습니다.
- 인덱스를 검색하기 위해서는 인덱스가 저장된 모든 샤드에 접근해야 하기 때문에 많은 리소스를 낭비하게 됩니다.

### 2.7 결론

결론적으로 1개의 노드에서 샤드 개수를 늘림으로써 성능 개선을 이끌어냈습니다.

하지만 샤드의 개수를 계속해서 늘리는 것은 **오버샤딩**의 문제를 일으켰고, 이를 해결하기 위해 이번에는 노드의 개수를 늘리기로 결정하였습니다.

## 3. 노드 설정
노드의 개수를 늘릴 때 노드의 개수는 클러스터를 수정할 때 상당히 중요한 문제입니다.

이번 장에서는 노드의 종류와 각 노드 별 요구되는 CPU 성능에 대해서 간략하게 설명하도록 하겠습니다.

### 3.1 노드의 종류
노드는 클러스터를 구성하는 하나의 인스턴스로 마스터 노드, 데이터 노드, 인제스트 노드, 코디네이터 노드 등이 있습니다.

<img width="468" height="364" alt="image" src="https://github.com/user-attachments/assets/e6cf65eb-d746-4fd3-9327-39399564d026" />

**마스터 노드**

마스터 노드는 인덱스의 설정, 매핑 정보와 물리적 위치 뿐만 아니라 클러스터 설정 정보 등을 관리하는 노드입니다.

클러스터는 반드시 하나의 마스터 노드를 가져야 합니다.

마스터 노드가 없으면 클러스터가 멈추기 때문에 마스터 후보 노드를 지정하여 과반수를 통해 마스터 노드를 선출하게 됩니다.

이때 과반수 득표를 위해 보통 마스터 후보 노드를 최소 3개를 지정해야 합니다.

**데이터 노드**

데이터 노드는 실질적인 데이터 프로세싱 작업(CRUD)이 일어나기 때문에 일반적으로 노드 중에 가장 많은 부하를 받게 됩니다.

따라서 여유가 된다면, 마스터 노드와 데이터 노드를 구분하는 방식이 가장 좋습니다.

**코디네이터 노드**

코디네이터 노드는 REST API 요청을 처리하는 역할을 하는 노드로, 기본적으로 모든 노드가 해당 역할 수행이 가능합니다.

코디네이터 노드는 로드밸런싱 요청, 요청 라우팅, 요청 캐싱, 데이터 노드에서 계산된 결과 취합 등 여러 역할을 수행하게 됩니다.

### 3.2 노드 설정 별 부하 테스트

* `Spring Server` : t3.small
* `Elasticsearch DB` : m5a.2xlarge
* `Document` : 2500만개
* `Node` : 4 Data (3 Master 후보)
* `Shard` : `4 Primary`, `1 Replica`

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/b8fb1122-b077-4862-8d11-dc54f5906e76" />

* `Spring Server` : t3.small
* `Elasticsearch DB` : m5a.2xlarge
* `Document` : 5000만개
* `Node` : 4 Data (3 Master 후보)
* `Shard` : `4 Primary`, `1 Replica`

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/795eab5f-2287-4932-b123-9922e81abf15" />

위 2번의 테스트는 4개의 Data 노드와 데이터 노드 중 3개의 노드를 Master 후보 노드로 지정하고 테스트를 진행했습니다.

이때 2500만 개의 데이터에서는 P95 2초대의 성능을 확인할 수 있었지만, 역시나 목표치인 5000만개 데이터에서는 P95 9초를 확인했습니다.

* `Spring Server` : t3.small
* `Elasticsearch DB` : m5a.2xlarge
* `Document` : 5000만개
* `Node` : 5 Data (3 Master 후보)
* `Shard` : `5 Primary`, `1 Replica`

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/f2bf234b-2ce8-4af7-bf95-50d83b50fa9b" />

* `Spring Server` : t3.small
* `Elasticsearch DB` : m5a.2xlarge(데이터), m5a.xlarge(코디네이트)
* `Document` : 5000만개
* `Node` : 5 Data (3 Master 후보) + 2 Coord
* `Shard` : `5 Primary`, `1 Replica`

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/bc6db68e-7b9f-4b60-9cd6-93c018278795" />

이후 목표치인 5000만개의 데이터를 처리하기 위해서는 노드의 개수가 더 필요하다고 판단하여 데이터 노드를 5개까지 늘리고 테스트를 진행한 결과 P95 = 4초대 측정되었고,

이때 CPU 부하를 분산시키기 위해 2대의 코디네이터 노드를 추가하여 테스트한 결과 최종 P95 = 3초대를 확인할 수 있었습니다.

### 3.3 노드 개수를 늘리기 이전 고민했던 부분
노드의 개수를 무한정 늘리면 분명한 성능 개선을 할 수 있습니다.

하지만 노드의 개수를 추가할 수록 비용적인 부분을 고려하지 않을 수 없습니다.

데이터 노드로 사용했던 EC2 인스턴스는 `m5a.2xlarge`로 시간당 요금이 `USD 0.344` 발생하게 됩니다.

따라서 노드를 추가하기 이전 여러 매트릭을 수집하면서 최적화 할 부분을 찾으려고 노력했습니다.

### 3.4 슬로우 쿼리 발생 여부
먼저 요청 당 어떠한 쿼리가 발생하는지 파악해야 했습니다.

```http
PUT products/_settings
{
  "index.search.slowlog.threshold.query.warn": "50ms",
  "index.search.slowlog.threshold.query.info": "20ms",
  "index.search.slowlog.threshold.query.debug": "10ms",
  "index.search.slowlog.threshold.query.trace": "0ms"
}
```

```json
{
  "from": 0,
  "size": 21,
  "query": {
    "bool": {
      "filter": [
        {
          "term": {
            "status": { "value": "ON_SALE" }
          }
        }
      ],
      "should": [
        {
          "multi_match": {
            "query": "의자",
            "fields": ["category_name^2.0", "name^3.0"],
            "prefix_length": 1
          }
        }
      ],
      "minimum_should_match": "1",
      "boost": 1.0
    }
  },
  "version": true,
  "sort": [
    { "created_at": { "order": "desc", "missing": "_last" } },
    { "product_id": { "order": "asc" } }
  ]
}
```

위와 같이 발생하는 쿼리를 디버깅 하여 이를 쿼리 프로파일을 진행했습니다.

```json
{
  "took": 294,
  "timed_out": false,
  "_shards": {
    "total": 5,
    "successful": 5,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 10000,
      "relation": "gte"
    },
    "max_score": null,
    "hits": [
      {
        "_index": "products",
        "_id": "159762",
        "_score": null,
        "_source": {
          "review_count": 3,
          "shipping_price": 23686,
          "base_price": 2814434,
          "sale_price": 2701856,
--------------- 생략 --------------- 
```

위에서 주목해야 하는 값은 `"took"`로 평균 실행 시간이 `294ms`로 측정되었습니다.

위 결과로 인해 쿼리 실행 시간이 목표치에 근접하여 있다는 것을 확인하였습니다.

### 3.5 Shard의 크기와 Segment의 개수
샤드의 크기가 너무 크거나 Segment의 개수가 너무 많은지도 파악했습니다.

```
index                                                              shard prirep state      docs   store dataset ip          node
products                                                           0     p      STARTED 7996441   2.1gb   2.1gb 10.0.4.49   es-node-1
products                                                           0     r      STARTED 7996441   2.1gb   2.1gb 10.0.9.215  es-node-2
products                                                           1     p      STARTED 8000218   2.1gb   2.1gb 10.0.14.243 es-node-3
products                                                           1     r      STARTED 8000218   2.1gb   2.1gb 10.0.4.49   es-node-1
products                                                           2     p      STARTED 7998643   2.1gb   2.1gb 10.0.0.23   es-node-5
products                                                           2     r      STARTED 7998643   2.1gb   2.1gb 10.0.14.216 es-node-4
products                                                           3     r      STARTED 7999473   2.1gb   2.1gb 10.0.0.23   es-node-5
products                                                           3     p      STARTED 7999473   2.1gb   2.1gb 10.0.14.216 es-node-4
products                                                           4     r      STARTED 8005225   2.1gb   2.1gb 10.0.14.243 es-node-3
products                                                           4     p      STARTED 8005225   2.1gb   2.1gb 10.0.9.215  es-node-2
```
이때 각 인덱스 별 크기가 2.1gb로 권장 크기 내에 값이라고 판단하였습니다.

### 3.6 요청량 대비 Search 스레드가 부족한가

```
{
  "nodes": {
    "5rTkqsyUTYWbnAP_Qsnfqg": {
      "thread_pool": {
        "search_worker": {
          "threads": 7,
          "queue": 0,
          "active": 6,
          "rejected": 0,
          "largest": 7,
          "completed": 12659491
        }
      }
    },
    "_aCeGhv1Rm6BX1NwRgyUSw": {
      "thread_pool": {
        "search_worker": {
          "threads": 7,
          "queue": 0,
          "active": 7,
          "rejected": 0,
          "largest": 7,
          "completed": 11675387
        }
      }
    },
    "IeDd6ZBBT2uEE5h-1kb-5Q": {
      "thread_pool": {
        "search_worker": {
          "threads": 7,
          "queue": 0,
          "active": 5,
          "rejected": 0,
          "largest": 7,
          "completed": 12902637
        }
      }
    },
    "kl7km3ZzSgCNi6j9qYTn8g": {
      "thread_pool": {
        "search_worker": {
          "threads": 7,
          "queue": 0,
          "active": 7,
          "rejected": 0,
          "largest": 7,
          "completed": 12306806
        }
      }
    },
    "oGcERc7FQl2kohdisnhHLw": {
      "thread_pool": {
        "search_worker": {
          "threads": 7,
          "queue": 0,
          "active": 7,
          "rejected": 0,
          "largest": 7,
          "completed": 14123871
        }
      }
    }
  }
}
```
위 결과에서 모든 Search Thread가 작업 중인 것을 확인할 수 있었고, 이러한 근거를 통해 노드를 추가하는 결정을 진행하였습니다.

이때 노드를 1개 추가했을 때 P95 응답 결과가 2배 이상 개선되는 것을 기대값으로 설정하였고, 

최종적으로 노드 5개 기준으로 더 이상 눈에 띄는 성능 개선을 보이지 않아서 노드를 추가하지 않기로 결정했습니다.

_이후 목표치인 P95 2초를 달성하기 위해 시도했던 방법은 3부에 이어서 작성하도록 하겠습니다._