## V2 트래픽 증가에 따른 V1 아키텍쳐 한계 지점 
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/227fcb5d-94d8-43c7-9837-a6e78a0a4b17/9a71e3fd-977d-4f4f-ac92-651631fa0aa4/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662UCJNYYG%2F20260909%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20260909T022719Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICdczob%2FTRYgOb%2FNPFLvuvL1f5X9X%2BpAQ1dBCVww%2FhuuAiBdSBf%2Fc3Ln56qcPGvNsOyoLbYMutqlVCAqTvmxcBcP2Sr%2FAwhjEAAaDDYzNzQyMzE4MzgwNSIMrb3ltfQiieQhicTBKtwDBbfkCd27%2FyuQoxPqRXTmNBYPJn5ugAUrCO8V3emjT7RuogS0MKfUYr0J8rzifC7sPk3MXjCcAGyPhsgClsEfMR79G2ueGI6M5D5TTM16SdPDCfRPTFCTNb3koVtWgJSowhw6ZZbPJ5AYqAV48EYP%2BXt0uz%2FB99vQBvywy8i41yLBrpQIpvIkiBTr%2BvO2uF0mGQwqQo52sd74dv5MtfX3AfKI6eSyd8cXC4c%2BA3GsuehSHGdxBzcATKu5Z9k0a86Uy%2B2VHavySikxYU%2FlHumgaYZRMc%2FNsYC5jg%2BEGPXMqFFWhquylxjgQucaRbU4C0uGO1yChHdxJHYIYTkAvYdHNvwWja4%2BwClk4C2mrkt%2FXN7WNfNVzIZog1iyacrtn8SPafDVQwBlgMtmTDT5X0fIBzOoOVxmngDKlnql77DJDDn7WG0qNxy1%2FkTSxqJOqkT2%2BSq7Fvsqpn89F%2FSr2GynM2Z55ui%2B3c9%2Fiv8qYAKTe59S%2BZBGvPa8Vcsvm6J97OKJMtXDP5as4sp519LH2EBuPRrTbCBfXhgIFEbRO%2BOkwx4BCCXvSNF%2BpivGeKLXmEdIhHS01nRVQkI31G8e9IredjVbDE6eH4nnigGD0zbAcAWK19HC88qEbu%2Bmb2UwqvWC1QY6pgFrrm6fqV8TlZV4DcSZVLTUZtDpGtF99UHm5kp2jFepI9PoIl3trd3cprgNApngGZr4NUe5jMGpNmzQBYuXyiCnKzQINTk3ZkRmpWzqTwM6uU2F6oqKosMdsAEZpL4pvThf9lGQ%2Bz4mEL%2BBqJ4lnjLqKKgO9gEbH76STvHLYBFwAykeSMTPU88g2waBMTnOICjGsrNTgYaQeqbmFXXASbSdXKd6aqc8&X-Amz-Signature=2ef3a659adcf1eac28d231ea2b0de71b2d344639d574b1bcf7bcf1087534cc17&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
V1의 EC2 + Docker compose 구조에서 서비스 운영 환경인 Prod는 백엔드, 프론트, MySQL, Nginx가 컨테이너로 운영·관리되고 있다. 
### 1. 조회 트래픽 증가와 V1 한계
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
결과적으로 조회 기능의 지연이 매칭 참여와 정산 실패로 전파된다.

### 2. 인기 팟 집중과 좌석 락 경합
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

V1의 쓰기 트래픽 추정치는 약 0.27 RPS지만, 이는 하루 전체 요청량을 집중 시간으로 나눈 평균적인 값이다. 실제로는 출발 직전 특정 팟에 여러 사용자가 동시에 참여 요청을 보낼 수 있다.
따라서 V2에서 매칭 기능의 한계는 다음처럼 정의해야 한다.
> 매칭 쓰기 트래픽은 전체 RPS보다 동일 팟에 대한 동시 요청 수와 Lock 대기시간에 의해 먼저 한계에 도달한다.
이 한계에 도달하면 다음과 같은 순서로 문제가 발생하고, 수평적 요청 증가 형태가 아니라 동일한 데이터에 대한 락 경합으로 전체 서비스에 영향을 준다. 
```plain text
정원 초과 승인
→ 중복 참여 처리 지연
→ 참여 요청 Timeout
→ 좌석 수와 참여자 수 불일치
→ DB Connection Pool 고갈
→ 핵심 매칭 기능뿐 아니라 일반 조회 기능까지 영향
```

### 3. WebSocket 동시 연결 증가와 Spring Boot 한계
V2에서는 채팅방 진입과 팟 비교가 증가하고, 행사 피크에는 수천 명이 짧은 시간에 채팅방에 진입할 수 있다.
V1에서는 WebSocket이 회원·게시글·매칭·정산 API와 동일한 Spring Boot 프로세스에서 처리된다.
```plain text
사용자 증가
→ 채팅방 수 증가
→ 동시 WebSocket 연결 증가
→ 연결별 메모리·파일 디스크립터 사용 증가
→ 메시지 처리와 재접속 처리 증가
```

