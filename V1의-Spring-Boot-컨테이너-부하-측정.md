# V1의 Spring Boot 컨테이너의 부하 측정

> V1에서는 REST API와 WebSocket이 하나의 Spring Boot JVM에서 동작한다. WebSocket 연결이 증가하면 세션 객체와 버퍼가 heap을 점유하고, REST 요청의 직렬화와 같은 GC를 사용한다. 따라서 조회량 자체는 처리할 수 있어도 WebSocket과 REST가 동시에 발생할 때 응답 지연과 오류가 증가할 수 있다.



## 측정 환경

- Spring Boot 컨테이너: 0.75 vCPU, 768 MB
- JVM: `-Xmx512m`
- Tomcat 스레드: 200
- REST 조회: 50 RPS
- 비교 조건: WebSocket 0개와 1,642개 유지
- 관측 지표: p95·p99, 오류율, CPU, heap, GC pause, HikariCP, MySQL CPU

## 단순 조회 RPS 증가 

| 단계 | 목표 RPS | 실제 RPS | 조회 p95 | 조회 p99 | HTTP 오류율 | SLI 성공률 | Nginx rate limit |
|---|---:|---:|---:|---:|---:|---:|---:|
| 45.5 RPS | 45.5 | 45.5 | 113.84 ms | 185.92 ms | 0% | **43.95%** | 발생 |
| 91 RPS | 91 | 91 | 159.94 ms | 267.59 ms | 0% | **22.09%** | 발생 |
| 180 RPS | 180 | 180 | 209.28 ms | 337.08 ms | 0% | **11.18%** | 발생 |
| 226 RPS | 226 | 226 | 167.83 ms | 271.10 ms | 0% | **8.90%** | 발생 |


단순 조회만 처리하는 부하 측정 지표는 V2 성장 가정에 대해 최악의 RPS인 226에서 CPU throttling 0, backend CPU 0.148 cores, p95 167.83ms 로 측정된다. 따라서 조회 RPS 만으로 Spring CPU scale-up이나 scale-out을 결정하지 않는다. 
| 항목 | 결과 |
|---|---:|
| 총 HTTP 요청 | 165,576건 |
| 전체 HTTP 오류율 | 0% |
| 전체 p95 | 177.34 ms |
| 전체 p99 | 289.31 ms |
| dropped iteration | 0건 |
| Nginx rate limit | 139,505건 |
| 측정 구간 SLI 성공률 | 14.81% |

위에서 SLI 성공은 Nginx rate limit 로 인해 SLI 기준을 만족하지 못하였지만 모든 HTTP 요청 자체에 응답에 성공했다. 이 부분은 설계 부하 지점이 아닌 Nginx rate limiting이 먼저 사용자 요청을 제한한 것이 가장 크기 때문에 이후 수정하면 되는 지점이다. 


<br>


## GC pause p95 82배 증가와 heap 메모리 증가


| 항목 | REST 단독 | WebSocket 1,642개 + REST | 변화 |
| --- | ---: | ---: | ---: |
| 조회 p95 | 11.0 ms | **167.2 ms** | **15배** |
| 조회 p99 | 33.4 ms | **914.8 ms** | **27배** |
| 조회 실패율 | 0% | **4.54%** | 증가 |
| backend CPU | 0.032 cores | 0.061 cores | 1.9배 |
| heap 최대 | 123 MB | 277 MB | 2.3배 |
| GC pause p95 | 3.1 ms | **257 ms** | **82배** |
| HikariCP 대기 | 0 | 0 | 변화 없음 |
| MySQL CPU | 0.017 cores | 0.018 cores | 변화 없음 |

WebSocket 연결당 heap은 28.2 KB, 1,000개당 CPU는 0.0092 cores로 측정됐다. 연결 단가 자체는 작지만, 연결이 누적된 상태에서 heap과 GC pause가 증가하면서 REST 응답의 꼬리 지연으로 전파됐다. 

HikariCP와 MySQL 지표는 변하지 않고, Spring heap과 GC pause가 함께 증가했다.이 동작에서 부하 지점은 DB CPU가 아닌 REST와 WebSocket이 같은 JVM 자원을 공유하는 구조이다. 



