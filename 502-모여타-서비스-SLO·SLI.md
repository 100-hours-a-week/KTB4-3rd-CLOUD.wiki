# 모여타 서비스 SLO·SLI


모여타의 서비스 목적, 핵심 사용자 여정, V1 인프라 구조와 부하테스트 결과를 바탕으로 운영 환경에서 사용할 SLI(Service Level Indicator), SLO(Service Level Objective), 오류 예산과 운영 정책을 정의한다.


## 공식 문서에 따른 정의 원칙

Google SRE는 SLI를 서비스 수준을 나타내는 정량적 지표, SLO를 SLI가 달성해야 하는 목표값 또는 범위로 정의한다. 또한 사용자 요청형 서비스에서는 가용성, 지연시간, 처리량을 대표적인 지표로 들고, 데이터의 정확성도 모든 시스템이 관찰해야 하는 속성으로 제시한다. 평균 지연시간은 긴 꼬리 지연을 가릴 수 있으므로 백분위수 또는 임계시간 이내의 좋은 이벤트 비율을 사용하는 것이 적절하다. [Google SRE: Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)

Google SRE Workbook은 SLI를 다음 비율로 표현할 것을 권장한다. [Google SRE Workbook: Implementing SLOs](https://sre.google/workbook/implementing-slos/)

```text
SLI = 좋은 이벤트 수 / 유효한 전체 이벤트 수
```

AWS CloudWatch Application Signals도 요청 기반 SLO를 `좋은 요청 수 / 전체 요청 수`로 계산하며, 지연시간과 가용성을 핵심 SLI로 권장한다. 롤링 윈도우는 최근 사용 경험을 추적하는 데 적합하다. [AWS CloudWatch: Service level objectives](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-ServiceLevelObjectives.html)

이에 따라 모여타는 다음 원칙을 적용한다.

1. 사용자에게 보이는 결과를 측정한다. CPU, heap, HikariCP 대기 수는 원인을 찾는 진단 지표이며 SLI가 아니다.
2. 성공과 속도를 분리하지 않는다. 성공했어도 사용자가 기다릴 수 없는 시간에 끝난 요청은 지연시간 SLI에서 나쁜 이벤트다.
3. 평균 대신 좋은 이벤트 비율과 p95·p99를 함께 본다. SLO 판정은 좋은 이벤트 비율로 하고 p95·p99는 원인 분석과 추세 확인에 사용한다.
4. 탐색, 거래성 쓰기, WebSocket 연결, 채팅 저장을 같은 요청으로 평균내지 않는다. 사용자 영향과 병목이 서로 다르기 때문이다.
5. 데이터 정합성 위반은 일반 오류 예산으로 상쇄하지 않는다. 좌석 초과 승인, 중복 정산, 승인된 메시지 유실은 한 건도 즉시 조사하는 보호 지표로 둔다.
6. 초기 목표는 운영하면서 분기마다 재검토한다. 현재 성능을 그대로 목표로 복사하거나 처음부터 100%를 목표로 하지 않는다.

공식 문서는 SLI의 정의와 목표를 정하는 방법을 제공하지만 모든 서비스에 공통인 99.9% 또는 500 ms를 규정하지는 않는다. 이 문서의 수치는 모여타의 사용자 기대, 팀·예산 제약, 단일 인스턴스 구조와 부하테스트를 근거로 팀이 채택하는 초기 목표다.

## 서비스 중요도와 측정 범위

### 1. 핵심 사용자 가치

| 사용자 가치 | 사용자에게 필요한 결과 | 신뢰성 관점 |
| --- | --- | --- |
| 적합한 팟 발견 | 주변 팟 목록과 상세를 빠르게 확인 | 조회 가용성·지연시간 |
| 확실한 참여 상태 | 좌석 초과 없이 참여 요청·승인 결과 확인 | 쓰기 가용성·지연시간·정합성 |
| 원활한 이동 조율 | 채팅방 연결, 메시지 전송과 재접속 | 연결 성공률·메시지 저장 성공률 |
| 투명한 정산 | 참여자와 금액이 맞고 상태가 보존됨 | 쓰기 성공률·정합성·지속성 |

### 2. SLO 적용 범위

- 환경: 실제 사용자가 접근하는 Prod
- 진입점: 공개 HTTPS·WSS 주소의 Nginx부터 사용자 결과까지
- 평가 윈도우: 최근 28일 롤링 윈도우
- 보고 주기: 일간 대시보드, 주간 검토, 릴리즈 전 오류 예산 확인
- 포함 시간: 계획 배포와 운영 작업을 포함한 24시간 전체
- 요청 구분: URI 원문이 아니라 정규화한 route template과 operation class 사용

28일은 항상 주말이 네 번 포함되어 출퇴근 중심 서비스의 요일 구성 차이를 줄이고, 월말에 장애가 사라진 것처럼 보이지 않게 한다. 이는 롤링 윈도우를 사용자 경험에 더 가깝게 사용하고 정수 주 단위를 권장하는 Google SRE Workbook의 지침을 따른다. [Google SRE Workbook: Choosing an Appropriate Time Window](https://sre.google/workbook/implementing-slos/#choosing-an-appropriate-time-window)

### 3. 유효 이벤트와 제외 규칙

| 분류 | SLO 분모 포함 여부 | 판정 |
| --- | --- | --- |
| 정상 형식의 조회·쓰기 요청 | 포함 | 결과와 지연시간으로 good/bad 판정 |
| 서버 `5xx`, Nginx `502`·`503`·`504`, 애플리케이션 timeout | 포함 | bad |
| 용량 부족으로 발생한 `429` | 포함 | bad |
| 좌석 마감·이미 처리됨 등 정상적인 업무 거절 | 포함 | 정확한 상태를 임계시간 안에 반환하면 good |
| 잘못된 입력, 만료된 사용자 인증, 권한 없는 접근 등 사용자 원인의 `4xx` | 제외 | 별도 제품 지표로 관찰 |
| 헬스체크, Prometheus scrape, 내부 관리 요청, 부하테스트 트래픽 | 제외 | 운영 SLO와 분리 |
| 서버에 도달하지 못한 DNS·TLS·연결 실패 | 서버 로그 분모에는 없음 | 외부 probe SLI에서 bad |

클라이언트가 연결을 끊은 `499`는 별도 계수한다. upstream 처리가 시작된 뒤 사용자가 결과를 받지 못했다면 bad로 포함하고, 명백한 클라이언트 취소로 확인된 경우만 제외한다.

## V1 SLO 결정

### 1. 초기 운영 SLO

| ID | 사용자 여정 | 좋은 이벤트 정의 | 28일 목표 | 오류 예산 |
| --- | --- | --- | --- | --- |
| SLO-API-AVAIL | 핵심 HTTP 기능 전체 | 유효 요청이 업무상 정상 결과 또는 성공 응답으로 끝나고, `5xx`·gateway 오류·timeout이 아님 | **99.5%** | 유효 요청의 0.5% |
| SLO-READ-LAT | 팟·커뮤니티 목록/상세, 상태 재조회 | 유효 요청이 성공하고 Nginx 수신부터 마지막 응답 바이트까지 **500 ms 이하** | **99.0%** | 유효 조회의 1.0% |
| SLO-WRITE-LAT | 팟 생성, 참여·승인·취소, 상태 변경, 정산 | 유효 요청이 성공하거나 정확한 업무 거절을 반환하고 **2초 이하** | **99.0%** | 유효 쓰기의 1.0% |
| SLO-WS-CONNECT | 매칭 후 채팅방 진입·재접속 | WSS 연결 시도가 **2초 이내** handshake에 성공 | **99.0%** | 유효 연결 시도의 1.0% |
| SLO-CHAT-DURABLE | 채팅 메시지 전송 | 서버가 메시지를 영속 저장하고 ACK를 **1초 이내** 반환 | **99.0%** | 유효 메시지의 1.0% |

`SLO-API-AVAIL`은 로그인, 팟 탐색, 참여·승인, 상태 변경, 정산과 채팅 이력 조회 등 핵심 API에 적용한다. 이미지 AI, 혼잡도 추론 등 V2 신규 기능은 실측 데이터가 없으므로 이 목표에 섞지 않고 별도 SLO를 추가한다.

### 2. 정합성 보호 지표

아래 항목은 실패 건수끼리 교환할 수 있는 오류 예산형 SLO가 아니라 즉시 대응하는 불변식이다.

| 보호 지표 | 목표 | 위반 시 조치 |
| --- | --- | --- |
| 잔여 좌석 음수 또는 정원 초과 승인 | **0건** | 신규 배포 중단, 해당 팟 격리, 원인 조사 |
| 동일 사용자·요청의 중복 참여 또는 중복 정산 | **0건** | 멱등키와 트랜잭션 로그 조사 |
| 성공 ACK 후 채팅 메시지 유실 | **0건** | P0 데이터 무결성 사고로 처리 |
| 팟 참여자와 정산 대상 불일치 | **0건** | 정산 변경 중단, 영향 데이터 복구 |

100% 가용성을 일반 SLO로 요구하는 것은 현실적이지 않지만, 잘못된 좌석·금액처럼 사용자의 실제 이동과 비용에 영향을 주는 오류는 느린 요청과 같은 방식으로 예산화할 수 없다. 따라서 요청 신뢰성과 데이터 정합성을 분리한다.

### 3. 목표값 산정 근거

#### 가용성 99.5%

V1은 t3.medium EC2 한 대에 Nginx, Next.js, Spring Boot, MySQL을 배치하고 Multi-AZ, 로드밸런서, 자동 확장과 외부 DB를 사용하지 않는다. EC2·호스트·MySQL 장애가 곧 전체 장애로 이어지는 단일 장애점이며 운영 담당자도 1명이다. 따라서 V1은 **99.5%**로 시작한다. 28일은 40,320분이므로 시간 기반으로 환산한 참고 허용 장애시간은 다음과 같다.

```text
28일 오류 예산 = 40,320분 × (1 - 0.995)
                 = 201.6분
                 = 3시간 21분 36초
```

실제 판정은 장애시간이 아니라 요청 기반으로 한다. 예를 들어 28일간 유효 요청이 1,000,000건이면 bad 요청 예산은 5,000건이다. 요청 기반 방식은 트래픽이 많은 출퇴근·행사 시간의 실패를 더 크게 반영한다.

#### 탐색 500 ms, 거래성 쓰기 2초

- 팟 탐색은 여러 목록과 상세를 연속으로 비교하므로 빠른 피드백이 중요하다. 정상 DB 조회는 실측 p99 44.1 ms였지만, 부하테스트 시간이 75초이고 실제 데이터·프론트 렌더링·인터넷 구간을 완전히 대표하지 않는다. 운영 목표는 실측치보다 여유를 둔 500 ms로 정한다.
- 참여와 승인은 행 잠금과 트랜잭션이 필요하다. 동시 5건에서 p95 542 ms, 동시 20건에서 p95 1,961 ms였으므로 사용자에게 결과가 돌아오는 상한을 2초로 정한다. 다만 20건에서 실패율이 4.76%였으므로 현재 구조가 목표를 충족한다는 뜻은 아니다.
- 임계시간만 느슨하게 늘려 실패를 숨기지 않도록 각각 99%의 요청이 성공과 시간 조건을 동시에 만족해야 한다.

#### WebSocket 연결 2초, 채팅 저장 ACK 1초

- 예상 신규 연결률은 6 conn/s이고, 20 conn/s 실측 handshake p95는 33.5 ms였다. 그러나 200 conn/s에서는 p95가 3,568.8 ms로 증가했고 동시 연결 약 1,700개에서 timeout이 발생했다. 정상 진입은 2초 안에 끝나야 하며, 연결 상한은 별도 용량 보호선으로 관리한다.
- 채팅은 만남 장소와 시간을 조율하는 핵심 기능이며 재접속 후에도 이력이 남아야 한다. 전달만 성공하고 저장이 실패한 경우를 good으로 세지 않는다. 현재 저장 커밋 p95는 최대 494 ms였으므로 ACK 목표는 1초로 두되, 저장 오류 때문에 현 구조는 목표 미달이다.


### 내부 문서

- [서비스 문제와 제공 가치 가정](002-서비스-문제와-제공-가치-가정)
- [사용자 상황과 행동 기반 RPS 가정](004-사용자-상황과-행동-기반-RPS-가정)
- [V1 아키텍처 설계](103-V1-아키텍쳐-설계)
- [서비스 확장 가정과 MAU·DAU](401-서비스-확장-가정과-MAU·DAU)
- [V1 한계 지점과 Scale-out·Scale-up](403-V1-한계-지점과-scale-out,-scale-up)

### 공식 문서

- [Google SRE: Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- [Google SRE Workbook: Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [Google SRE Workbook: Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)
- [Google SRE Workbook: Example Error Budget Policy](https://sre.google/workbook/error-budget-policy/)
- [AWS CloudWatch: Service level objectives](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-ServiceLevelObjectives.html)
- [AWS Well-Architected Framework: Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- [Prometheus: Histograms and summaries](https://prometheus.io/docs/practices/histograms/)
- [UK Department for Transport: Mobility as a Service Code of Practice](https://www.gov.uk/government/publications/mobility-as-a-service-maas-code-of-practice/mobility-as-a-service-code-of-practice)
- [ISO/TR 4447:2022: MaaS and MOD ecosystems](https://www.iso.org/standard/79979.html)
- [US Federal Transit Administration: Mobility Performance Metrics, Report 0152](https://www.transit.dot.gov/research-innovation/mobility-performance-metrics-integrated-mobility-and-beyond-report-0152)
- [BlaBlaCar Terms and Conditions: Platform availability](https://legal.blablacar.com/en-gb/terms-and-conditions/)
