```plain text
행사 종료
→ 로그인·팟 조회·참여 요청 집중
→ WebSocket 핸드셰이크 집중
→ Nginx·Spring의 소켓·FD·세션 메모리 증가
→ 연결 처리 CPU 증가
→ 신규 연결 처리 지연

채팅 메시지 증가
→ Spring 메시지 처리 CPU 사용
→ 채팅 이력 DB 쓰기·MySQL 디스크 I/O 증가
→ DB 커넥션 대기
→ 메시지 전달과 참여 API 지연
```
## 신규 WebSocket 연결을 위한 CPU·메모리 할당

결론 : WebSocket 은 분리되어야 할 서버 
한계 미니멈 측정 몇개 이상하면 좋을지 소켓 서버의 스펙 구성 요소 결정 가능 
→ 어떻게 가용성을 챙길지 scale-up할지 scale-out 할지 
→ scale-out 선택 
→ stateful 한 소켓의 메시지 내용 전달 방법 
→ 이벤트 버스 고민 
## 2. 채팅 메시징 흐름에 따라 
메시징의 유형 
	채팅방 생성은 많이 하는데 (handshake)
	실제 유휴한 채팅방과 그 안에서의 실제 거래 메시지는 굉장히 적음 
	측정 : 메시징 흐름 (연결은 적은데 메시지가 많은 API의 CPU, 메모리 사용 측정, 연결은 많은데 메시지가 적은 API의 CPU, 메모리 사용 측정)
		Nginx, spring 컨테이너 리소스 고갈 미니멈 지점 측정
			아키택쳐 결론: 
			- websocket 과 spring container 분리 
			- scale-up의 문제가 아니라 scale-out의 문제 (웹소켓, spring boot)
			- websocket 서버를 여러개 확장 (하나의 서버로 RPS 어디까지 버티는지 측정 및 확인)
	IOPS도 측정 → 채팅 메시지 저장하기 때문
		DB에 대해서도 고민할 수 있음
		connection pool 
		다른 API 서비스의 요청이 밀릴 수 있는지 확인
		성능 측정 : MySQL 하드웨어 사향을 볼 수도 있고..

테스트 결론 

한계 지점 : 미니멈 지점 (가용성 파트에서 활용)
결론에 대한 추가 문제 
- websocket 서버 확장을 통해 stateful한 성격 어떻게 보장해줄지 
	- 다중 서버에 대해 어떻게 메시지 전달할 지 
	- 이벤트 버스
- 백엔드 스프링의 stateless 한거 어떻게 활용 → 가용성 (single AZ를 하는 이유)
