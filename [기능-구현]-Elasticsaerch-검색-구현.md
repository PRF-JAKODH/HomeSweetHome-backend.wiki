# [성능개선] Elasticsearch 검색 구현 상세 과정

## 1. Elasticsearch 검색 구현 과정

Elasticsearch 도입 이후, 실제 검색 기능을 구현하면서 다양한 요구사항을 충족시키기 위한 여러 단계를 거쳤습니다.

본 문서는 검색 자동완성, 상품 검색, 필터링, 정렬 등 핵심 검색 기능들을 어떻게 구현했는지 상세히 정리한 내용입니다.

## 2. 검색 자동완성 구현

### 2.1 자동완성이란?

검색 자동완성은 사용자가 검색어를 입력하는 중에 관련된 검색어 또는 상품명을 실시간으로 제안하는 기능입니다.

사용자 경험 향상을 위해 빠른 응답 속도와 정확한 매칭이 필수적입니다.

### 2.2 Edge N-gram Tokenizer 설정

자동완성을 위해 `Edge N-gram` 방식을 사용하여 인덱싱 시점에 토큰을 생성하도록 설정했습니다.

```json
{
  "analysis": {
    "tokenizer": {
      "autocomplete_tokenizer": {
        "type": "edge_ngram",
        "min_gram": 1,
        "max_gram": 20,
        "token_chars": ["letter", "digit", "whitespace"]
      }
    },
    "analyzer": {
      "autocomplete_analyzer": {
        "tokenizer": "autocomplete_tokenizer",
        "filter": ["lowercase"]
      }
    }
  }
}
```

`Edge N-gram`은 문자열의 시작부터 N개씩 토큰을 생성하는 방식입니다.

예를 들어 "소파"라는 단어는 "ㅅ", "소", "소ㅍ", "소파"로 토큰화되어, 사용자가 "ㅅ"만 입력해도 "소파"를 찾을 수 있게 됩니다.

### 2.3 ProductDocument 매핑

```java
@Field(type = FieldType.Text,
        analyzer = "product_search_analyzer",
        searchAnalyzer = "product_search_analyzer")
private String name;
```

상품명 필드에 멀티필드를 적용하지 않고, 별도의 자동완성용 서브필드를 생성하지 않았습니다.

대신 쿼리에서 `name.autocomplete` 필드를 직접 지정하는 방식으로 구현했습니다.

### 2.4 자동완성 쿼리 구현

```java
@Override
public List<String> autocomplete(String keyword) {

    NativeQuery query = NativeQuery.builder()
            .withQuery(buildAutocompleteQuery(keyword))
            .withHighlightQuery(buildHighlightQuery())
            .withPageable(PageRequest.of(0, 10))
            .build();

    SearchHits<ProductDocument> searchHits =
            operations.search(query, ProductDocument.class);

    return extractAutocompleteResults(searchHits);
}

private Query buildAutocompleteQuery(String keyword) {
    return MatchQuery.of(m -> m
            .field("name.autocomplete")
            .query(keyword)
    )._toQuery();
}
```

자동완성 쿼리는 매우 단순하게 구성했습니다.

`MatchQuery`를 사용하여 `name.autocomplete` 필드에서 사용자 입력과 매칭되는 상품을 찾습니다.

### 2.5 하이라이트 처리

```java
private HighlightQuery buildHighlightQuery() {
    HighlightParameters params = HighlightParameters.builder()
            .withPreTags("<b>")
            .withPostTags("</b>")
            .build();

    Highlight highlight = new Highlight(
            params,
            List.of(new HighlightField("name.autocomplete"))
    );

    return new HighlightQuery(highlight, ProductDocument.class);
}

private List<String> extractAutocompleteResults(SearchHits<ProductDocument> searchHits) {
    return searchHits.getSearchHits().stream()
            .map(hit -> {
                List<String> highlights = hit.getHighlightField("name.autocomplete");
                if (!highlights.isEmpty()) {
                    return highlights.getFirst();
                }
                return hit.getContent().getName();
            })
            .toList();
}
```

하이라이트 기능을 사용하여 사용자가 입력한 검색어 부분을 강조 표시합니다.

`<b>` 태그로 감싸진 텍스트를 반환하여, 프론트엔드에서 해당 부분을 시각적으로 강조할 수 있도록 했습니다.

## 3. 상품 검색 및 필터링 구현

### 3.1 검색 요구사항

상품 검색은 다음과 같은 복합적인 요구사항을 충족해야 했습니다.

* 키워드 검색 (상품명, 카테고리명)
* 카테고리 필터링 (하위 카테고리 포함)
* 가격 범위 필터링
* 옵션 필터링 (색상, 사이즈 등)
* 다양한 정렬 방식 (인기순, 최신순, 가격순, 추천순)
* 커서 기반 페이지네이션

