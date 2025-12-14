## 1. 상품 검색 개선기
상품 검색은 LIKE '%__%' 쿼리를 이용하여 구현하였고, 데이터의 개수가 늘어남에 따라 성능 문제가 발생하였습니다.

이번 문서에서는 FTS 적용 이후 성능 개선점과 FTS의 한계에 대해 공유하려고 합니다.

## 2. FTS 적용 이유
기존에는 LIKE 쿼리를 이용해서 상품명을 이용한 상품 검색을 구현했습니다.

이때 `EXPLAIN QUERY`를 이용하여 쿼리를 분석한 결과 `FULL TABLE SCAN`이 발생하고 있다는 것을 알게 되었고, 이로 인해 슬로우 쿼리가 발생하게 됨을 알게 되었습니다.
<img width="280" height="410" alt="image" src="https://github.com/user-attachments/assets/edcff33d-55ca-4aff-b785-b13e279272fd" />

이를 해결하기 위해 FULL TEXT SEARCH를 도입하기로 결정했습니다.
(ELASTIC SEARCH 도입도 가능하였으나, 현재 사용 중인 MySQL로 해결하고 싶어서 도입하지는 않았습니다)

## 3. FTS 개념과 작동 원리
### 3.1 기존 B-TREE Index의 한계
일반적으로 사용하는 인덱스인 `B-TREE`는`=`, `>`, `<`, `BETWEEN`, `LIKE 'keyword%'`와 같은 연산에는 매우 효율적입니다.

하지만 LIKE `'%keyword%'`와 같이 문자열 중간에 포함된 단어를 찾는 경우에는 해당 인덱스를 활용할 수 없습니다.

B-TREE 인덱스는 시작하는 값을 기준으로 정렬이 되어 있기 때문에 중간에 특정 키워드를 찾기 위해서는 `FULL TABLE SCAN`을 해야 합니다.

이러한 점이 상품 검색에서 `B-TREE Index`의 한계점이었습니다.


