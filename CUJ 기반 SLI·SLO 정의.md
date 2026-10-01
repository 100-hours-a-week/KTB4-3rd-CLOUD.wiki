## V1의 핵심 사용자 여정 별로 SLI/SLO 정의

[V1의 핵심 사용자 여정(Core User Journey) 정의](https://github.com/100-hours-a-week/KTB4-3rd-CLOUD/wiki/%ED%95%B5%EC%8B%AC-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%97%AC%EC%A0%95-CUJ-%EC%A0%95%EC%9D%98) 문서에서 V1 서비스에서 사용자가 경험하는 핵심 기능을 정의했다. \
이 문서에서는 V1의 사용자 핵심 여정 과정에서 어떤 API 경로를 거치고 그 경로에서 어디서 SLI를 수집할 것인지 정의한다. 이후 성공과 실패를 가르는 기준값이 되는 V1의 SLI/SLO 지표를 선정한다. 


**1. 어떤 API를 통해서 측정할 것인가?**\
**2. 어떤 위치에서 지표를 수집할 것인가?**\
**3. 어떤 결과를 성공과 실패로 구분할 것인가?**\
**4. 응답속도와 성공률 외에 어떤 품질을 보장해야 하는가?**


위의 질문에 대해서 답을 찾아가며 V1의 SLI/SLO 지표를 정의한다. 

<br>
<br>

## 1. 어떤 API를 통해서 측정할 것인가

앞서 핵심 사용자 여정을 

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






---
### 참고 문헌 
[DevOps·MLOps·AIOps 실전 가이드: 설계·구현부터 운영까지](https://wikidocs.net/341086)