### 3.2 검색 아키텍처

```java
@Override
public SearchHits<ProductDocument> search(
    String nextCursor, Long categoryId, int limit, String keyword, 
    ProductSortType sortType, Double minPrice, Double maxPrice, 
    List<String> optionFilters) {

    Query keywordQuery = buildKeywordQuery(keyword);
    List<Query> filters = buildFilterQueries(categoryId, minPrice, maxPrice);
    List<Query> optionShouldQueries = buildOptionShouldQueries(optionFilters);
    List<Query> shouldQueries = buildShouldQueries(keywordQuery, optionShouldQueries, keyword);
    Query boolQuery = buildBoolQuery(filters, shouldQueries);
    List<SortOptions> sorts = buildSortOptions(sortType);
    List<Object> searchAfter = cursorUtil.decode(nextCursor, new ProductCursorStrategy(sortType));
    
    int fetchSize = limit + 1;

    NativeQuery query = NativeQuery.builder()
            .withQuery(boolQuery)
            .withSort(sorts)
            .withPageable(PageRequest.of(0, fetchSize))
            .withSearchAfter(searchAfter)
            .build();

    return operations.search(query, ProductDocument.class);
}
```

검색 로직을 여러 단계로 분리하여 각각의 쿼리를 조립하는 방식으로 구현했습니다.

이를 통해 각 기능을 독립적으로 테스트하고 유지보수할 수 있도록 했습니다.

### 3.3 키워드 검색 쿼리

```java
private Query buildKeywordQuery(String keyword) {
    if (keyword == null || keyword.isBlank()) {
        return MatchAllQuery.of(m -> m)._toQuery();
    }

    return MultiMatchQuery.of(m -> m
            .query(keyword)
            .fields(List.of("name^3","category_name^2"))
            .prefixLength(1)
    )._toQuery();
}
```

키워드가 없는 경우 `MatchAllQuery`로 전체 상품을 조회합니다.

키워드가 있는 경우 `MultiMatchQuery`를 사용하여 여러 필드를 동시에 검색합니다.

`name` 필드에 3배, `category_name` 필드에 2배의 가중치를 부여하여 상품명 매칭을 우선합니다.

### 3.4 필터 쿼리 구현

```java
private List<Query> buildFilterQueries(Long categoryId, Double minPrice, Double maxPrice) {
    List<Query> filters = new ArrayList<>();
    filters.add(TermQuery.of(t -> t.field("status").value("ON_SALE"))._toQuery());

    if (categoryId != null) {
        List<Long> categoryIds = cacheCategory.getChildren(categoryId);

        filters.add(
                TermsQuery.of(t -> t
                        .field("category_id")
                        .terms(tf -> tf.value(categoryIds.stream().map(FieldValue::of).toList()))
                )._toQuery()
        );
    }

    if (minPrice != null || maxPrice != null) {
        NumberRangeQuery.Builder pb = new NumberRangeQuery.Builder().field("sale_price");
        if (minPrice != null) pb.gte(minPrice);
        if (maxPrice != null) pb.lte(maxPrice);
        filters.add(pb.build()._toRangeQuery()._toQuery());
    }

    return filters;
}
```

필터 쿼리는 `must` 조건으로 작동하여 모든 조건을 만족하는 문서만 반환합니다.

* 판매 중인 상품만 조회 (`status = ON_SALE`)
* 카테고리 필터링 (하위 카테고리 ID 목록 조회 후 `TermsQuery` 사용)
* 가격 범위 필터링 (`RangeQuery` 사용)

### 3.5 옵션 필터링 구현

```java
private List<Query> buildOptionShouldQueries(List<String> optionFilters) {

    List<Query> shouldQueries = new ArrayList<>();
    if (optionFilters == null) return shouldQueries;

    for (String opt : optionFilters) {
        String[] parts = opt.split(":");
        if (parts.length != 2) continue;

        String group = parts[0];
        String value = parts[1];

        // Nested 옵션 일치
        Query nestedQuery = NestedQuery.of(n -> n
                .path("option_groups")
                .query(
                        BoolQuery.of(b -> b.must(List.of(
                                TermQuery.of(t -> t.field("option_groups.group_name").value(group))._toQuery(),
                                TermQuery.of(t -> t.field("option_groups.values").value(value))._toQuery()
                        )))
                )
        )._toQuery();

        shouldQueries.add(nestedQuery);

        // 옵션 값이 이름(name)에 포함
        shouldQueries.add(
                MatchQuery.of(m -> m
                        .field("name")
                        .query(value)
                )._toQuery()
        );
    }

    return shouldQueries;
}
```

