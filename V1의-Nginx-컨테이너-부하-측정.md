# Nginx 컨테이너 부하 실측

> Nginx는 외부 HTTPS·WSS 진입점으로 TLS를 종료하고 Spring Boot로 요청을 프록시한다. 조회 요청과 WebSocket 신규 연결이 짧은 시간에 집중되면 TLS handshake, client·upstream 소켓, 파일 디스크립터와 프록시 버퍼가 부하를 만든다.


## 측정 환경

실제 API 환경에서 `real/read.js`가 조회·지도·상세·댓글/모집글 쓰기·인증 요청을 섞어 45.5→91→180→226 RPS로 올렸다. 각 단계는 5분이며 단계 사이에 30초 간격을 뒀다. 배포 설정상 Spring Boot는 1 vCPU·768 MB, nginx는 0.15 vCPU·64 MB, MySQL은 0.5 vCPU·768 MB다.

서비스가 V1일 때 1.25 RPS 를 가정했는데 V2에 와서 세션 1회 실행기준으로 **약 36배 이상** 차이난다. 



## 실제 API 조회 증가 부하 측정

| 목표 부하 | 실제 요청률 | SLI 가용성 | 조회 p95 / p99 | 실행 못 한 요청 | 판정 |
|---:|---:|---:|---:|---:|---|
| 45.5 RPS | 45.5 RPS | **100%** | 301 / 1,035 ms | 0건 | 가용성 99.9%, 조회 p95 1초·p99 2.5초 기준 충족 |
| 91 RPS | 88.4 RPS | **6.93%** | 약 10.0 / 10.0초 | 794건 | 실패 |
| 180 RPS | 153.6 RPS | **0%** | 약 10.0 / 10.0초 | 7,925건 | 실패 |
| 226 RPS | 157.0 RPS | **0%** | 약 10.0 / 10.0초 | 20,695건 | 실패 |

측정 구간 전체 가용성은 **11.61%**, dropped iteration은 **29,414건**으로 91 RPS에서는 상태 0 응답 24,485건이 대부분이며 원시 기록에 `request timeout`이 있다. 180·226 RPS에서는 상태 0과 502가 대부분인데 이는 약 10초의 p95는 스크립트의 요청 타임아웃에 도달한 값이다.



| Prometheus 지표 | 45.5 RPS | 91 RPS | 180 RPS | 226 RPS |
|---|---:|---:|---:|---:|
| 호스트 CPU 평균 | 35.7% | 53.7% | 83.0% | 75.7% |
| 백엔드 CPU 평균 | 0.28 core | 0.22 core | 0.42 core | 0.48 core |
| 백엔드 working set 평균 | 407 MiB | 622 MiB | 420 MiB | 662 MiB |
| HikariCP active 평균 / 최대 풀 | 0.7 / 10 | **8.9 / 10** | **10 / 10** | **9.9 / 10** |
| HikariCP pending 평균 (최대) | 0 (0) | **162 (191)** | **184 (189)** | **157 (191)** |
| Spring exporter 정상 응답 / 15초 관측 21회 | 21/21 | 10/21 | 4/21 | 7/21 |

91 RPS에서 HikariCP 대기가 급증했고, 고부하 단계에는 Spring exporter의 수집 공백이 커졌다.

### OOM 원인 확인: nginx 컨테이너 제한과 호스트 메모리 부족

서버의 커널 로그에는 서로 다른 두 종류의 OOM kill이 명시되어 있는데 nginx가 38건, Java가 2건, nginx cgroup 내 'runc' 8건이 기록됐다. 

| 커널 로그 | 종료된 프로세스 | 해석 |
|---|---|---|
| `constraint=CONSTRAINT_MEMCG`, `oom_memcg=...docker-551101d...scope` | nginx worker 반복 종료 | nginx 컨테이너의 **64 MiB 제한**에 걸림. 첫 발생은 91 RPS 단계 |
| `constraint=CONSTRAINT_NONE`, `global_oom` | **Java PID 439770** | 호스트 전체 메모리 부족으로 백엔드 종료 |
| `constraint=CONSTRAINT_NONE`, `global_oom` | **Java PID 447350** | 호스트 전체 메모리 부족으로 백엔드 재차 종료 |



