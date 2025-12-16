## 들어가기

`GenerationType.IDENTITY` 전략을 사용하면 Hibernate의 **JDBC 배치 삽입 기능이 내부적으로 비활성화**됩니다.  
이 현상은 단순한 Hibernate의 선택이 아니라, **ORM → JDBC 드라이버 → 데이터베이스**라는 세 계층에서 동시에 발생하는 근본적인 요구사항 불일치 때문입니다.

## 1. 세 계층의 요구사항 불일치

### 1-1. ORM 계층 (Hibernate 영속성 컨텍스트)
Hibernate의 영속성 컨텍스트는 엔티티를 관리하기 위해 `persist()` 호출 **즉시** 해당 엔티티의 **고유 ID를 반드시 알아야** 합니다.  
영속성 컨텍스트는 내부적으로 `(Entity Type + ID)`를 키로 사용하여 엔티티를 식별하기 때문입니다.

### 1-2. 데이터베이스 계층
`IDENTITY` (Auto_Increment) 전략은 INSERT 문이 실제 실행되고 나서야 비로소 ID가 생성됩니다.  
즉, ID는 ORM이 `persist()`를 호출한 시점이 아니라 **DB가 INSERT를 처리한 후에야** 알 수 있습니다.

### 1-3. JDBC 드라이버 계층
생성된 키를 회수하는 표준 방법인 `Statement.getGeneratedKeys()`는  
`executeBatch()` 호출 후에 키를 반환하는 동작이 JDBC 스펙에서 **"implementation-defined"** (구현 의존)라고 명시되어 있습니다.  
대부분의 JDBC 드라이버는 배치 삽입 후 생성된 키들을 신뢰할 수 있게 반환하지 않기 때문에, Hibernate는 이 기능에 의존할 수 없습니다.

→ 위 세 가지 이유로 인해 `GenerationType.IDENTITY`를 사용하면 **배치 삽입을 포기**할 수밖에 없습니다.

## 2. 영속성 컨텍스트와 ID 획득 시점

| 전략                  | ID 획득 시점          | 배치 삽입 가능 여부 | 비고                                      |
|-----------------------|-----------------------|---------------------|-------------------------------------------|
| SEQUENCE, TABLE       | 사전 획득 (Pre-insert) | 가능                | ID를 미리 할당 → ActionQueue에 쌓아둘 수 있음 |
| IDENTITY              | 사후 획득 (Post-insert)| 불가능              | INSERT 실행 직후 ID를 바로 회수해야 함      |

`@Id`에 생성 전략이 명시되지 않은 경우 Hibernate는 `merge()` 방식으로 동작하는데, 이는 엔티티를 복사하는 오버헤드가 발생하므로 반드시 생성 전략을 명확히 지정하는 것이 좋습니다.

## 3. Hibernate의 쓰기 지연 메커니즘과 ActionQueue

Hibernate는 트랜잭션 중 발생하는 모든 DML을 **ActionQueue**라는 메모리 버퍼에 쌓아두었다가 flush 시점에 일괄 실행합니다.  
`hibernate.jdbc.batch_size > 0` 설정 시 동일한 유형의 SQL을 모아서 `PreparedStatement.executeBatch()`로 한 번에 날리는 것이 바로 JDBC 배치입니다.

하지만 `IDENTITY` 엔티티가 등장하는 순간 다음 일이 발생합니다.

1. **강제 flush 발생**  
   새로운 IDENTITY 엔티티를 persist() 하면, Hibernate는 ActionQueue에 쌓여 있던 **모든 INSERT 작업을 즉시 flush**합니다.
2. **즉시 단건 INSERT 실행**  
   IDENTITY 엔티티는 배치에 포함되지 않고 바로 DB로 날아갑니다.  
   → 이유: DB로부터 생성된 ID를 당장 받아와서 영속성 컨텍스트에 등록해야 하기 때문.

결과적으로 해당 트랜잭션 안에서 IDENTITY 엔티티가 한 번이라도 저장되면, 그 시점 이후의 모든 INSERT 배치 계획이 깨집니다.

## 4. JDBC 스펙의 모호성 – getGeneratedKeys()와 executeBatch()

JDBC 4.2 스펙 13.6절에도 여전히 명시되어 있습니다.

> After a call to `executeBatch()`, the behavior of `getGeneratedKeys()` is implementation-defined.

즉, 표준이 배치 후 생성 키 반환을 보장하지 않기 때문에 Hibernate는 안전을 위해 배치를 포기하는 것이 맞는 선택입니다.

## 결론

- 대량 삽입(예: 배치 job, 초기 데이터 로딩)이 필요한 테이블은 **IDENTITY를 사용하지 마세요**.
- MySQL에서 사용 가능한 옵션  
  JDBC URL에 `rewriteBatchedStatements=true`를 추가하면 드라이버가 여러 INSERT를 `INSERT INTO ... VALUES (...), (...), ...` 형태로 재작성해 주므로 어느 정도 성능 향상이 있긴 합니다. 하지만 이것은 **Hibernate의 JDBC 배치와는 별개의 기능**입니다.

`GenerationType.IDENTITY`는 구현이 가장 간단하지만, **유의할 점이 있으니 참고하세요**.