## Spring Boot·WebSocket 서버 분리 및 scale-out 설계
REST API와 WebSocket을 같은 Spring Boot 프로세스에 두지 않고 별도 프로세스 또는 컨테이너로 분리한다. 단순히 Spring CPU scale-up 방법은 JVM과 GC를 공유하는 구조를 유지하므로, 1차적으로 서버 분리와 이후 각자 처리량을 고려해 스펙을 고려한다.


### 1. 서비스 SLI/SLO 목표 달성을 위한 고가용성 구조

V1에서는 MVP 기능을 빠르게 서빙하는 것에 우선순위 목표를 두었지만, V2에서는 DAU가 V1 대비 24배 증가하고 서비스 지역도 6개 업무지구로 확대된다. 출퇴근 피크에는 최대 91 RPS, 비정기 행사 트래픽이 겹치면 최대 225.5 RPS와 WebSocket 1,800개를 동시에 처리해야 한다. 같은 비율의 장애라도 영향을 받는 사용자와 실패한 매칭·채팅 건수가 크게 증가하므로, V1의 초기 목표보다 가용성과 사용자 체감 품질을 상향하는 것을 고려 해야 한다. 

V2 운영 목표는 API 명세에 따른 세 CUJ를 기준으로 하며, 측정 기간은 rolling 28일에 가용성 99.9%로 다운타임을 약 43분을 허용하는 수준이 보장되어야 한다. 


### 1-1. Backend 고가용성 구조별 트레이드 오프

V2에서는 REST API와 WebSocket의 부하 특성이 다르기 때문에 단순히 Spring Boot 컨테이너의 개수만 늘리는 구조와 REST·WebSocket을 분리하는 구조를 구분해서 고려 한다. WebSocket은 연결 상태를 오래 유지하고, REST는 요청 처리량과 응답시간을 기준으로 확장해야 한다. 또한 WebSocket을 여러 인스턴스에서 처리하면 연결된 사용자와 메시지를 인스턴스 간에 전달하기 위한 별도 메시지 브로커가 필요하다.

| 구조 | 구성 | 장점 | 단점 | V2 적합성 |
| --- | --- | --- | --- | --- |
| 단일 Spring Boot | 하나의 컨테이너에서 REST·WebSocket 처리 | 구성과 배포가 단순하고 운영 비용이 낮음 | heap·GC·Tomcat 스레드를 공유하며 한 기능의 부하가 다른 기능으로 전파됨 | V1 유지용. V2 목표에는 부족 |
| Spring Boot 다중화 | 동일한 REST·WebSocket 컨테이너를 여러 개 실행하고 Load Balancer로 분산 | 장애 시 다른 인스턴스로 요청을 보낼 수 있고 처리량을 늘릴 수 있음 | REST와 WebSocket의 자원 경합은 각 인스턴스에서 계속 발생하며 WebSocket 세션 분산과 재연결 처리가 필요함 | 단기 확장 가능. 근본적인 경합은 남음 |
| REST·WebSocket 컨테이너 분리 | REST 서버와 WebSocket 서버를 별도 컨테이너로 실행 | WebSocket heap·GC 증가가 REST API로 전파되지 않고 각 부하에 맞게 스펙을 조정할 수 있음 | 서비스와 배포 단위가 늘어나고 WebSocket 메시지 전달 경로를 별도로 설계해야 함 | JVM 자원 공유 문제 해결 방법이지만 고가용성 목표에는 부족 |
| REST·WebSocket 분리 + 다중 EC2 | REST와 WebSocket을 각각 별도 EC2 또는 Auto Scaling Group으로 운영 | 컴포넌트별 scale-out과 장애 격리가 가능하고 단일 EC2 장애의 영향 범위를 줄일 수 있음 | Load Balancer, 배포 자동화, 모니터링, 네트워크 비용이 증가함 | **1차 적용 구조** |
| WebSocket 전용 서버 + 외부 브로커 | WebSocket 서버를 분리하고 Redis Pub/Sub 또는 메시지 브로커로 인스턴스 간 메시지를 전달 | 연결 분산과 인스턴스 증설이 가능하고 특정 WebSocket 서버 장애 시 재접속 경로를 구성할 수 있음 | 브로커 운영 비용과 메시지 유실·순서·재전달 정책을 추가로 설계해야 함 | 1,800개 이상 연결과 다중화 단계에서 검토 |