```text
Oct 02 09:28:17 kernel: Memory cgroup out of memory: Killed process 405568 (nginx)
Oct 02 09:34:12 kernel: oom-kill:constraint=CONSTRAINT_NONE,...,global_oom,...,task=java,pid=439770
Oct 02 09:34:12 kernel: Out of memory: Killed process 439770 (java)
Oct 02 09:38:30 kernel: oom-kill:constraint=CONSTRAINT_NONE,...,global_oom,...,task=java,pid=447350
Oct 02 09:38:30 kernel: Out of memory: Killed process 447350 (java)
```

`node_vmstat_oom_kill`이 46→89, nginx `container_oom_events_total`이 28→74로 증가했다. 두 번의 Java 종료는 **백엔드 컨테이너의 메모리 제한 OOM이 아닌 호스트 global OOM**이기 때문에 발생한 것이라고 정의할 수 있다.

V1 인프라 구조에서 45.5 RPS 단계까지 정상적으로 처리되었지만, 하루 세션 2회가 발생하는 가정으로 91 RPS부터 nginx 메모리 제한 OOM과 HikariCP 대기가 관측됐고, 이벤트 피크와 평시 RPS와 이벤트가 겹친 180·226 RPS 단계에는 호스트 global OOM으로 백엔드가 두 번 종료됐다.

따라서 V2 성장 가정에서 부하 지점은 **단일 진입점인 nginx 메모리 한도와 호스트 전체 메모리 한도가 발생했고, Nginx 컨테이너의 장애가 호스트 전체 장애로 전파된다는 것을 확인할 수 있다.** 


## HikariCP 대기 요청 평균 0 → 162까지 상승

> 이 문서는 HikariCP·MySQL 포화가 Nginx와 호스트 장애로 전파되는 경로까지만 다룬다. HikariCP 커넥션 점유, 풀 분리, MySQL 쿼리·lock 대기 등 원인 자체의 분석과 개선은 [[V1의 MySQL 부하 실측]] 문서에서 다룰 예정이다.

| 지표 | 45.5 RPS | 91 RPS | 180 RPS | 226 RPS |
|---|---:|---:|---:|---:|
| JVM heap 사용량 관측 최대 | 95 MiB | 310 MiB | 281 MiB | 335 MiB |
| 백엔드 컨테이너 working set 평균 | 407 MiB | 622 MiB | 420 MiB | 662 MiB |
| HikariCP 사용 중 커넥션 평균 / 최대 풀 | 0.7 / 10 | 8.9 / 10 | 10 / 10 | 9.9 / 10 |
| HikariCP 대기 요청 평균 (관측 최대) | 0 (0) | 162 (191) | 184 (189) | 157 (191) |
| Spring exporter 정상 응답 / 15초 관측 21회 | 21/21 | 10/21 | 4/21 | 7/21 |


45.5 RPS의 커넥션 풀이 0건에서 91 PRS에서 거의 최대치 191까지 치솟은 과정은 지표로 설명할 수 있다. 

요청을 처리하는 Spring과 MySQL 부하 받아서 쿼리 처리 시간이 증가하는 사이 커텍션 점유가 같이 증가한다. 이때 nginx가 들고 있어야 하는 연결이 증가하면서 메모리 한도 초과로 컨테이너 OOM이 V1 구조의 빡빡한 메모리 구성을 넘어서면서 호스트 OOM Kill까지 초래되었다. 