옵션 필터링은 `Nested` 타입의 필드를 쿼리하는 방식으로 구현했습니다.

옵션은 `"색상:빨강"` 형태로 전달되며, 이를 파싱하여 `group_name`과 `values`를 매칭합니다.

추가로 상품명에 해당 옵션 값이 포함된 경우도 검색 결과에 포함시켜 검색 정확도를 높였습니다.

### 3.6 Bool Query 조립

```java
private Query buildBoolQuery(List<Query> filters, List<Query> shouldQueries) {
    return BoolQuery.of(b -> b
            .filter(filters)
            .should(shouldQueries)
            .minimumShouldMatch(shouldQueries.isEmpty() ? "0" : "1")
    )._toQuery();
}
```

`BoolQuery`를 사용하여 `filter`와 `should` 조건을 결합합니다.

* `filter`: 반드시 만족해야 하는 조건 (카테고리, 가격, 상태)
* `should`: 하나 이상 만족하면 되는 조건 (키워드, 옵션)

`minimumShouldMatch`를 사용하여 `should` 조건이 있을 때만 최소 1개 이상 매칭되도록 설정했습니다.

## 4. 정렬 및 페이지네이션

### 4.1 정렬 옵션 구현

```java
private List<SortOptions> buildSortOptions(ProductSortType sortType) {
    List<SortOptions> sorts = new ArrayList<>();

    switch (sortType) {
        case RECOMMENDED -> {
            sorts.add(SortOptions.of(s -> s.field(f -> f.field("_score").order(SortOrder.Desc))));
        }
        case LATEST -> sorts.add(SortOptions.of(s -> s.field(f -> f.field("created_at").order(SortOrder.Desc).missing("_last"))));
        case PRICE_LOW -> sorts.add(SortOptions.of(s -> s.field(f -> f.field("sale_price").order(SortOrder.Asc).missing("_last"))));
        case PRICE_HIGH -> sorts.add(SortOptions.of(s -> s.field(f -> f.field("sale_price").order(SortOrder.Desc).missing("_last"))));
        case POPULAR -> {
            sorts.add(SortOptions.of(s -> s.field(f -> f.field("average_rating").order(SortOrder.Desc).missing("0.0"))));
            sorts.add(SortOptions.of(s -> s.field(f -> f.field("review_count").order(SortOrder.Desc).missing("0"))));
        }
    }

    sorts.add(SortOptions.of(s -> s.field(f -> f.field("product_id").order(SortOrder.Asc))));

    return sorts;
}
```

다양한 정렬 방식을 지원하기 위해 `SortType`에 따라 정렬 조건을 동적으로 생성합니다.

* `RECOMMENDED`: 관련도 점수(`_score`) 기준
* `LATEST`: 생성일시 내림차순
* `PRICE_LOW`: 판매가 오름차순
* `PRICE_HIGH`: 판매가 내림차순
* `POPULAR`: 평점 및 리뷰 수 기준

모든 정렬에 `product_id` 오름차순을 추가하여 동일한 정렬 값을 가진 문서의 순서를 보장합니다.

### 4.2 커서 기반 페이지네이션

```java
private SearchScrollResponse<ProductPreviewResponse> executeSearch(
        String cursor, Long categoryId, String keyword, ProductSortType sortType,
        Double minPrice, Double maxPrice, int limit, List<String> optionFilters) {

    SearchHits<ProductDocument> hits = productSearchRepository.search(
            cursor, categoryId, limit, keyword, sortType, minPrice, maxPrice, optionFilters);

    List<ProductDocument> docs = hits.getSearchHits().stream()
            .map(SearchHit::getContent)
            .toList();

    boolean hasNext = docs.size() > limit;
    List<ProductDocument> result = hasNext ? docs.subList(0, limit) : docs;
    ProductDocument lastDoc = hasNext ? result.getLast() : null;
    Float lastScore = hasNext ? hits.getSearchHits().get(limit - 1).getScore() : null;

    List<Object> sortValues = lastDoc != null ? switch (sortType) {
        case RECOMMENDED -> List.of(lastScore, lastDoc.getProductId());
        case LATEST -> List.of(
                lastDoc.getCreatedAt().format(DateTimeFormatter.ISO_LOCAL_DATE_TIME),
                lastDoc.getProductId());
        case PRICE_LOW, PRICE_HIGH -> List.of(lastDoc.getBasePrice(), lastDoc.getProductId());
        case POPULAR -> List.of(
                lastDoc.getAverageRating() != null ? lastDoc.getAverageRating() : 0.0,
                lastDoc.getReviewCount() != null ? lastDoc.getReviewCount() : 0,
                lastDoc.getProductId());
    } : null;

    String nextCursor = cursorUtil.encode(sortValues);

    List<ProductPreviewResponse> responses = result.stream()
            .map(ProductPreviewResponse::fromDocument)
            .toList();

    return SearchScrollResponse.of(responses, nextCursor, hasNext);
}
```

