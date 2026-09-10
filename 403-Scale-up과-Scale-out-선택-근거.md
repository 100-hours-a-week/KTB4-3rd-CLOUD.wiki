# 1. WebSocket 동시 연결 증가
## 1.1 문제 상황 
V2에서는 채팅방 진입과 팟 비교가 증가하고, 행사 종료 직후에는 많은 사용자가 동시에 채팅방에 진입할 수 있다.
```plain text
사용자 증가
→ 채팅방 진입 증가
→ WebSocket 동시 연결 증가
→ 연결별 메모리·파일 디스크립터 사용량 증가
→ 연결 처리 및 메시지 처리 지연
→ 연결 실패와 재접속 증가
→ Spring Boot와 MySQL 부하 재증가
```
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/227fcb5d-94d8-43c7-9837-a6e78a0a4b17/a4a5e484-7982-4197-b781-5909ef97a51b/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664NHFJLGT%2F20260910%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20260910T072121Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCg9WxnALZfhkU66k8wAcuGs2fen8CzfEWbvDwSxvoIpwIhAKi7EBHOhIfdE%2F53icclAxcug6kyhkic%2Bnb0nOYCIyVDKogECID%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igyel6Bwe8HXNTNvtL0q3AN8KXvR9WQGcL%2F2hh7%2FROMz95hXdFKeZ137nzeYo2M6J3vJRlBzu5aWpHa3t%2FxtWr0oRN%2FOxkRNLynRGSTN9q769JhqB2sZm0FfsWxs6y8IxLOqkBkmzfReYyq9zMG%2FhvpYJQxa5UAzfU4%2FYJYQ6CF7P5Y3B1poddFPNRWrswhART3EXgJFYilQu0OyWsBvYOq41eAKB3qWVATo5Wc1ILFlVGKJezxn4Rc8lz3puv%2FEzH7cAyGCMSK8d%2FInL1mOUBEFZlQxw93CEd41Q4T6Jx8oY2KrFI9dzhisNS9mbvTLRAS7FNZZbYAtm8X6LIpYSBx73hHdW5HCQ8xjyTNSG5VqglB2cfcif3nweSHRpMsD0SubXjQPbytqY2lK3Qv7kacPhDTG20GDWLdwv%2FycuCFiE9%2BtI1B7mPj6mRXp0USCKnEZu9BmLCkRabFN0q4cpWCmD1HVo30LihY%2Bikt27vAkV5lARCsP4HF%2FESo3544iFBswIfjKRS3mypbnQhsGCq8yTnSQXIQsaq6DnsTIsby%2BsQ9arBpFrc9oIDZuXgDwjYDCm8BHU6zdmBFO6iDQDD2agUNqBhGnFb0ePbr43QgXZQwpmY6sofSd%2BrK89LI9QKzpmDkzEOf8CbykEjDRrYnVBjqkAadv3YjI%2BDVH1jFx9BvjcASw8LElLyt5GpsEASKjDejXB4D7XfD7skUqgTjNitWfiQqq%2Fo3A911Ub6419Bz6JG7%2FlUNn%2FVv8Ls2pGq8MX9IsAzYtk3FFOWmSOkVDyXTFt37y2NYIedXkTEO7%2F6j%2F31d%2BB2E%2BH9id37l1WRnPZI1tKU11pUDTmtUQ6iqAxKC%2Fcn4FIx4MtiD5scw%2Fe06CMcdHIIV2&X-Amz-Signature=2116b1ccb7a84bccdaf096ab633aa4a8435138af5a5362041e3721a126798c38&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

### 메모리
WebSocket 연결 하나는 다음 리소스를 포함해 수십 KB 수준의 메모리를 사용한다. 
- TCP 소켓 버퍼
- WebSocket 세션 객체
- 인증 및 사용자 정보
- 메시지 송수신 버퍼
- Spring WebSocket 내부 객체
- JVM Native Memory 및 Direct Buffer

Spring Boot 컨테이너의 메모리 제한이 768MB라면 WebSocket 연결 메모리 외에도 다음 영역이 같은 제한 안에 포함된다.
- JVM Heap
- Metaspace
- Thread Stack
- Direct Buffer
- Spring Bean 및 세션 객체
- HTTP 요청 처리 메모리
- JSON 직렬화 버퍼
- DB 조회 결과
- GC 여유 공간

