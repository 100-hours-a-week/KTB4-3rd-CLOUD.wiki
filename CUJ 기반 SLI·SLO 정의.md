## CUJ 별로 측정 가능하고 의미 있는 SLI 정의

CORE CUJ를 정의했다면 다음으로 CUJ 별로 CUJ 별로 어떤 지표를 설정하고 측정할 것인지 SLI 정의하는 과정에서 아래 질문에 대한 답을 찾아야 한다.


**어떤 API를 통해서 측정할 것인가?**\
**어떤 위치에서 측정할 것인가?**

위의 두 질문은 각각 게이트웨이나 프런트, 백엔드 등 각 CUJ별로 정확하게 측정할 수 있는 위치를 산정하고, CUJ별로 대표적인 API를 산정한다. 

다음으로 성공과 실패를 가르는 기준값(SLI criterion,서비스 수집 지표의 선정 기준)을 정의한다. 일반적으로 응답 시간과 응답 성공률로 측정하며 각 기준값은 다음과 같이 정의한다.

- 응답 시간: 전체 요청에 대한 응답 시간의 몇 퍼센타일을 기준으로 삼을 것인지, 그 기준 응답 시간이 얼마 이내여야 성공으로 간주할 것인지 정의한다.
- 응답 성공률: 측정 시간 동안 응답 성공률이 얼마여야 하는지 정의한다.

기준값 정의가 중요한 이유는 성공과 실패를 구분하는 기준이 명확해야 SLO 달성 여부를 측정할 수 있다. 

<br>


### 1. 어떤 API를 통해서 측정할 것인가

지표를 복잡하게 계산할 필요 없이 각 CUJ별 대표적인 API를 선정해서 측정하면 된다. 

- 동행모집 참여자 CUJ: 주변 동행모집 탐색 → 상세 확인 → 채팅방 참여 → 채팅 시작
- 동행모집 모집자 CUJ: 경로·시간 입력 → 동행모집 게시글 등록 → 참여자 합류 확인 → 채팅 시작
- 택시팟 매칭 CUJ: 출발지·목적지·시간 입력 → 택시팟 자동 매칭 시작 → 매칭 상태 확인 → 채팅 시작


택시팟은 시스템이 조건이 같은 기존 모집 중인 팟에 사용자를 합류시키거나 새로운 팟을 생성한다. 별도의 참여 요청과 모집자 수락 단계는 없다.

#### 1-1. 동행모집 참여자 CUJ SLI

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

### 최종 대표 SLI의 API 선정

| CORE CUJ | 대표 API | 대표 SLI |
|---|---|---|
| 동행모집 참여자 | `POST /companion-posts/{companion_id}/participants` | 채팅 참여 성공률 |
| 동행모집 모집자 | `POST /companion-posts` | 동행모집 등록 성공률 |
| 택시팟 매칭 | `POST /taxi-pots` | 택시팟 매칭 시작 성공률 |
| 공통 채팅 경험 | `GET /chat-rooms/{room_id}` | 채팅방 진입 성공률 |
| 공통 실제 대화 | `POST /chat-rooms/{room_id}/messages` | 메시지 전송 성공률 |

채팅 API의 성공 조건은 메시지 전송은 신규 생성 시 `201`, 동일한 `client_message_id`를 이용한 정상 재시도 시 `200`이므로 두 응답을 모두 성공으로 판정해야 한다.


<br>

---
### 2. 어떤 위치에서 측정할 것인가?