`limit + 1`개를 조회하여 다음 페이지 존재 여부를 판단합니다.

마지막 문서의 정렬 값들을 추출하여 커서로 인코딩하고, 다음 요청 시 `search_after`로 사용합니다.

이를 통해 대량의 데이터에서도 안정적이고 빠른 페이지네이션을 구현했습니다.

## 5. 검색어 정규화 및 캐싱

### 5.1 검색어 정규화

```java
@Service
@RequiredArgsConstructor
public class KeywordNormalizedService {

    public String normalizeKeyword(String keyword) {
        if (keyword == null || keyword.isBlank()) {
            return null;
        }
        
        return keyword.trim()
                .toLowerCase()
                .replaceAll("\\s+", " ");
    }
}
```

검색어 정규화를 통해 캐시 히트율을 높이고 검색 로그 분석의 정확도를 개선했습니다.

공백 제거, 소문자 변환 등의 정규화 과정을 거쳐 동일한 의미의 검색어를 통합합니다.

### 5.2 검색 결과 캐싱

```java
@Override
public SearchScrollResponse<ProductPreviewResponse> searchProducts(
        String cursor, Long categoryId, String keyword, ProductSortType sortType,
        Double minPrice, Double maxPrice, int limit, List<String> optionFilters) {

    long startTime = System.currentTimeMillis();
    boolean cacheHit = false;
    SearchScrollResponse<ProductPreviewResponse> result;

    // 첫 페이지 + 키워드 검색 시 캐싱 로직
    if (cursor == null && keyword != null && !keyword.isBlank()) {

        // 검색 카운트 증가
        boolean shouldCache = cacheService.incrementSearchCount(keyword);

        // 캐시 키 생성
        String cacheKey = cacheService.generateCacheKey(
                keyword, categoryId, sortType.name(), minPrice, maxPrice);

        // 캐시 조회
        if (shouldCache && cacheKey != null) {
            result = cacheService.getCachedResult(cacheKey, ProductPreviewResponse.class);

            if (result != null) {
                cacheHit = true;
                logSearchEvent(keyword, categoryId, sortType, minPrice, maxPrice,
                        optionFilters, cursor, limit, result,
                        System.currentTimeMillis() - startTime, cacheHit);
                return result;
            }

            // 캐시 미스 - 검색 실행 후 캐싱
            result = executeSearch(cursor, categoryId, keyword, sortType,
                    minPrice, maxPrice, limit, optionFilters);
            cacheService.cacheSearchResult(cacheKey, result);

            logSearchEvent(keyword, categoryId, sortType, minPrice, maxPrice,
                    optionFilters, cursor, limit, result,
                    System.currentTimeMillis() - startTime, cacheHit);
            return result;
        }
    }

    // 일반 검색
    result = executeSearch(cursor, categoryId, keyword, sortType,
            minPrice, maxPrice, limit, optionFilters);

    logSearchEvent(keyword, categoryId, sortType, minPrice, maxPrice,
            optionFilters, cursor, limit, result,
            System.currentTimeMillis() - startTime, cacheHit);

    return result;
}
```

검색 횟수가 N회 이상인 인기 검색어의 첫 페이지 결과를 Redis에 캐싱합니다.

캐시 키는 `keyword + categoryId + sortType + minPrice + maxPrice` 조합으로 생성하여 동일한 검색 조건을 정확히 매칭합니다.

## 6. 성능 최적화 결과

### 6.1 description 필드 인덱싱 제외

```java
@Field(type = FieldType.Text, index = false)
private String description;
```

상품 설명은 검색 대상에서 제외하되, 조회 시에는 반환되도록 `index = false`로 설정했습니다.

이를 통해 인덱스 크기를 줄이고 검색 성능을 개선했습니다.

### 6.2 Analyzer 최적화

```json
{
  "analysis": {
    "analyzer": {
      "product_search_analyzer": {
        "tokenizer": "nori_tokenizer",
        "filter": [
          "lowercase",
          "nori_readingform",
          "nori_part_of_speech"
        ]
      }
    }
  }
}
```

한국어 형태소 분석을 위해 `nori_tokenizer`를 사용했습니다.

`nori_part_of_speech` 필터로 불필요한 조사나 어미를 제거하여 검색 품질을 향상시켰습니다.

## 7. 결론

Elasticsearch를 도입하면서 검색 기능을 체계적으로 구현했습니다.

자동완성, 키워드 검색, 복합 필터링, 다양한 정렬 방식, 커서 페이지네이션 등 실무에서 필요한 대부분의 검색 기능을 구현하였습니다.