따라서 동시 연결 2,000개에서 WebSocket이 약 200MB를 사용하면, Spring Boot에 남는 메모리는 단순 계산상 약 568MB다. 하지만 실제 애플리케이션 메모리와 JVM Native Memory까지 고려하면 메모리 여유가 빠르게 감소한다.
#### 발생 가능한 문제
```plain text
WebSocket 연결 증가
→ 연결별 메모리 증가
→ Spring Boot 컨테이너 메모리 여유 감소
→ GC 빈도 증가
→ 응답 지연
→ 컨테이너 메모리 제한 초과
→ OOM Kill 또는 JVM OutOfMemoryError
```
컨테이너 메모리 제한을 초과하면 JVM이 예외 로그를 남기기 전에 OOM Kill 이나 JVM OutOfMemoryError으로 커널이 컨테이너를 종료할 수 있다. 이런 경우에 Spring Boot 애플리케이션 로그만으로 원인을 파악하기 어렵다.

### CPU
유휴 WebSocket 연결 자체는 CPU 사용량이 낮을 수 있다. 하지만 신규 handshake, TLS, 메시지 직렬화·역직렬화, 압축, heartbeat, 대량 재접속이 발생하면 CPU 사용량이 증가한다. 따라서 CPU는 동시 연결 수보다 신규 연결률과 메시지 처리량을 기준으로 검증해야 한다.
특히 행사나 페스티벌 종료 직후에는 유휴 연결 수보다 **초당 신규 연결 수**가 문제가 된다.
```plain text
행사 종료
→ 신규 앱 실행 증가
→ WebSocket handshake 집중
→ TLS·인증·세션 생성 CPU 증가
→ 연결 처리 지연
→ heartbeat 지연
→ 연결 timeout
→ 클라이언트 재접속 증가
```

#### 파일 디스크립터 (FD)
```plain text
클라이언트 ── WebSocket ──> Nginx ── WebSocket ──> Spring Boot
             FD 1                 FD 1
```
모여타 서비스는 Nginx 프록시를 거쳐서 SpringBoot 채팅방 간 소켓 연결을 하는데 웹 소켓 연결 1개에 2개의 FD가 필요하다. Spring 은 자신에게 수락된 upstream 연결의 FD를 별도로 보유한다. 
즉 동시 연결이 2000개라면 Nginx 기준으로 4000개 이상의 연결 슬롯과 충분한 메모리 FD 여유가 있는지 검증해야한다. Spring Boot에서도 클라이언트 연결을 위한 서버 측 소켓을 사용하기 때문에 2000개의 소켓이 필요하다. 
소켓은 CPU와 메모리 자원을 필요로 한다. 현재 V1 설계에서 Spring Boot 와 WebSocket 이 같은 컨테이너 안에 리소스를 나눠쓰고 있기 때문에,** WebSocket 연결 수가 급격히 증가했을때, 다른 API 서비스에 영향을 줄 수 있다. **
```plain text
연결 수용 증가
→ 메시지 처리량 증가
→ CPU·네트워크 사용 증가
→ heartbeat 지연
→ 연결 timeout
→ 재접속 폭주
```
#### DB Connection Pool
WebSocket 연결 자체로 DB Connection Pool을 점유하지 않는다. WebSocket 요청 안에서 동기적으로 채팅 메시지를 저장하거나 채팅방 상태를 조회하고, 참여자 상태 변경, 정산 상태 확인 등등을 수행하게 되면 DB 커넥션을 사용하게 된다. 
이런 경우 예를 들어 HikariCP의 최대 연결 수가 10개라고 가정하면 다음과 같이 동작한다. 
```plain text
요청 발생
→ DB 커넥션 1개 대여
→ SQL 실행
→ 트랜잭션 종료
→ 커넥션 반납
```
만약 10개가 모두 사용 중이라면 11번째 요청은 새로운 커넥션이 아니라 pool에서 반납되는 커넥션을 기다린다. 이때 connectionTimeout이 초과하게 되면 DB 접근에 실패하게 된다. 특히 메시지 저장이나 팟 상태 변경이 같은 row Lock을 기다리면 커넥션이 오래 점유된다. 
```plain text
WebSocket 메시지 증가
→ DB UPDATE 증가
→ 같은 팟 row에 Lock 집중
→ 커넥션이 Lock 대기
→ HikariCP Pool 고갈
```

## 결론
현재 V1 설계에서 t3.medium 인스턴스의 메모리와 CPU, FD가 부족한 문제, WebSocket의 연결 수가 증가에 따라 API를 침범하는 문제, WebSocket 연결 수 부족 문제를 해결해야 한다. 
### Scale-up과 Scale-out 간 트레이드 오프
현재 V1 설계에서 문제들은 다음과 같다. 
1. V2 트래픽 기준 WebSocket 연결 요청을 처리하기엔 컨테이너의 메모리·CPU·FD가 부족하다. 
2. 급격한 연결 요청이 발생하면 Spring Boot와 동일 프로세스에서 Heap과 Pool을 공유하고 있기 때문에 웹 소켓의 자원 점유에 의해 API 서비스에 장애가 발생한다. 
3. 요청을 처리하는 DB I/O와 Pool이 한계가 있는데, DB Connection Pool Timeout 이 발생하면 재접속, 재시도 요청으로 서버 부하가 가는 악순환이 된다. 

