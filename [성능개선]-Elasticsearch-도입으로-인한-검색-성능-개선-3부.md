## 4. 사용자 검색 패턴 분석
이전 2부에서 코디네이터 노드 2개와 데이터 노드 5개를 이용하여 데이터 5000만개 기준 P95 3초대를 달성하였습니다.

하지만 아직 목표치인 P95 2초대에 진입하지 못하여 이를 검색어 캐싱으로 해결해보려고 합니다.

### 4.1 검색어 캐싱이란?
검색어 캐싱이란, 특정 인기 검색어로 검색하는 경우 해당 검색어의 첫 페이지가 캐싱되어 있는 것을 의미합니다.

따라서 어떤 검색어를 인기 검색어로 설정해야 할 지 고민을 하게 되었고, 검색어 캐싱 과정을 도식화했습니다.

### 4.2 인기 검색어 캐싱 과정
<img width="545" height="356" alt="image" src="https://github.com/user-attachments/assets/429fb570-a87d-486f-95b1-c13c3a1b1f2b" />

위와 같이 N회 이상 조회 시에 캐싱을 하도록 설정을 하였습니다.

먼저 사용자가 입력한 검색어 중 20%만 인기 검색어로 설정하는 시나리오로 테스트를 진행하기로 결정하였습니다.

이러한 조건에서 N의 크기를 구하기 위해 사용자 로그를 시각화 및 분석을 해야겠다는 생각을 하게 되었습니다.

### 4.3 검색 로그

**SearchLog 이벤트 클래스 생성**

```java
@Getter
@Builder
public class SearchLogEvent {

    // 기본 정보
    private String searchId;
    private LocalDateTime timestamp;
    private String searchType;

    // 검색 조건
    private String originalKeyword;
    private String normalizedKeyword;
    private Long categoryId;
    private String sortType;
    private Double minPrice;
    private Double maxPrice;
    private List<String> optionFilters;

    // 검색 결과
    private Integer resultCount;
    private Long searchDuration;
    private Boolean cacheHit;
    private Float maxScore;
}
```

**검색 로그 저장 서비스 코드**
```java
@Slf4j
@Service
@RequiredArgsConstructor
public class SearchLogService {

    private final ElasticsearchOperations elasticsearchOperations;

    /**
     * 검색 로그 비동기 저장
     */
    @Async("productEventExecutor")
    public void logSearch(SearchLogEvent event) {
        try {
            SearchLogDocument document = SearchLogDocument.from(event);
            elasticsearchOperations.save(document);

            log.info("검색 로그 저장: {} - keyword=[{}], results={}, duration={}ms, cache={}",
                    event.getSearchType(),
                    event.getNormalizedKeyword(),
                    event.getResultCount(),
                    event.getSearchDuration(),
                    event.getCacheHit());

        } catch (Exception e) {
            log.error("검색 로그 저장 실패", e);
        }
    }
// 생략 -------------------
```

위와 같이 검색 작업이 요청되었을 때 비동기로 `logSearch`를 호출하여 Elasticsearch에 저장되도록 하였습니다.

### 4.4 Kibana 로그 시각화
이후 수집한 데이터를 시각화 하는 작업을 진행하였습니다.

**로그 적재 확인**

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/08f0ff64-4a46-491f-a8aa-b2a01c27ef86" />

위와 같이 검색 로그가 적재되고 있음을 확인하였습니다.

여기서 가장 중요한 필드는 `cache_hit`으로 캐싱 여부를 필터링할 수 있는 필드입니다.

**인기 검색어 비율 확인**

<img width="480" height="390" alt="image" src="https://github.com/user-attachments/assets/1bf32a5f-7253-448a-bccc-7605e57695b5" />

N의 값을 변경하면서 캐싱된 검색어의 비율을 `Kibana`를 통해 지속적으로 확인한 결과 N = 8회로 설정할 때 약 **20%** 비율이 됨을 확인할 수 있었습니다.

### 4.5 부하 테스트 결과

**테스트 조건**

* `Spring Server` : t3.small
* `Elasticsearch DB` : m5a.2xlarge(데이터), m5a.xlarge(코디네이트)
* `Document` : 5000만개
* `Node` : 5 Data (3 Master 후보) + 2 Coord
* `Shard` : `5 Primary`, `1 Replica`

<img width="900" height="700" alt="image" src="https://github.com/user-attachments/assets/e83c670d-5f75-4f7a-8a21-88e67e299c7b" />

해당 캐싱 비율로 테스트를 진행해본 결과 이전 P95 3초대에서 P95가 700ms 부근으로 크게 성능이 향상 되었습니다.

하지만 위 테스트는 실제 사용자 검색 경험에 따라 N의 크기를 적절하게 설정하지 못한 아쉬움이 있습니다.

## 4. 결론
최종적으로 Elasticsearch를 도입하면서 검색 부분에서 5000만개 상품 데이터 기준(100RPS)으로 59s -> 700ms로 큰 성능 고도화를 이루어냈습니다.

이번 프로젝트를 통해 실제 운영 환경을 가정한 아키텍처 구성을 통해 검색 성능의 한계를 단계적으로 확장을 해보았습니다.

다만 부하 테스트 환경에서 다양한 테스트 케이스를 진행하지 못했던 점과 쿼리 분석을 충분히 하지 못한 것에 대한 점이 아쉬움으로 남습니다.

_마지막 문서에서 Elasticsearch 운영 중 마주친 트러블슈팅에 대해 다루고 마무리하도록 하겠습니다._
