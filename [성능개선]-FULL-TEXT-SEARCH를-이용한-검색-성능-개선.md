## 1. 상품 검색 개선기
상품 검색은 LIKE '%__%' 쿼리를 이용하여 구현하였고, 데이터의 개수가 늘어남에 따라 성능 문제가 발생하였습니다.

이번 문서에서는 FTS 적용 이후 성능 개선점과 FTS의 한계에 대해 공유하려고 합니다.

## 2. FTS 적용 이유
기존에는 LIKE 쿼리를 이용해서 상품명을 이용한 상품 검색을 구현했습니다.

이때 `EXPLAIN QUERY`를 이용하여 쿼리를 분석한 결과 `FULL TABLE SCAN`이 발생하고 있다는 것을 알게 되었고, 이로 인해 슬로우 쿼리가 발생하게 됨을 알게 되었습니다.

<img width="260" height="400" alt="image" src="https://github.com/user-attachments/assets/edcff33d-55ca-4aff-b785-b13e279272fd" />

이를 해결하기 위해 FULL TEXT SEARCH를 도입하기로 결정했습니다.

(ELASTIC SEARCH 도입도 가능하였으나, 현재 사용 중인 MySQL로 해결하고 싶어서 도입하지는 않았습니다)

## 3. FTS 개념과 작동 원리
### 3.1 기존 B-TREE Index의 한계
일반적으로 사용하는 인덱스인 `B-TREE`는`=`, `>`, `<`, `BETWEEN`, `LIKE 'keyword%'`와 같은 연산에는 매우 효율적입니다.

하지만 LIKE `'%keyword%'`와 같이 문자열 중간에 포함된 단어를 찾는 경우에는 해당 인덱스를 활용할 수 없습니다.

B-TREE 인덱스는 시작하는 값을 기준으로 정렬이 되어 있기 때문에 중간에 특정 키워드를 찾기 위해서는 `FULL TABLE SCAN`을 해야 합니다.

이러한 점이 상품 검색에서 `B-TREE Index`의 한계점이었습니다.

### 3.2 FULL TEXT SEARCH 작동 원리
FTS는 텍스트를 토큰으로 분리하고, 어떤 토큰이 어떤 문서에서 나타났는지 빠르게 확인할 수 있는 특별한 구조의 인덱스입니다.

FTS는 역 인덱스 구조를 가지는데요, 역 인덱스란 단어를 가지고 해당 단어가 포함된 문서 ID를 찾는 것을 의미합니다.

도서 맨 뒤 페이지에서 특정 단어가 포함된 페이지를 찾는 부분을 생각하시면 됩니다.

이때 텍스트를 토큰으로 분해하기 위해서는 `파서(Parser)`를 사용해야 합니다.

파서의 종류는 다음과 같습니다.

* `Built-in parser`
  * 공백이나 구두점 등을 기준으로 단어를 분리하여 토큰을 생성합니다.
  * 한국어 같은 경우 공백 없이 단어가 이어지는 경우, 조사가 붙어 있는 경우 등의 경우 정확히 인식하지 못하는 한계가 있습니다.
* `N-gram parser`
  * 텍스트를 정해진 글자 수 단위로 잘라서 토큰을 생성합니다.
  * 한국어 같은 경우에도 잘 활용할 수 있으며, 단어 중간에 포함된 문자열 검색에 매우 효과적입니다.
  * 생성되는 토큰의 개수가 많아져서 인덱스의 크기가 커지고, 의미가 없는 토큰이 매우 흔하게 생겨 성능 저하에 문제가 발생할 수 있습니다.

FTS 종류는 다음과 같습니다.

* `IN NATURAL LANGUAGE MODE`
  * 사용자가 입력한 검색어를 자연어 그대로 해석하여 관련성이 높은 순서대로 결과를 반환
* `IN BOOLEAN MODE`
  * 검색어에 다양한 연산자를 사용하여 정교한 검색이 가능

## 4. FTS 적용
### 4.1 FTS 설정값
<img width="438" height="299" alt="image" src="https://github.com/user-attachments/assets/5da8290f-3883-42ca-b724-f07e3bb19f44" />

* Parser: `N-gram parser`
* N-gram 크기: `2`
  * 위 그래프에서 검색 정확도가 N-gram 크기가 2일 때 가장 높아서 크기 2로 설정
* Mode: `IN BOOLEAN MODE`

### 4.2 FTS 적용 테스트 결과
<img width="200" height="400" alt="image" src="https://github.com/user-attachments/assets/752b0191-a9f4-4f3c-911c-98fdd63c6c33" />

<img width="831" height="148" alt="image" src="https://github.com/user-attachments/assets/38caa4f3-1df6-48e2-9c16-49b3c26c7252" />

동일한 검색 키워드로 실행 시간을 분석했습니다. (상단이 LIKE, 하단이 FTS 입니다)

_EXPLAIN QUERY를 이용하여 해당 쿼리가 제대로 FTS 인덱스를 타고 있는지 확인했습니다 (좌측 이미지 참고)_