<br>


### 1-2. REST·WebSocket 분리 방식별 비교

REST와 WebSocket을 분리하면 WebSocket 연결 증가에 따른 heap·GC 부하가 REST 서버로 전파되는 경로를 끊을 수 있고, REST 서버는 HTTP RPS와 p95·p99를 기준으로 확장하고, WebSocket 서버는 동시 연결 수·신규 연결률·메시지 전달 지연을 기준으로 확장할 수 있기 때문에 REST 서버와 WebSocket 서버의 분리는 확정적이다.  

다음으로 REST 서버와 WebSocket 서버의 분리 방식과 어떤 실행 환경에 배치할지에 따라 확장 단위, 비용, 운영 책임이 달라진다.

| 비교 항목 | EC2 ASG + Docker Compose | ECS on EC2 | ECS Fargate | Spot 혼합 |
| --- | --- | --- | --- | --- |
| 구성 과정 | Launch Template → ASG → EC2 부팅 시 Compose 실행 → ALB 등록 | EC2 클러스터 → Task Definition → ECS Service → ALB 연결 | Task Definition → Fargate Service → Subnet·Security Group → ALB 연결 | 기본 구성 후 REST 예비 task 또는 인스턴스에 Spot 추가 |
| 확장 단위 | EC2 인스턴스 전체 | ECS task와 EC2 인스턴스 | ECS task | Spot task 또는 Spot EC2 용량 |
| REST·WebSocket 분리 | Compose 파일과 EC2 내부에서 직접 분리 | Service·task 단위로 분리 | Service·task 단위로 분리 | 기존 Service에 중단 가능한 용량 추가 |
| 고가용성 | 여러 AZ의 EC2와 ALB를 직접 구성 | ECS Service가 task를 유지하고 ASG가 인스턴스를 보충 | Service가 desired count를 유지하고 task를 재생성 | 중단·재배치와 연결 복구가 전제 |
| 과금 기준 | EC2·EBS·ALB·CloudWatch·NAT | EC2·EBS·ALB·CloudWatch·NAT | task의 vCPU·메모리·스토리지·실행 시간 | On-Demand와 Spot 사용량 |
| 비용 경향 | 상시 실행량이 많으면 유리 | 상시 task가 많고 EC2가 충분히 찰 때 유리 | 소규모·간헐 부하에 유리, 상시 대규모 task는 높아질 수 있음 | 중단 가능한 REST 예비 용량에서 절감 가능 |
| 운영 부담 | 가장 큼. OS·Docker·배포·장애 복구 직접 관리 | 중간. EC2는 관리하지만 task 배치·재시작은 ECS가 담당 | 가장 낮음. 서버 패치와 task 배치 불필요 | 높음. 중단 알림·재배치·재접속 정책 필요 |
| WebSocket 제약 | EC2 교체 시 연결 전체 재접속 | task 교체 시 재접속. 다중 task면 브로커 필요 | task 교체 시 재접속. 다중 task면 브로커 필요 | Spot 중단 시 연결이 끊기므로 최소 용량에는 부적합 |
| 적합한 단계 | 현재 구조의 단계적 확장 | 상시 부하와 비용 최적화 | 분리 구조 검증과 운영 단순화 | REST의 일시적·예비 용량 |

#### EC2 ASG + Docker Compose

현재 운영 방식의 변경이 가장 작다. Launch Template으로 동일한 EC2를 만들고, 부팅 시 Docker Compose와 이미지를 실행한 뒤 ALB에 등록한다. REST만 증가해도 EC2 전체가 복제되므로 WebSocket과 Nginx 용량도 함께 늘어난다. EC2, EBS, ALB, CloudWatch, NAT 비용이 발생하며 Auto Scaling Group 자체에는 별도 요금이 없다.

#### ECS on EC2

