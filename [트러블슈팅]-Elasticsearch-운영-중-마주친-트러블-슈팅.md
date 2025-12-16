## 0.들어가며
엘라스틱서치를 운영하면서 다양한 문제를 마주치고 이를 개선하였습니다. 

이번 문서에서는 해당 트러블 슈팅에 대한 내용을 공유합니다.

## 1. Too many open files

### 1.1 실제 로그
```text
[2025-12-11T03:58:24,165][WARN ][o.e.c.a.s.ClusterActionShard] [es-data-1]
---------------- 생략 ---------------------------
nested: EngineCreationFailureException[[products][2] failed to open reader on writer];
nested: FileNotFoundException
[/data/elasticsearch/nodes/0/indices/products/2/index/segments_1
(Too many open files)]; ]]
```

### 1.2 원인 분석
부하 테스트 중 Elasticsearch 노드에서 일부 샤드가 정상적으로 초기화되지 못하는 문제가 발생하였습니다.

로그를 확인한 결과, 샤드 복구 과정에서 `Too many open files` 오류가 반복적으로 발생하고 있다는 것을 알게 되었습니다.

이 오류는 Elasticsearch가 프로세스를 동시에 열 수 있는 파일 디스크립터(File Descriptor) 수가 OS에서 설정된 제한을 초과했을 때 발생합니다.

```bash
$ ulimit -n
1024
```

확인해보니 `1024`로 낮은 값으로 설정되어 있었습니다.

Elasticsearch는 샤드 하나당 수십 개 이상의 `Lucene segment` 파일을 사용하여 샤드 초기화 과정에서 위 설정은 디스크립터 한계에 도달할 수 밖에 없습니다.

<img width="871" height="209" alt="image" src="https://github.com/user-attachments/assets/0b3ad7b0-59f9-4c71-ae16-5f053e56641a" />

### 1.3 해결 방안

설정 값은 공식 문서 기준으로 65536 이상으로 설정해야 함을 알게 되었고 `docker-compose.yml`에 해당 설정값으로 Elasticsearch를 실행하도록 설정하였습니다.

```yaml
version: '3.8'

services:
  es-data-4:
========= 생략 ===========
    ulimits:
      nofile: { soft: 65536, hard: 65536 }
```

## 2. Max virtual memory areas vm.max_map_count [65530] is too low

### 2.1 실제 로그

```text
[2025-12-10T02:41:18,732][ERROR][o.e.b.ElasticsearchUncaughtExceptionHandler] [es-data-1]
uncaught exception in thread [main]
org.elasticsearch.bootstrap.StartupException: java.lang.RuntimeException:
bootstrap checks failed
[1] max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]

[2025-12-10T02:41:18,733][ERROR][o.e.b.Bootstrap] [es-data-1]
node validation exception
[1] bootstrap checks failed
```

### 2.2 원인 분석
위 로그는 EC2에서 Elasticsearch 실행 과정에서 `bootstrap check`에 실패하여 노드가 정상적으로 시작되지 않았습니다.

따라서 실행 중 해당 에러와 함께 노드 자체가 실행이 되지 않았습니다.

로그를 확인한 결과 Linux 커널의 가상 메모리 영역 수가 Elasticsearch 최소 요구 사항보다 낮게 설정됨을 알게 되었습니다.

`vm.max_map_count`는 하나의 프로세스가 동시에 사용할 수 있는 메모리 매핑 영역의 최대 개수를 의미합니다.

Elasticsearch는 Lucene 기반으로 동작하며, 인덱스 세그먼트를 메모리 맵 방식으로 로드하여 검색 성능을 확보하기 때문에 Elasticsearch에 무제한 주소 공간이 필요합니다.

<img width="870" height="256" alt="image" src="https://github.com/user-attachments/assets/6015fa05-2ace-4413-8909-329f084c49f2" />

### 2.3 해결 방법

해결 방법은 공식 문서를 참고하여 `vm.max_map_count`의 크기를 `262144` 이상으로 설정하였습니다.

```bash
# /etc/sysctl.conf
vm.max_map_count=262144
```

위와 같이 적용해야 노드를 재시작 해도 영구 반영이 됩니다.

## 3. 그 외 설정
지금부터의 설정은 직접 에러를 마주치진 않았지만, 공식 문서를 참고해서 설정을 진행했습니다.

### 3.1 TCP 재전송 타임아웃 줄이기
먼지 이 설정은 리눅에만 해당하고, EC2 인스턴스를 Amazon Linux 2023을 사용했기 때문에 아래와 같은 설정을 진행했습니다.

[공식문서] https://www.elastic.co/docs/deploy-manage/deploy/self-managed/system-config-tcpretries

<img width="896" height="558" alt="image" src="https://github.com/user-attachments/assets/7cf9c2f6-d260-48f0-94f1-a1222c5e6b38" />


### 3.2 Disable Swapping

[공식문서] https://www.elastic.co/docs/deploy-manage/deploy/self-managed/setup-configuration-memory

<img width="906" height="369" alt="image" src="https://github.com/user-attachments/assets/9f1bfd47-feb6-4ee1-aee0-c2f3fabf478f" />

```yaml
version: '3.8'

services:
  es-data-4:
========= 생략 ===========
      # 파일 디스크립터 제한 해제
      - bootstrap.memory_lock=true
```