**FTS 쿼리 분석 결과**
```text
-> Limit: 12 row(s)
   (cost=1.04 rows=1)
   (actual time=914..914 rows=12 loops=1)

    -> Sort row IDs: p.created_at DESC 
       limit input to 12 row(s)
       (cost=1.04 rows=1)
       (actual time=914..914 rows=12 loops=1)

        -> Filter:
             (p.status = 'ON_SALE')
             AND
             (MATCH(p.name, p.brand, p.description)
                AGAINST ('프레임' IN BOOLEAN MODE))
           (cost=1.04 rows=1)
           (actual time=97.4..869 rows=551000 loops=1)

            -> Full-text index search on p 
               using ft_idx_product_search
               (name='프레임')
               (cost=1.04 rows=1)
               (actual time=97.4..817 rows=551000 loops=1)

-> Select #2 (AVG rating)
    -> Aggregate: avg(r.rating)
       (actual time=0.0083 loops=12)
       -> Index lookup on r(product_id = p.product_id)

-> Select #3 (COUNT review)
    -> Aggregate: count(r2.review_id)
       (actual time=0.001 loops=12)
       -> Covering index lookup on r2(product_id = p.product_id)
```

**LIKE 쿼리 분석 결과**
```text
-> Limit: 12 row(s)
   (cost=463660 rows=12)
   (actual time=8635..8635 rows=12 loops=1)

    -> Filter:
         (p.name LIKE '%침대프레임%')
       (cost=463660 rows=199856)
       (actual time=8635..8635 rows=12 loops=1)

        -> Index range scan on p 
           using idx_products_status_created_at
           index condition: (p.status = 'ON_SALE')
           (cost=463660 rows=1.8e+6)
           (actual time=0.722..8107 rows=2.83e+6 loops=1)

-> Select #2 (AVG rating)
    -> Aggregate: avg(r.rating)
       (actual time=0.0514 loops=12)
       -> Index lookup on r(product_id = p.product_id)

-> Select #3 (COUNT review)
    -> Aggregate: count(r2.review_id)
       (actual time=0.001 loops=12)
       -> Covering index lookup on r2(product_id = p.product_id)
```

데이터의 개수는 상품 기준 `300만개`로 테스트를 진행했습니다.

* 탐색한 ROW 
  * `LIKE`: 283만개
  * `FTS`: 5만개
* 실행 시간
  * `LIKE`: 9951
  * `FTS`: 441

실행 결과 실행 시간 기준으로 20배 정도의 성능 향상이 있었습니다.

## 5. 부하 테스트 도중 마주친 FTS의 한계
부하 테스트를 진행하면서 마주친 FTS 한계점에 대해 공유합니다.

### 5.1 MySQL DB CPU의 부하
부하 테스트는 배포 이전에 진행되어 부득이하게 Local에서 Docker를 이용하여 MySQL DB를 사용하고 있었습니다.

이때 데이터의 개수를 증가시키면서 테스트를 할 때 데이터가 300만개부터 Docker에서 실행되던 MySQL이 테스트를 버티지 못하고 DOWN 되는 일이 발생하였습니다.

<img width="485" height="220" alt="image" src="https://github.com/user-attachments/assets/c3050f8a-b8bc-4a42-93f1-b78e14e75b33" />

원인을 분석해본 결과 데이터의 개수가 늘어나면서 N-gram 토큰의 개수가 너무 많아져서 DB CPU의 연산 횟수가 늘어나면서 CPU 부하가 급증하고 있다는 것을 알게 되었습니다.

<img width="442" height="122" alt="image" src="https://github.com/user-attachments/assets/e2129722-b580-4217-b08e-befa1562f6c5" />

-> 토큰의 개수가 1억 8천개 정도 생성된 모습

이를 해결하기 위해 `N-gram`의 크기를 3으로 올려 보았지만 큰 효과를 보진 못했습니다.

현재 서비스는 대규모 이커머스 서비스로 가정하고 목표 데이터 개수를 5000만개로 정했기 때문에 데이터의 개수를 더 줄이기도 힘든 상황이었습니다.

### 5.2 대규모 INSERT 시 성능 저하 발생
현재 테스트를 위해 상품 데이터를 300만개 씩 DB에 저장하고 있었습니다.

FTS 적용 이후 INSERT의 시간이 크게 증가한 사실을 알게 되었습니다.

<img width="500" height="236" alt="image" src="https://github.com/user-attachments/assets/c84c0efe-24cf-4879-a66f-9d5a5e3d109c" />
<img width="492" height="219" alt="image" src="https://github.com/user-attachments/assets/0826d89e-c70a-4f25-b402-fc658b4989ef" />

이를 확인해보니, FTS 적용 이후 데이터가 들어오면 해당 데이터를 토큰화 작업을 CPU에서 진행해야 하기 때문에,

대규모 데이터 INSERT 시 위 이미지처럼 DB 부하가 급증하게 되었습니다.

`Disk read/write` 작업 부하와 CPU 사용률이 모두 2배 이상 증가하게 되었고, 이로 인해 테스트를 하기 위해 데이터 셋업 시간이 매우 증가하게 되었습니다.

## 해결 방법
이러한 한계로 인해 검색용 DB를 따로 구축하는 것을 고려했습니다.

바로 `Elasticsearch`를 도입하기로 결정했는데요, FTS를 사용해서는 5000만 건의 데이터를 검색하기에는 명확한 한계점이 있었습니다.

이후 문서에서 `Elasticsearch` 도입기와 성능 분석, 운영 과정까지 다룰 예정입니다.
