<!-- toc:start -->
**목차**

- [V1에서 제공한 서비스](#v1에서-제공한-서비스)
- [V2 서비스 성장 가정](#v2-서비스-성장-가정)
- [V1 인프라의 한계](#v1-인프라의-한계)
<!-- toc:end -->

# V1에서 제공한 서비스
V1 서비스는 모여타의 핵심 경험인 **“사용자가 출퇴근이나 장거리 이동에서 대중교통 이외 택시팟을 모아서 이동하고자 하는 수요를 충족하는 서비스”을 제공**하는 것에 있다.\
모여타 서비스를 사용하는 사용자의 유즈 케이스는 다음과 같다. 
```plain text
출퇴근·심야 이동 문제 발생
→ 주변 택시팟·커뮤니티 게시글 조회
→ 위치·목적지·시간이 맞는 팟 선택
→ 참여 요청 및 승인
→ 팟별 WebSocket 채팅으로 약속 조율
→ 탑승·이동 상태 변경
→ 기본 정산
→ 평가·신고
```
V1에서 제공하는 다음 기능을 통해 직접 팟을 모으기 위해 겪어야 했던 불편함과 문제를 해결해준다. 
| 영역 | V1 제공 기능 |
| --- | --- |
| 사용자 | 회원가입, 로그인 |
| 탐색 | 홈, 지도, 위치 기반 주변 팟 조회 |
| 팟 | 택시팟 생성, 상세 조회, 상태 관리 |
| 매칭 | 참여 요청·승인·거절·취소, 좌석 수 관리 |
| 채팅 | 팟별 WebSocket 채팅, 메시지 이력 저장 |
| 정산 | 참여자별 기본 정산 정보 제공 |
| 커뮤니티 | 게시글 조회 및 게시글 데이터 보존 |
| 인프라 | Nginx, Next.js, Spring Boot, MySQL, Docker Compose |

# V2 서비스 성장 가정
## 1. DAU 1500명에서 3만6천명으로 증가
V2에서는 서비스 지역을 판교에서 수도권 주요 업무지구 6곳의 출퇴근 직장인을 대상으로 서비스 사용자가 확대된다. 주요 업무지구의 출퇴근 직장인구수는 약 115만명으로 산정해 전체 시장이 V1의 판교 직장인 시장에서 확대한다. 
- 판교
- 강남
- 여의도
- 광화문·종로
- 구로·가산
- 마곡

### BlaBlaCar 서비스의 벤치마킹을 기반으로 V2 MAU·DAU 산정 
BlaBlaCar는 **본래 자신의 여정에서 발생하는 비용을 절감해주는 장거리 카풀 매칭 플랫폼으로** 다음과 같은 이유로 모여타 서비스의 DAU/MAU 활동률과 세션 빈도를 정하는 벤치마킹 자료로 선정했다. 
- 출퇴근을 위해서 또는 이벤트·행사 장소에 가기 위한 이동 수단을 제안하는 서비스의 핵심 가치가 유사하다. 
- 카풀 매칭이라는 제공하는 서비스 기능이 유사하다. 

&nbsp;

BlaBlaCar의 스페인 2025 공식 자료에 의하면 월평균 고유 활성 사용자가 30\~40만 정도 되며,연간 카풀 승객은 400만명이다. 이러한 연간 승객수를 일간 활동 프록시로 산출하자면 다음과 같은 활동률을 도출할 수 있다.\
출처 : [BlaBlaCar Spain 2025 activity report](https://newsroom.blablacar.es/noticias/blablacar-ha-registrado-una-actividad-record-en-2025-con-un-aumento-del-7-con-respecto-a-2024)
```plain text
일 평균 승객 활동 = 4,000,000 ÷ 365 = 10,959명/day

DAU/MAU = 10,959 ÷ 350,000 = 3.131%
```

&nbsp;

서비스의 사용자 집단과 시장 규모가 다르기 때무에 사용자 수가 아닌 활동률을 도입하여 V2 기준의 115만명의 MAU에서 DAU를 3만 6천명으로 선정한다. 

&nbsp;

## 2. V2에서 성장하는 수치
V2 서비스로 성장에 따라 활성 사용자 수와 사용자의 행동의 변화가 발생한다.
- 일일 DAU 사용자 수: 1500명 → 36000명 으로 24배 증가
- 세션 체류 시간 증가
	실시간 교통 상황에 대한 제보와 커뮤니티 글, 팟 모집글, 팟 채팅처럼 콘텐츠는 사용자 수와 비례적으로 증가한다. 따라서 사용자들이 체류하는 세션 시간이 증가하게 된다. 
	사용자 수와 더불어 세션 시간이 길어지면서 한 세션당 발생하는 RPS와 TPS의 증가 또한 함께 성장한다. 
	따라서 V1에서 지정한 세션 하나 당의 RPS가 3건인 것을 13건으로 증가를 가정한다. 
	```plain text

목록·검색 4건 + 상세 4건 + 혼잡도 3건 + 쓰기 1건 + 인증·기타 1건
= 세션당 HTTP 13건
	```

&nbsp;


&nbsp;

### 행사 burst RPS
행사 종료 상황에서는 DAU의 10%가 10분 내에 유입된다고 가정한다.
- 이벤트 사용자: DAU의 10%
- 사용자당 HTTP 요청: 15건
- WebSocket 접속률: 50%
- WebSocket 유지 시간: 10분
- 접속자당 메시지: 6건
- HTTP와 메시지는 5분 동안 peak까지 상승한다고 가정
```plain text
HTTP peak RPS
= 2 × 이벤트 사용자 × 15 ÷ 600초

WebSocket 연결률
= 최종 연결 수 ÷ 300초

메시지 peak rate
= 2 × 최종 연결 수 × 6 ÷ 600초
```
| 이벤트 사용자 | HTTP peak | 최종 WS 연결 | 연결률 | 메시지 peak |
| --- | --- | --- | --- | --- |
| 3,600명 | 180.0 RPS | 1,800 | 6.00/s | 36.0/s |


&nbsp;

# **V1 인프라의 한계**
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/227fcb5d-94d8-43c7-9837-a6e78a0a4b17/6582dcc4-ad32-4762-9027-a6b2f2d58c44/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SATDHIGU%2F20260920%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20260920T144734Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEK3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCw5bv1WFGl%2Bqvygj0G9xzp3b5gp50kVekQxNrWe5eyzQIgBcxVkUPdPkLAsglIrl6NmQnnY6a%2BkZqLVY%2FBX%2BLHYCoq%2FwMIdhAAGgw2Mzc0MjMxODM4MDUiDJ9db0GEHZh01evrtyrcA9Y4P%2F%2F4b9ulU9jMXfmZCL%2BI5B74IKSnc58DwKIDNF25VNVpa4JPIsdStkosxfLdC%2BbAx%2BHU4Uz%2BMNpwTRDs0jQ2vRRywa0qDsWTwfE3ER5DUskG43Ic6ROCm9mqG4wbYn24JbBquRonw29coREjrIF7DP4EuYZcF3e8OA0QKL0VET00SDqdaVzPX9w47a1JyutqEeTy1GQguL0cqpri9U7mSZOdbtrNlEa7HOeASU1PNh3Zi1Mrfaqy%2BgRNhaf97vqHIgFVn0kM%2BffS7J8W7azjKb0PFo6ZrolaGw5ItPjx5GDnqwL3kwT1rvum0PvqvHGYrctxx0yI%2B0D37HJrqmAFBmV7cm7q6cL%2FYAw8ztew5dz49dfYbLZti7E%2FNdhHGdDgJT6Zm61dQ4g5vLtQnpysC3K9x5yEI5mc%2Bsa3k2R0MnNvIbOYgVuih%2BvyKwMUhXm4mFc3qwGWB9RcXuOwiihLZutPARvBWVblxs5T%2FAHbhb%2Ft6HVoFz7Yfmsw3gOeJ26SUSnGvciNwXygGAxadSqA4JJciTZxBsj%2FX3%2FdsEGBJv5840sDGakA%2BzXTcC92DwQ%2Bxbfo4rxuVs%2Bw0xhcoO%2Bkg%2BVFw9e3PV3RIezRkCHAuyQJtJ4Br%2BsP045LMNmyv9UGOqUBJeixUKLQ%2BH4UCVrlBV5oYI1edGpMvqe89%2BLDBOPNjtZduXCq3OKSLK5eHZWKxHUU%2F7n7e6FUjVDYa7b1K9rk3A0uvDsKqElhW1pNXTIgUYcCAC4e0JuHUG7Mdp524Ps9Y4dnbUl9QY38K95qEXmjg0d7qkLD8T%2FZ7DFrosNcotcC0hptBF7byYoBuxc5sjqShwPMLxTZTMSzk9dKlCzCL0PQY8n7&X-Amz-Signature=44170f754fb642f5c098972659a6d9af860b58a651c5f3b7c2679c6b05ae8e18&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

&nbsp;

기존 인프라 구성요소는 다음과 같다. 
- t3.medium 1대
	- Frontend·backend·MySQL·Nginx 4개 컨테이너
- Docker Compose 기반 컨테이너 운영
- S3
- ECR
- VPC public subnet

&nbsp;

애플리케이션 서버가 동작하는 인스턴스는 t3.medium로 2 vCPU · 4 GiB 자원을 가진다. 하나의 EC2 인스턴스 안에 컨테이너 예산의 합계가 호스트 CPU를 100% 소진하도록 배분되어 있다.
| 컨테이너 | CPU | 메모리 | 기본 설정값 |
| --- | --- | --- | --- |
| nginx | 0.25 | 128 MB | `worker_processes 1`, `worker_connections 16384`, nofile 32768 |
| frontend(placeholder) | 0.50 | 512 MB | 상시 384 MB 점유 |
| backend(Spring) | 0.75 | 768 MB | `-Xmx512m`, nofile 16384, Tomcat threads 200 / max-connections 8192 |
| mysql | 0.50 | 768 MB | buffer pool 384 MB, max_connections 151 |
| 합계 | **2.00** | 2,176 MB |  |

이런 단일 인스턴스 구조에서는 V2 트래픽을 감당하면서 특정 컴포넌트 부하가 증가해도 해당 컴포넌트만 독립적으로 확장할 수 없다. 
- Spring CPU가 부족해도 Next.js와 MySQL이 함께 있는 EC2를 증설해야 한다.
- MySQL Buffer Pool이 증가하면 Spring과 Next.js가 사용할 수 있는 메모리가 감소한다.
- MySQL 디스크 I/O가 증가하면 애플리케이션 로그와 Nginx 처리에도 영향을 줄 수 있다.
- WebSocket 연결이 증가하면 Spring의 소켓과 세션 메모리가 늘어나지만 REST API와 같은 컨테이너 자원을 사용한다.
반대로 특정 컴포넌트에 장애가 발생하면 단일 장애점이 된다.

&nbsp;

## 조회 지표 증가로 컨테이너 자원 점유
### 예상 트래픽 증가 폭 
출퇴근 시간(피크 시간대 4시간)에 일간 세션의 70%가 집중될 때, 예상 사용자 수가 2만 5천명으로 V1에 비해 피크 시간대 **동시 접속자 24배 성장**한다. 채팅까지 도달하는 사용자 수도 증가하기 때문에 신규 소켓 연결 수도 동일하게 증가한다. 

&nbsp;

현재 시퀀스의 한 세션을 HTTP 13건으로 정의하고, 피크 4시간에 일간 세션의 70%가 집중되었을 떄, 순간 피크 계수 2.0이 적용한 RPS는 **45.5 RPS**가 나온다. 
```plain text
피크 세션 시작률
= DAU × (일 세션/DAU) × 70% ÷ (4 × 3,600초) × 2.0

피크 HTTP RPS
= 피크 세션 시작률 × 13건
```
| DAU | 피크 세션 시작률 | 계산 HTTP RPS |
| --- | --- | --- |
| 36,000 | 3.501/s | **45.51** |

세션이 하루 2회·3회라면 RPS는 선형으로 약 91·137 RPS가 된다. 출퇴근 왕복 사용을 반영한 **2회 세션, 약 91 RPS**을 기준으로 둔다. 단순 조회 지표는 V1의 1.25 RPS에 비해 **73배 증가**한다. 

&nbsp;

### **Spring Boot, MySQL 컨테이너 성능 측정**
게시글이나 팟 모집글 조회 요청은 시스템 내부적으로 CPU, RAM, Disk I/O, 네트워크 대역폭 등 t3.medium의 하드웨어 자원과 데이터베이스의 커넥션을 일시적으로 점유한다.\
예상 Peak RPS 부하 테스트를 통해 자원 점유의 비율을 측정한다. 캐시된 값과 DB에 값을 읽어오는 것과 같이 캐시 상황을 고려하기 위해서 두 계열을 같은 단계로 올려 Spring 자체 비용과 DB 경로 비용을 분리하여 측정한다.

&nbsp;

조회 RPS를 25 → 40 → 46 → 53 → 75 → 100 → 150 → 200 → 300 → 400 → 512로 ramp up 하며 어떤 자원에 한계가 도달하는지 측정한다. 또한 WS 연결 0으로 고정해 이후 소캣 연결 유무에 따라 성능 차이가 존재한지 비교의 기준점이 되는 값을 측정한다. 

&nbsp;

(결과값)\
###
### 단일 장애점(SPOF)
V2 트래픽의 성장을 t3.medium 1대에 4개의 컨테이너가 감당한다. 만일 Spring Boot 컨테이너가 오류나 OOM Kill 등 다양한 원인으로 중단이 된다면 곧 단일 장애점으로 이어져 서버 장애가 나타난다.

&nbsp;


&nbsp;

## **WebSocket 연결 증가가 Spring 자원 점유 **
### 예상 트래픽 증가 폭 
택시 팟 모집은 이전 글을 재활용하는 것이 아닌 매일 새롭게 모집하고 새로운 채팅이 발생한다. 따라서 기존의 유휴 연결이 아닌 신규 연결이 증가한다.\
피크 시간대

&nbsp;


&nbsp;

## 인기 팟 좌석 경쟁
V2에서는 노선과 거점이 늘어나면서 사용자가 여러 팟을 비교한다.
```plain text
팟 목록 조회
→ 출발 시간 비교
→ 목적지와 경로 비교
→ 남은 좌석 확인
→ 예상 비용 비교
→ 팟 상세 조회
→ 참여 요청
```
원하는 팟이 마감되거나 참여 요청이 거절되면 다음 행동이 이어진다.
```plain text
좌석 마감
→ 목록 새로고침
→ 다른 출발 시간 검색
→ 검색 반경 확대
→ 다른 거점 탐색
→ 대체 팟 참여
→ 직접 팟 생성
```

&nbsp;

### (3) 행사 종료 후 일회성 사용자가 몰리는 상황: 신규 Websocket 연결과 공유 자원 고갈
야구장이나 행사 종료 후에는 평소 서비스를 이용하지 않던 사용자 수천 명이 짧은 시간에 유입된다. 서비스에 익숙하지 않은 사용자들이 특정 장소와 시간에 대규모로 있다가 이동을 위해 서비스에 접속한다.\
트래픽의 형태는 일반 사용자보다 로그인·위치 조회·검색·재검색·채팅방 입장이 짧은 시간에 집중된다.