1번 문제는 현재 V1 인스턴스의 Scale-up과 Scale-out 을 결정을 통해 해결할 수 있다. 
2번 문제는 WebSocket과 Spring을 분리하는 것으로 해결할 수 있다. 

### 1. Scale-up이 아닌 Scale-out을 선택한 근거
리소스 부족만 보면 Scale-up이 더 인프라 비용이 저렴하고 운영 복잡도가 낮다. 하지만 **아래와 같은 문제를 Scale-up으로는 해결하지 못하기 때문에 Scale-out을 선택하였다.**
- 메모리 OOM Kill : 인스턴스 사양의 상한이 있어 그것이 곧 V2의 한계 지점이 된다. → task를 추가
- FD : 단일 인스턴스에 단일 프로세스이기 때문에 한계는 동일하다. 
- DB Connection Pool : API와 WebSocket이 같은 Pool을 공유하고 있기 때문에 Scale-up이 해결방법이 아니다. 
- SPOF(단일 인스턴스와 단일 AZ): 인스턴스 하나의 사양을 올려도 1대이기 때문에 장애 대응 정책이나 정기 배포에서 발생하는 연결 단절 문제는 여전히 남아 있다.

### 2. WebSocket 와 Spring 분리
API와 WebSocket 서버를 분리하는 것으로 서비스 성장에 따라 독립 확장할 수 있다. 각 서비스의 책임 범위는 다음과 같다. 
- API Service : REST, 팟 참여, 좌석, 정산 트랜잭션 
- WebSocket Service : 웹 소켓 연결·인증·로컬·세션·fan-out 등등 짧은 채팅 메시지 저장

서버를 분리하게 되면 채팅 OOM이 매칭·정산 API를 죽이지 않는다. 즉 커넥션 풀 분리를 통해 채팅 폭주가 정산 커넥션을 빼앗지 않게 된다. API와 Websocket는 배포 단위로 분리해서 각각의 확장성을 보장할 수 있다.

## Scale-out 도입 후 추가되는 문제
### 1) Scale-out 한 인스턴스 Scale-in 하는 방법
API의 경우 stateless 한 성격으로 연결을 끊어도 진행중인 요청만 전달하면 된다. 하지만 WebSocket은 Stateful 하기 때문에 사용자와의 연결이 종료되어도 연결된 N개의 연결은 여전히 가지고 있어야 연결이 된다. 기본적으로 WebSocket은 V1, V2 둘다 수 분에서 수 시간까지 유지한다. 
Scale-in을 위해 스케쥴링하려면 삭제하려는 task의 연결을 이전을 한 다음에 삭제하는 작업이 추가로 필요하다. 

### 2) 서버 부하 분산
V1에서는 Nginx·Next.js·Spring Boot·MySQL이 **같은 호스트의 OS 자원을 공유**한다. CPU 상한 합계가 이미 호스트 전체와 같고, FastAPI를 켜면 125% 초과한다. 컨테이너가 분리되어 있어도 장애는 격리되지 않는다. 
하나의 서버에 부하가 가는 걸 각각 다른 인스턴스로 수평 확장을 통해 부하 분산을 한다. 
### 3. 소켓의 Stateful 문제
V1에서는 하나의 인스턴스 안에서 단일 프로세스로 관리하고 있기 때문에 상태를 전달해주는 것이 자연스러웠다. 하지만 WebSocket 서버가 여러 개가 되면 상태를 전달하는 것에 문제가 생긴다. 
```plain text
사용자 A → WebSocket Task 1
사용자 B → WebSocket Task 2
```
즉 Task 1에서 발생한 메시지를 Task 2에 연결된 사용자에게 전달하려면 외부 이벤트 전달 수단이 필요하다. 
### 메시지 브로커와 이벤트 버스 구조
```plain text
API 또는 WebSocket Task 1
→ 메시지 브로커에 상태 전달
→ 이벤트 버스에 상태 전달 
→ 각 Task가 연결된 사용자에게 전송
```

### 4. RDB 데이터베이스 사용에 대한 이유
서비스에서 다루는 데이터는 다음과 같다. 
- 회원·팟·참여·정산 : 트랜잭션, 정합성, 좌석 정원 동시성
- 게시글 : 조인·필터·정렬
- **채팅 메시지 : append-only, 방 단위 시계열, 쓰기량 최대, 조인 불필요**