<details>
<summary> 부하 측정 전체 과정 </summary>
1. 91 RPS 단계에서 nearby 공간 쿼리와 LIMIT 없는 map-pins 요청이 2배로 늘면서, MySQL의 쿼리 시간이 늘어난다.
2. 커넥션 점유 시간이 15ms에서 110ms 이상으로 늘고, Hikari 커넥션 10개가 다 찬다.
3. 이 시점에서 아직까지 Nginx의 연결 수립·TLS 시간은 약 0ms로 정상이다. 
4. 응답 대기 중앙값은 1.2초에서 7초까지 증가한다.
5. 커넥션을 못 얻은 요청이 Hikari 대기열에 쌓여 최대 191개에 도달한다. (Tomcat 스레드 200개에서 사용 중 10개를 뺀 값과 동일하다.)
6. 클라이언트가 이미 떠난 요청이 스레드와 커넥션 대기열을 계속 차지하고 있어 (Spring의 Hikari 대기 제한 기본 30초) 새 요청의 대기도 늘게 된다. 
7. 응답이 오지 않으니 nginx는 연결마다 클라이언트 쪽 소켓, TLS 상태, upstream 소켓, 프록시 버퍼를 계속 들고 있게 된다.

연결 수가 1,000개를 넘으면 연결당 수십 KB만 잡아도 64MiB를 넘기 때문에 nginx 컨테이너가 메모리 한도에 걸려 worker 프로세스가 죽게 된 것이다. 컨테이너(cgroup) 단위 OOM이 발생한다. 


이후 백엔드도 기본 한도의 80% 이상으로 배치했는데, heap이 증가하고, 스레드 스택과 버퍼가 더해지면 한도 768MiB가 넘어서 백엔드가 죽고 재시작하는 사이에 502가 대량 발생한다. 

또한 컨테이너 한도 역시 V1 기준에서 여유 공간이 없기 때문에 컨테이너 한도 합이 초과하게 되면서 호스트 OOM kill이 발생하게 된다. 

</details>



## V1 구성의 한계 지점

Nginx가 단일 진입점으로 동작하는 과정은 다음과 같다.

1. 사용자의 HTTPS 요청을 443 포트에서 받아 TLS를 종료한다. (Route 53 → EC2 EIP 직결, 앞단 로드밸런서 없음)
2. `/` 경로는 Next.js 컨테이너로 전달한다. 해시가 붙은 정적 파일(`/_next/static/`)에는 장기 캐시 헤더를 붙인다.
3. `/api` 경로는 IP당 20 r/s(burst 40) 제한을 적용한 뒤 Spring Boot 컨테이너로 전달한다.
4. `/api/wss` 경로는 `Upgrade`·`Connection` 헤더를 전달해 HTTP Upgrade 후 Spring Boot 내부의 STOMP WebSocket 서버로 연결한다.

V1 단계에서 서비스의 평일 피크 RPS는 1.25로 가정하여 빠른 배포와 서비스 규모를 고려한 단일 인스턴스 내에 Nginx 컨테이너의 구성이 적합했다.

V2로 서비스가 성장하면서 부하 측정을 근거로 한계 지점은 아래와 같이 정의한다.

### 1. Nginx 단일 진입점: 모든 연결 비용이 0.15 vCPU · 64 MiB에 집중된다

모든 외부 연결의 TCP 수립, TLS 핸드셰이크, 프록시 연결 유지를 Nginx 컨테이너 하나가 처리한다.

- 연결 수립 한계: Nginx 0.25 vCPU 실험에서 200 conn/s일 때 연결 수립 p95가 3.57초였다. 현재 배정은 0.15 vCPU로 이보다 작다.
- 장애 증폭: S1 조회 부하 91 RPS에서 백엔드 응답이 지연되자, 응답을 기다리는 연결이 Nginx에 쌓였다. 연결마다 클라이언트 소켓, TLS 상태, upstream 소켓, 프록시 버퍼를 유지하므로 64 MiB 한도에 반복해서 도달했다. worker가 종료될 때마다 연결이 일괄 끊기고, 재접속 TLS 핸드셰이크가 몰려 p95가 2.4초로 늘었다. 이후 전 요청이 응답 없이 실패했다.
- 단일 장애점: Nginx가 멈추면 프론트엔드, API, WebSocket이 동시에 중단된다. 단일 인스턴스 구조라 진입점을 수평 확장할 수 없다.

즉 Nginx의 한계는 연결 수립 처리량이고, 백엔드 지연 시에는 연결이 누적되면서 지연을 전체 장애로 키우는 통로가 된다.

