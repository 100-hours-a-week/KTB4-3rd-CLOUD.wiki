## CUJ 별로 측정 가능하고 의미 있는 V1의 SLI 정의

CORE CUJ를 정의했다면 다음으로 CUJ 별로 CUJ 별로 어떤 지표를 설정하고 측정할 것인지 V1에서의 SLI 정의하는 과정에서 아래 질문에 대한 답을 찾아야 한다.


- **어떤 위치에서 지표를 수집할 것인가?**
- **어떤 API를 통해서 측정할 것인가?**
- **어떤 결과를 성공과 실패로 구분할 것인가?**
- **응답속도와 성공률 외에 어떤 품질을 보장해야 하는가?**

기본적을 어떤 API를 통해서 관측하고 어떤 위치에서 지표를 수집할 것인지에 대해서는 게이트웨이나 프런트, 백엔드 등 각 CUJ별로 SLI를 정확하게 확인할 수 있는 위치를 산정하고, 측정할 API를 정해야 정의한 기준값에 대해 성공과 실패를 판단할 수 있다. 

CUJ별로 사용자가 다음 단계로 넘어가기 위해 반드시 통과해야 하는 API를 핵심 체크포인트로 선정하는 것이 필요하다. 또한 성공과 실패를 가르는 기준값(*SLI criterion,서비스 수집 지표의 선정 기준*)을 정의하는 과정에서 성공과 실패를 구분하는 기준값이 명확해야 SLO 달성 여부에 추가적으로 개별 요청이나 이벤트가 좋은 결과인지 나쁜 결과인지 구분할 수 있기 때문에 기준값 정의는 중요하다.


### SLI 유형과 품질 지표
SLI는 서비스 품질을 나타내는 실제 측정 지표이다. 따라서 모니터링 시스템이 수집하는 메트릭이 SLI가 되고, 이 값이 SLO 목표를 달성하는지 계속 추적해 운영하는 서비스의 장애 알림 시스템을 구축한다.

#### 1. 가용성
유효한 요청 중 정상적으로 처리된 요청의 비율이다.
```
성공 요청 수 ÷ 유효 요청 수
```

#### 2. 지연시간
게이트웨이에서는 서버 요청시간을, 프런트엔드에서는 사용자 행동부터 화면 완료까지의 체감시간을 측정해 SLI/SLO를 정의한다.
- p50: 일반적인 사용자 경험
- p95: 대부분 사용자의 경험
- p99: 피크 시간대 꼬리 지연
  
#### 3. 정합성
빠르게 처리되더라도 잘못된 매칭 결과를 만들면 좋은 품질이 아니기 때문에 추가한다. 
- 정원 초과 건수
- 중복 참여 건수
- 응답 인원수와 실제 참여자 수 불일치
- 하나의 사용자가 여러 택시팟에 동시에 매칭된 건수
- 메시지 중복·유실·순서 오류


<br>

---
### 1. 어떤 위치에서 지표를 수집할 것인가?

핵심 사용자 여정에서 거쳐가는 API 경로에 대해 세부적으로 어떤 컴포넌트를 거쳐서 관측할 위치를 정하기에 앞서 현재 아키텍쳐 구조에서 각 컴포넌트 별 어떤 정보를 수집하는지, 수집된 정보가 어떤 결과값으로 해석되는 지 정의부터 한다. 


| 측정 위치 | 측정 대상 | 의미 |
|---|---|---|
| 프런트엔드 | 클릭부터 화면 표시·채팅방 연결까지 걸린 시간, 사용자 오류 | 사용자가 실제로 체감한 속도와 완료 여부 |
| Nginx | 요청 수, HTTP 상태 코드, 전체 요청시간, 타임아웃 | 외부 요청이 서비스 경계에서 정상 처리됐는지 |
| 백엔드 애플리케이션 | 처리시간, 비즈니스 결과 코드, 상태 전이 결과 | API가 의도한 업무를 정상적으로 수행했는지 |
| WebSocket 클라이언트·서버 | 연결 성공, 연결시간, 재연결, 메시지 전달·저장 | 실시간 채팅 품질 |
| HikariCP·MySQL | 커넥션 대기, 쿼리 시간, row lock, 정합성 오류 | SLI 악화 원인을 진단하기 위한 내부 지표 |


---

### 2. 어떤 API를 통해서 측정할 것인가

지표를 복잡하게 계산할 필요 없이 각 CUJ별 대표적인 API를 선정해서 측정하면 된다. 

- 동행모집 참여자 CUJ: 주변 동행모집 탐색 → 상세 확인 → 채팅방 참여 → 채팅 시작
- 동행모집 모집자 CUJ: 경로·시간 입력 → 동행모집 게시글 등록 → 참여자 합류 확인 → 채팅 시작
- 택시팟 매칭 CUJ: 출발지·목적지·시간 입력 → 택시팟 자동 매칭 시작 → 매칭 상태 확인 → 채팅 시작


택시팟은 시스템이 조건이 같은 기존 모집 중인 팟에 사용자를 합류시키거나 새로운 팟을 생성한다. 별도의 참여 요청과 모집자 수락 단계는 없다.

#### 2-1. 동행모집 참여자 CUJ SLI