위의 두 데이터의 경우 RDB인 경우 유리하지만, 채팅 데이터를 영구 저장할 때 사용할 DB의 요구사항으로는 서비스가 확장됨에 따라 대량의 데이터가 될 가능성이 커 확장성이 좋은 DB여야 하기 때문에, RDB보다는 스키마 형태가 지정되지 않는 NoSQL을 일반적으로 사용한다.
여기서 고려해야 하는 점은 운영 인력이 1명인 조건에서 채팅 메시지 저장을 위한 저장소를 하나 더 늘렸을 때 발생하는 백업·복구 절차, 관측, 로컬 개발 환경, 정합성 경계를 관리하는 운영 비용이 성능에서 얻을 수 있는 이득보다 더 큰 가를 고민해야 한다. 

NoSQL과 RDB의 성능 차이는 E2E 테스트를 통해서 고려할 수 있지만 그 전에 현재 서비스의 채팅 입력이 전체 DB 쓰기에 차지하는 비율이 70%를 초과하는가에 대해서 고민이 우선적으로 해야할 것같다. 


### 최종 아키텍쳐
## **2. 인기 팟 집중과 좌석 락 경합**
V2의 팟 참여 요청은 거점별 유동성이 독립적이기 때문에, 전체 요청 수가 많지 않아도 특정 지역·노선·출발 시간에 수요가 집중될 수 있다. 
```plain text
같은 시간·노선의 팟 증가
→ 특정 인기 팟에 참여 요청 집중
→ 동일 좌석 row에 Lock 대기 발생
→ 각 요청이 DB 커넥션을 점유
→ HikariCP Pool 고갈
→ 다른 API도 커넥션 대기
→ 조회·커뮤니티·정산 요청까지 지연
```

> 매칭 쓰기 트래픽은 전체 RPS보다 동일 팟에 대한 동시 요청 수와 Lock 대기시간에 의해 먼저 한계에 도달한다.

이 한계에 도달하면 위의 순서대로 문제가 발생하고, 수평적 요청 증가 형태가 아니라 동일한 데이터에 대한 락 경합으로 전체 서비스에 영향을 준다. 

### Scale-up/Scale-out 으로 해결하지 않는다. 
MySQL을 인스턴스 분리해 Scale-up하게 되면, DB CPU와 I/O 여유를 확보할 수 있다. 트랜잭션 처리시간을 줄일 수 있지만, 여전히 동일 Row에 대한 Lock의 직렬성은 사라지지 않는다. 인기팟 하나가 DB의 서비스 커넥션을 점유하면 connectionTimeout 이 발생하기 때문이다. 따라서 Scale-up은 락 경합에 대한 문제의 해결 방법이 아니다. 
```plain text
서버 성능 증가
→ 개별 트랜잭션은 빨라질 수 있음
→ 동일 Row는 여전히 순차 처리
```
애플리케이션 서버를 여러 대로 Scale-out을 해도 모든 서버가 동일한 MySQL Row를 갱신하기 때문에 오히려 DB와 커넥션 풀의 부담이 증가할 수 있다.
```plain text
API 서버 증가
→ 동일 Row에 대한 동시 요청 증가
→ DB Lock 경쟁 증가
→ 커넥션 사용량 증가
```


### Queue 도입 (공부중)

## 3. 조회 트래픽 증가로 DB 부하
V2에서는 서비스 지역과 팟 수가 증가하면서 사용자가 한 번의 이동을 위해 여러 목록과 상세 페이지를 비교하게 된다.
```plain text
팟·지도 데이터 증가
→ 목록 조회 증가
→ 상세 조회·필터·지도 재조회 증가
→ 인기 지역·노선에 조회 집중
→ MySQL 조회 부하 증가
```
V1에서는 조회 요청이 다음 경로로 처리된다.
```plain text
사용자
→ Nginx
→ 단일 Spring Boot
→ 단일 MySQL
```
따라서 조회 트래픽이 증가하면 MySQL의 CPU와 디스크 I/O가 증가하고, 같은 DB를 사용하는 참여·승인·정산 요청까지 영향을 받을 수 있다.
```plain text
팟 목록과 지도 응답시간 증가
→ DB Connection Pool 대기 증가
→ Tomcat 요청 처리 대기 증가
→ 느린 조회가 쓰기 트랜잭션에 영향을 줌
→ Timeout에 따른 클라이언트 재요청 증가
→ 재요청이 다시 DB 부하률 증가
```


## 4. FastAPI 서버 추가