### 2. 장애 격리 경계가 컨테이너가 아니라 호스트다

컨테이너 메모리 한도의 합(MySQL 768 + Backend 768 + Frontend 128 + Nginx 64 = 1,728 MiB)에 OS·Docker 사용량(약 450 MiB)을 더하면 t3.small(2 GiB)을 넘는다. 평소에는 각 컨테이너가 한도보다 적게 써서 문제가 드러나지 않는다.

S1 91 RPS 구간에서 장애는 다음 순서로 전파되었다.

1. DB 조회 지연으로 HikariCP 10개 포화, 대기 요청 최대 191개
2. Tomcat 스레드 고갈로 백엔드 working set이 407 MiB에서 622~662 MiB로 증가
3. Nginx에 응답 대기 연결이 누적되어 메모리 한도에 반복 도달
4. 컨테이너들이 동시에 한도 근처까지 늘어나 호스트 메모리 고갈
5. 호스트 OOM Kill로 MySQL 또는 Backend가 종료되고, 부하와 무관한 서비스까지 중단

컨테이너별 한도는 한 컨테이너의 폭주를 막지만, 한도 합이 호스트를 넘는 상태에서는 여러 컨테이너가 동시에 커지는 상황을 막지 못한다.

### 측정된 한계 지점

| 구간 | 가용성 | 조회 p95 | 상태 |
|---|---:|---:|---|
| 45.5 RPS | 100% | 301 ms | 정상 |
| 91 RPS | 6.9% | 10초 (타임아웃) | 시작 60초 안에 붕괴 |

V1의 조회 한계는 45.5~91 RPS 사이다. 가장 먼저 포화되는 자원은 DB 조회와 HikariCP이고, 1·2번은 그 포화가 서비스 전체 장애로 번지는 경로다. DB 조회와 HikariCP 포화 자체는 [[V1의 MySQL 부하 실측]] 문서에서 다룬다.



## 한계 지점의 대안과 트레이드오프

### Nginx 단일 진입점

대안별로 V1의 두 한계 지점을 얼마나 해소하는지와 비용·운영 부담을 나눠서 비교한다. (○ 해소, △ 부분 해소, ✕ 해소 안 됨)

#### 1) 한계 지점 해소 여부

| 방법 | 구성 경로 | 1. 연결 비용 집중 | 2. 장애 격리 경계 | 단일 장애점 | WebSocket 영향 |
|---|---|---|---|---|---|
| Nginx 컨테이너 Scale-up | Route 53 → EC2(Nginx 컨테이너) | △ 배정한 vCPU·메모리만큼 늘지만 상한은 호스트 | ✕ 같은 호스트. 늘린 만큼 다른 컨테이너 한도를 줄여야 해서 오버커밋과 충돌 | 남음 | Nginx 재시작 시 전체 연결 끊김 |
| ALB (ACM 인증서) | Route 53 → ALB → EC2 | ○ TLS·연결 수립을 관리형으로 자동 확장 | △ 진입점은 분리되지만 앱 호스트 안의 컨테이너 자원 공유는 남음 | 해소 (다중 AZ·대상 다중화 시) | 유휴 타임아웃(기본 60초) 조정 필요 |
| Nginx 별도 인스턴스 분리 | Route 53 → EC2(Nginx) → EC2(앱) | △ 인스턴스 스펙만큼 증가 | ○ 앱 호스트의 메모리 고갈이 진입점으로 번지지 않음 | 남음 | Nginx 인스턴스 교체 시 전체 연결 끊김 |
| CloudFront + Nginx 별도 인스턴스 | CloudFront → EC2(Nginx) → EC2(앱) | △ 정적 자원·TLS는 엣지에서 처리, 동적 API·WebSocket은 원본으로 옴 | ○ 앱 호스트와 분리 | 남음 (원본 Nginx) | 연결마다 원본까지 유지 |
| CloudFront + ALB(ACM) → ECS 서비스 (Nginx 제거) | CloudFront → ALB → Next.js·REST·WebSocket 대상 그룹 | ○ 엣지 TLS 종료·원본 연결 재사용 + ALB 자동 확장 | ○ 서비스(대상 그룹) 단위로 장애 범위 축소 | 해소 | WebSocket 서비스 태스크 교체 시에만 재접속 |