Docker 이미지를 ECS Task Definition으로 등록하고 REST와 WebSocket을 각각 ECS Service로 실행한다. task 수는 서비스별로 조절할 수 있고, EC2 Auto Scaling Group은 task를 배치할 인스턴스를 늘린다. 상시 실행 task가 많으면 Fargate보다 비용을 낮출 여지가 있지만 EC2 패치, 용량 예약, 클러스터 여유 자원 관리는 직접 해야 한다. ECS 오케스트레이션 자체의 추가 요금 없이 EC2와 주변 AWS 자원에 과금된다.

#### ECS Fargate

EC2 인스턴스 없이 Task Definition과 Service만 운영한다. REST와 WebSocket을 독립적인 task 수로 확장할 수 있고 서버 패치와 task 배치를 관리하지 않아도 된다. 대신 task가 요청한 vCPU·메모리·스토리지와 실행 시간 기준으로 과금되므로, REST와 WebSocket을 상시 여러 개 실행하는 규모에서는 ECS on EC2보다 비용이 커질 수 있다.

#### Spot 혼합

REST의 예비 용량이나 중단되어도 재시작할 수 있는 무상태 task에는 Spot을 적용할 수 있다. WebSocket은 Spot 중단 시 연결이 끊기므로 최소 연결 처리 용량은 On-Demand로 유지해야 한다. Spot을 사용하려면 task 종료 알림, 재배치, WebSocket 재접속과 메시지 재전달 정책을 함께 구성해야 한다.



<br>


### 2. WebSocket 서버 분리로 메시지 브로커 도입

WebSocket 서버가 여러 개가 되면 발신자와 수신자가 서로 다른 인스턴스에 연결될 수 있다. 브로커를 사용하면 인스턴스 간 메시지 전달을 일원화할 수 있지만, 브로커는 메시지 보관과 전달을 보장하는 저장소가 아니기 때문에 채팅 이력을 저장하는 과정은 기존과 같이 MySQL 또는 별도 영속 저장 경로에 저장하고, 브로커에는 실시간 전달에 필요한 메시지만 전달하는 구조를 고려한다.





<br>


## 3. Spring Boot·HikariCP 공용 풀의 채팅 저장 부하

> 채팅 메시지는 Spring Boot에서 수신한 뒤 MySQL에 저장하고 ACK를 반환한다. V1에서는 채팅 저장, 목록·상세 조회, 좌석 승인 요청이 HikariCP 최대 10개를 공유한다. 저장 트랜잭션이 커넥션을 점유하는 동안 다른 요청이 커넥션을 얻지 못하면 조회와 쓰기가 함께 지연된다.


연결 1,708개 상태에서 메시지를 저장하지 않는 경로와 저장 경로를 비교하는 경우 HikariCP 10개가 전채 점유하면서 대기가 53까지 증가한것을 확인할 수 있다. 

| 항목 | 저장 없음 | 저장만 | 저장 + 조회 |
| --- | ---: | ---: | ---: |
| 실제 메시지율 | 44.9 msg/s | 47.4 msg/s | 37.6 msg/s |
| HikariCP active | 0 | **10/10** | 7 |
| HikariCP 대기 | 0 | **53** | 0 |
| 커넥션 획득 p95 | 0.97 ms | **445 ms** | 47~214 ms |
| 커밋 p95 | - | **494 ms** | 109~466 ms |
| 채팅 저장 오류/s | 0 | 1.02 | **3.03** |
| MySQL CPU | 0.018 cores | 0.072 cores | 0.070 cores |

저장을 함께 실행한 treatment에서는 164.8 ms, p99는 663.6 ms, 실패율은 **1.53%** 가 되었다. 실제 메시지율 37.6 msg/s는 V2 행사 가정 36 msg/s와 유사하다. MySQL CPU는 배정량의 14% 수준이므로 DB CPU가 아니라 커넥션 점유시간과 공용 풀 고갈이 핵심 지점이다.


메시지 수신과 영속 저장을 분리해 ACK 경로가 DB 커밋을 동기 대기하지 않도록 한다. 큐와 배치 insert를 사용하고, 조회와 쓰기용 HikariCP를 분리해 채팅 저장이 조회 커넥션을 잠식하지 않도록 한다. 풀 크기만 늘리는 방법은 커넥션 점유시간을 줄이지 않으므로 저장 비동기화 이후에 검토한다.
