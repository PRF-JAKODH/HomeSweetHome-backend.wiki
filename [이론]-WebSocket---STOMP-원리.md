

# 💬 실시간 채팅 이론 정리 (WebSocket & STOMP)

이 문서는 **HomeSweetHome 채팅 기능 구현에 앞서 필요한 핵심 이론**을 정리한 페이지입니다.
WebSocket과 STOMP의 역할을 분리하여 설명하고,
**Spring 기반 채팅 시스템에서 메시지가 어떻게 흐르는지**를 구조적인 이해를 위해 공부한 내용입니다.

---

## 1. WebSocket이란?

**WebSocket은 단일 TCP 연결을 통해 서버와 클라이언트 간에 실시간 양방향 통신을 지원하는 네트워크 프로토콜**입니다.

기존 HTTP의 요청–응답(Request–Response) 모델과 달리,
**전이중(Full-Duplex)** 통신을 지원하여 클라이언트와 서버가 **동시에 데이터를 주고받을 수 있습니다.**

### WebSocket의 주요 특징

* 단일 지속 연결(Persistent Connection)
* 매우 낮은 지연 시간(Low Latency)
* HTTP 요청 반복이 없어 오버헤드가 낮음
* 텍스트 및 바이너리 데이터 전송 가능
* 실시간 서비스에 적합
* 표준 프로토콜 (RFC 6455)

### 활용 사례

* 실시간 채팅, 온라인 게임, 실시간 알림, 금융 데이터 스트리밍, IoT 디바이스 상태 전송

---

## 2. WebSocket vs HTTP

| 구분    | WebSocket         | HTTP                   |
| ----- | ----------------- | ---------------------- |
| 통신 방식 | 전이중 (Full-Duplex) | 반이중 (Request–Response) |
| 연결 방식 | 지속 연결             | 요청마다 연결/종료             |
| 지연 시간 | 매우 낮음             | 상대적으로 높음               |
| 스트리밍  | 적합                | 비효율적                   |
| 오버헤드  | 낮음                | 높음                     |

➡ **지속 연결 + 양방향 통신**은 실시간 서비스의 핵심 조건입니다.

---

## 3. WebSocket 동작 방식

### 1) Handshake (HTTP → WebSocket 업그레이드)

WebSocket 통신은 HTTP 요청으로 시작되며,
`Upgrade: websocket` 헤더를 통해 프로토콜 전환이 이루어집니다.
```http
GET /websocket HTTP/1.1
Upgrade: websocket            -- 1
Connection: Upgrade           -- 2
Sec-WebSocket-Key: Uc9l9TMkWGbHFD2qnFHltg==
Sec-WebSocket-Protocol: v10.stomp, v11.stomp
Sec-WebSocket-Version: 13
Origin: http://localhost:8080
````

서버가 WebSocket을 지원하면 승인하여 응답

```http
HTTP/1.1 101 Switching Protocols         -- 1
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: 1qVdfYHU9hPOl4JYYNXF623Gzn0=
Sec-WebSocket-Protocol: v10.stomp
```

→ 이 순간부터 HTTP가 아니라 WebSocket 프로토콜로 전환됨.



* 클라이언트: WebSocket 사용 요청
* 서버: WebSocket 지원 시 `101 Switching Protocols` 응답
* 이후 통신은 **HTTP가 아닌 WebSocket 프로토콜**로 진행

---

### 2) Frame 기반 데이터 전송

WebSocket은 데이터를 **프레임(Frame)** 단위로 전송합니다.

프레임 종류:

* Text Frame
* Binary Frame
* Ping / Pong (연결 상태 확인)
* Close Frame

연결이 유지되는 동안 **끊김 없이 실시간 전송**이 가능합니다.

---

## 4. STOMP란?

<img width="687" height="295" alt="image" src="https://github.com/user-attachments/assets/408cf682-83d4-4f4a-a2c5-2074237ac110" />


STOMP는 **WebSocket 위에서 동작하는 메시징 프로토콜**입니다.

> WebSocket이 통신 통로(전화선)라면,
> STOMP는 그 위에서 사용하는 대화 규칙(메시지 형식)입니다.

STOMP를 사용하면:

* 메시지 구조가 명확해지고
* Publish / Subscribe 모델을 쉽게 구현할 수 있으며
* WebSocket 저수준 API를 직접 다루지 않아도 됩니다.

---

## 5. STOMP 프레임 구조

STOMP 통신은 HTTP와 유사한 **프레임 구조**를 가집니다.

구성 요소:

1. **Command** – 무엇을 할 것인지 (CONNECT, SEND, SUBSCRIBE 등)
2. **Headers** – 메타데이터 (destination, id 등)
3. **Body** – 실제 메시지 내용

---

## 6. STOMP 기반 채팅 동작 흐름

### 단계 1. 연결 수립 (CONNECT)

| 방향              | 명령        | 의미          |
| --------------- | --------- | ----------- |
| Client → Server | CONNECT   | STOMP 사용 선언 |
| Server → Client | CONNECTED | STOMP 연결 승인 |


### 단계 2. 채팅방 구독 (SUBSCRIBE)

| 주체              | 명령        | 설명                   |
| --------------- | --------- | -------------------- |
| Client → Server | SUBSCRIBE | 특정 채팅방 메시지 수신 등록     |
| Server 내부       | 브로커 등록    | 해당 클라이언트를 구독자 목록에 추가 |


### 단계 3. 메시지 전송 및 수신 (SEND → MESSAGE)

| 주체               | 명령      | 역할                      |
| ---------------- | ------- | ----------------------- |
| Client → Server  | SEND    | 메시지 발행 요청               |
| Server           | 처리      | Controller에서 비즈니스 로직 수행 |
| Broker → Clients | MESSAGE | 구독자에게 메시지 브로드캐스트        |

---

## 7. Spring STOMP Prefix 설계 (중요)

Spring에서는 **메시지의 처리 주체를 구분하기 위해 Prefix를 분리**합니다.

| Prefix           | 역할         | 처리 주체                        |
| ---------------- | ---------- | ---------------------------- |
| `/pub`, `/app`   | 서버 로직 호출   | `@MessageMapping` Controller |
| `/sub`, `/topic` | 메시지 브로드캐스트 | Spring Message Broker        |

### convertAndSend 사용 시 주의점

* Controller는 `/pub` 메시지를 처리한 후
* **브로커에게 전달할 때는 `/sub` Prefix를 제외한 destination만 사용**
* 이를 잘못 사용하면 **메시지 수신 누락 / 카운트 불일치 문제**가 발생할 수 있음

---

## 최종 정리

* **WebSocket**: 실시간 양방향 통신을 위한 전송 계층
* **STOMP**: 메시지를 규칙적으로 주고받기 위한 상위 프로토콜
* **Spring STOMP**: Controller와 Broker 역할을 Prefix로 명확히 분리
* 채팅 시스템의 핵심은
  → *연결 유지*
  → *메시지 라우팅*
  → *브로드캐스트 구조 이해*


### 동작 흐름
<img width="1000" height="1400" alt="image" src="https://github.com/user-attachments/assets/aea3b06c-0620-4fa1-acb4-10d169f4c670" />


---

[참고자료] 