#### 2) 비용과 운영 부담

| 방법 | 추가 비용 | 운영 부담 | 추가로 설계할 것 | V2 적합성 |
|---|---|---|---|---|
| Nginx 컨테이너 Scale-up | 없음 | 낮음 | 컨테이너 한도 재배분 | 임시 조치 |
| ALB (ACM 인증서) | 시간당 고정 요금 + LCU (서울 리전 월 약 22.42 USD) | 낮음 | WebSocket 유휴 타임아웃, 헬스체크, 요청 hop 1단계 증가 | V2 다중 인스턴스 구성의 전제 |
| Nginx 별도 인스턴스 분리 | 인스턴스 1대 | 중간 (OS·Nginx 패치 직접 관리) | 인스턴스 간 네트워크·보안 그룹 | 격리만 해결, 단일 장애점 남음 |
| CloudFront + Nginx 별도 인스턴스 | 인스턴스 1대 + CloudFront 요청·전송량 | 중간 | 캐시 무효화, 헤더 전달 정책 | 정적 부하를 줄이는 보조 수단 |
| CloudFront + ALB(ACM) → ECS 서비스 (Nginx 제거) | ALB + CloudFront (Nginx 비용 제거) | 낮음 (관리형) | IP당 초 단위 rate limit 이전 (WAF 1분 이상 집계 또는 Bucket4j + Redis), 캐시·헤더 정책, 유휴 타임아웃 | **채택** |


V2 목표에서 웹소켓 동시 연결 1,800개와 행사 혼합 부하 226 RPS의 연결 수립 처리량을 요구할 때를 ALB를 고려할 수 있다. 



<br>

---
## 최종 구성: CloudFront(정적 부하/TLS) → ALB(ACM) → ECS

[[V1의-Spring-Boot-컨테이너-부하-측정]] 문서에서 REST 서버와 WebSocket 서버의 분리는 확정되었고, 각 서버는 서로 다른 기준(REST는 RPS·p95/p99, WebSocket은 동시 연결 수·신규 연결률)으로 scale-out·scale-in해야 한다. 실행 환경이 ECS on EC2 또는 ECS Fargate의 컨테이너 기반이 되면, 진입점도 같은 운영 모델에 맞춰 선택한다.

Nginx를 ECS 태스크로 옮기는 방법도 가능하지만, 진입점을 여러 태스크로 분산하는 순간 로드밸런서가 다시 필요해진다. CloudFront의 VPC 원본은 ALB·NLB·EC2만 지정할 수 있어서 Nginx 태스크 여러 개에 직접 연결할 수 없다. 결과적으로 `CloudFront → ALB/NLB → Nginx 태스크 → REST/WebSocket 태스크` 구조가 되어, ALB 비용은 그대로 들고 Nginx가 관리 대상 hop으로 하나 더 남는다.

V1에서 Nginx가 맡던 역할은 대부분 관리형 서비스로 대체할 수 있다.

| Nginx 역할 (V1) | 대체 수단 |
|---|---|
| 443 TLS 종료 | ALB + ACM, 또는 CloudFront 엣지 종료 |
| `/`, `/api`, `/api/wss` 경로 라우팅 | ALB 리스너 규칙 → 서비스별 대상 그룹 |
| WebSocket Upgrade | ALB 기본 지원 (유휴 타임아웃 조정 필요) |
| `/_next/static/` 장기 캐시 | CloudFront 캐시 정책 |
| IP당 20 r/s(burst 40) 제한 | 정확히 대체되지 않는다. WAF rate-based 규칙(1분 이상 집계) 또는 애플리케이션 단 rate limit(Bucket4j + Redis) |


따라서 V2의 진입점은 `Route 53 → CloudFront(정적 부하/TLS) → ALB(ACM) → ECS 서비스(Next.js / REST / WebSocket 대상 그룹 분리)`로 선정하고, Nginx는 제거하는 것을 기본안으로 한다. 
