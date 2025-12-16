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