웹 소켓 연결 수가 증가하는 상황은 다음과 같다. 
- 행사 종료 직후 다수의 사용자가 동시에 채팅방 진입
- 배포로 기존 연결이 종료되어 재접속 요청 집중
- 네트워크 오류 후 클라이언트 재접속 폭주
- 인기 팟 채팅방에 연결 집중
- 메시지 저장을 위해 여러 WebSocket 요청이 DB를 동시에 사용

예상되는 장애 흐름은 다음과 같다.
```plain text
WebSocket 연결 증가
→ Spring Boot 메모리·파일 디스크립터 사용량 증가
→ 연결 지연 또는 연결 실패
→ 클라이언트 재접속 증가
→ WebSocket handshake와 최신 상태 조회 증가
→ Spring Boot·MySQL 부하 재증가
```
V1에서는 WebSocket과 일반 API가 같은 Spring Boot와 EC2 자원을 공유하므로, 채팅 트래픽 증가가 팟 조회나 참여 요청 처리에도 영향을 줄 수 있다.

### 4. Nginx 진입 계층의 병목
V2 이벤트 피크에서는 행사 종료 직후 수천 명이 동시에 앱을 실행하고 로그인·지도·모집 조회를 시작할 수 있다.
```plain text
수천 명 동시 접속
→ TLS Handshake 집중
→ Nginx CPU 사용량 증가
→ 요청 수락 및 업스트림 연결 지연
→ 사용자는 앱 로딩 화면에서 대기
```
V1 Nginx 컨테이너는 0.25 vCPU로 제한되어 있어, 애플리케이션 서버에 도달하기 전에 병목이 발생할 수 있다.
WebSocket은 클라이언트와 업스트림 연결을 모두 유지하므로 연결 수가 더 빠르게 증가한다.
```plain text
WebSocket 연결 3,000개
→ Nginx 소켓 약 6,000개 필요
→ worker_connections·파일 디스크립터 한계 접근
→ 기존 연결은 유지되지만 신규 연결 거부
→ 신규 사용자의 채팅방 진입 실패
```
현재 연결 제한 설정이 명확하지 않으면 이 장애는 CPU나 메모리 지표에 나타나지 않을 수 있다.
### 5. T3 CPU 크레딧과 컨테이너 리소스 한계
V1은 t3.medium 단일 인스턴스에서 Nginx, Next.js, Spring Boot, MySQL을 모두 실행한다.
```plain text
조회 RPS 증가
→ Next.js·Spring Boot CPU 사용량 증가
→ MySQL 쿼리 CPU 사용량 증가
→ 여러 컨테이너의 CPU 사용량 동시 증가
→ t3 CPU Credit 소진
```
T3 인스턴스는 짧은 피크에는 유리하지만, V2처럼 출퇴근 피크가 매일 반복되면 다음 문제가 발생한다.
- Unlimited 모드: CPU 초과 사용에 따른 추가 비용 발생
- Standard 모드: 크레딧 소진 이후 CPU 성능 저하
- OS·Docker·SSM·CloudWatch Agent의 CPU 여유 부족

또한 현재 컨테이너 CPU 제한 합계가 호스트의 2 vCPU와 동일하다.
```plain text
컨테이너 전체 CPU 사용량 증가
→ OS 및 운영 에이전트가 사용할 CPU 부족
→ 로그 전송·SSM 접속·헬스 체크 지연
→ 장애 대응 시작 자체가 늦어짐
```

V2에서 FastAPI까지 활성화하면 컨테이너 CPU 요구량이 호스트 CPU를 초과한다.


---
### 6. Next.js SSR의 이중 부하
V2에서는 목록과 상세 페이지 비교 조회가 증가한다. SSR 요청은 단순 API 요청보다 여러 계층에 동시에 부하를 준다.
```plain text
사용자 페이지 요청
→ Next.js SSR 렌더링
→ Next.js가 Spring Boot API 호출
→ Spring Boot가 MySQL 조회
→ SSR 결과 생성 후 사용자 응답
```
따라서 사용자 요청 1건이 다음 부하를 동시에 만든다.
```plain text
Next.js CPU·메모리 사용
+ Spring Boot 요청 처리
+ MySQL 조회
```

동시 페이지 요청이 증가하면 Next.js의 512MB 메모리와 0.5 vCPU 제한으로 GC와 렌더링 대기가 증가하고, 사용자는 API 일부가 늦는 것이 아니라 페이지 전체가 늦게 표시되는 현상을 경험하게 된다.


---
### 7. MySQL·EBS I/O 공유
V1에서는 MySQL 데이터 파일과 애플리케이션 로그가 동일 호스트와 EBS를 공유한다.
```plain text
조회 요청 증가
→ MySQL Buffer Pool Miss 증가
→ EBS 디스크 읽기 증가
→ MySQL 쿼리 지연
→ Connection Pool 대기 증가
```
동시에 트래픽 증가로 애플리케이션 로그도 증가한다.
```plain text
API 요청 증가
→ Docker 로그 증가
→ CloudWatch 전송 버퍼 증가
→ 동일 EBS에 로그 쓰기 증가
→ MySQL 디스크 읽기·쓰기 지연
```
컨테이너는 분리되어 있지만 디스크는 분리되어 있지 않기 때문에, 로그 증가가 DB 성능 저하로 이어질 수 있다.