| 단계 | 측정 API | 성공 판정 | SLI |
|---|---|---|---|
| 주변 모집 탐색 | `GET /map-pins?...` | HTTP `200` | 지도 핀 조회 성공률, p95 응답시간 |
| 주변 모집 목록 탐색 | `GET /nearby-posts?...` | HTTP `200` | 주변 게시글 조회 성공률, p95 응답시간 |
| 상세 확인 | `GET /companion-posts/{companion_id}` | HTTP `200` | 동행모집 상세 조회 성공률, p95 응답시간 |
| 채팅방 참여 | `POST /companion-posts/{companion_id}/participants` | HTTP `201`, `chat_room_id` 존재 | 채팅 참여 성공률, p95 응답시간 |
| 채팅방 진입 | `GET /chat-rooms/{room_id}` | HTTP `200`, `kind=COMPANION` | 채팅방 진입 성공률, p95 응답시간 |
| 실제 대화 시작 | `POST /chat-rooms/{room_id}/messages` | HTTP `200` 또는 `201` | 첫 메시지 전송 성공률, p95 응답시간 |


#### 대표 API

```http
POST /companion-posts/{companion_id}/participants
```

이 API가 성공하면 `chat_room_id`가 반환되므로, 참여자가 모집을 발견한 후 실제 동행 채팅에 합류했다는 것을 가장 직접적으로 측정할 수 있다.

- Good event: HTTP `201` 및 `data.chat_room_id` 존재
- Bad event: HTTP `500`, 타임아웃
- 별도 차단 응답:
  - `404 POST_NOT_FOUND`
  - `409 ALREADY_JOINED`
  - `COMPANION_POST_CLOSED`

#### 1-2. 동행모집 모집자 CUJ SLI

| 단계 | 측정 API | 성공 판정 | SLI |
|---|---|---|---|
| 경로·시간 입력 및 모집 등록 | `POST /companion-posts` | HTTP `201`, `id`와 `chat_room_id` 존재 | 모집글 등록 성공률, p95 응답시간 |
| 등록 결과 확인 | `GET /companion-posts/{companion_id}` | HTTP `200` | 등록 게시글 조회 성공률, p95 응답시간 |
| 참여자 합류 확인 | `GET /companion-posts/{companion_id}` | HTTP `200`, `participants` 또는 `current_count` 반영 | 참여 현황 조회 성공률, p95 응답시간 |
| 채팅방 진입 | `GET /chat-rooms/{room_id}` | HTTP `200`, `kind=COMPANION` | 채팅방 진입 성공률, p95 응답시간 |
| 실제 대화 시작 | `POST /chat-rooms/{room_id}/messages` | HTTP `200` 또는 `201` | 메시지 전송 성공률, p95 응답시간 |


#### 대표 API

```http
POST /companion-posts
```

- Good event: HTTP `201`, `data.id`와 `data.chat_room_id` 존재
- Bad event: HTTP `500`, 타임아웃
- 별도 차단 응답:
  - `400 VALIDATION_ERROR`
  - `422 DEPARTURE_TIME_PASSED`
  - `422 SAME_ORIGIN_DEST`
  - `422 RECRUIT_COUNT_OUT_OF_RANGE`

현재로써는 모집자가 참여자를 검토하거나 수락하는 API가 없고, 참여자는 참여 API 호출과 동시에 채팅방에 들어가게 된다. 따라서 모집자 CUJ의 `요청자 확인 → 수락`이 아닌 **`참여자 합류 확인`** 이 맞다.


#### 1-3. 택시팟 매칭 CUJ SLI

| 단계 | 측정 API | 성공 판정 | SLI |
|---|---|---|---|
| 출발지·목적지·시간 입력 및 매칭 시작 | `POST /taxi-pots` | HTTP `201`, `id`, `chat_room_id`, `status=RECRUITING` | 택시팟 매칭 시작 성공률, p95 응답시간 |
| 현재 매칭 확인 | `GET /users/me/current-taxi-pot` | HTTP `200`, `data` 존재 | 진행 중인 매칭 조회 성공률, p95 응답시간 |
| 매칭 상세 확인 | `GET /taxi-pots/{companion_id}` | HTTP `200` | 택시팟 상세 조회 성공률, p95 응답시간 |
| 채팅방 진입 | `GET /chat-rooms/{room_id}` | HTTP `200`, `kind=TAXI_POT` | 택시팟 채팅방 진입 성공률, p95 응답시간 |
| 실제 대화 시작 | `POST /chat-rooms/{room_id}/messages` | HTTP `200` 또는 `201` | 메시지 전송 성공률, p95 응답시간 |


#### 대표 API

```http
POST /taxi-pots
```

- Good event: HTTP `201`
- 추가 성공 조건:
  - `data.id` 존재
  - `data.chat_room_id` 존재
  - `data.status=RECRUITING`
- Bad event: HTTP `500`, 타임아웃
- 핵심 차단 응답:
  - `409 BANK_ACCOUNT_REQUIRED`: 사용자 선행조건 미충족
  - `409 MATCH_ALREADY_IN_PROGRESS`: 기존 매칭 존재
  - `409 MATCH_BUSY`: 동시성 또는 매칭 처리 문제
  - `422 DEPARTURE_TIME_PASSED`
  - `422 DEPARTURE_TIME_TOO_FAR`
  - `422 SAME_ORIGIN_DEST`

특히 `MATCH_BUSY`는 사용자가 올바른 값을 입력했음에도 시스템이 매칭을 처리하지 못한 경우이므로, 일반적인 사용자 오류와 분리하여 운영 지표로 관리하는 것이 필요한 오류값이다.

<br>





---
### 참고 문헌 
[DevOps·MLOps·AIOps 실전 가이드: 설계·구현부터 운영까지](https://wikidocs.net/341086)