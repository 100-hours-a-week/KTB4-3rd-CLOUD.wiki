## 전체 CD 파이프라인
```plain text
PR
  └─ CI: lint·test·build·보안 검사

develop 반영
  └─ CI 성공 → ECR 이미지 push → Dev 자동 배포 → health/readiness → smoke test

Dev 검증 완료 릴리즈
  └─ 동일 이미지 Digest 선택 → Prod 승인 → Prod 배포 → health/readiness → smoke test → 관찰
```
이미지는 환경별로 다시 빌드하지 않는다. CI에서 만든 동일한 이미지 Digest를 Dev에서 검증하고 Prod로 승격한다.
Dev는 `develop` 반영 후 자동 배포한다. 실제 브랜치명이 다르면 현재 저장소의 통합 브랜치에 매핑한다.
Prod는 자동으로 배포 가능한 릴리즈를 만들되, Production 환경 승인 후 배포한다. 이것이 이 서비스의 V1에 적합한 지속적 전달 방식이다.

CD의 성공 기준을 아래 세가지로 정의한다. 
1. 새 버전이 실제 요청을 받을 준비가 되었는가.
2. 로그인·게시글·팟·채팅의 핵심 경로가 동작하는가.
3. 실패했을 때 이전 이미지로 되돌릴 수 있고, 데이터 변경은 별도의 복구 절차를 가지는가.


## 환경별 CD 트리거
| 대상 | 트리거 | 자동화 범위 | 실패 시 동작 |
| --- | --- | --- | --- |
| Pull Request | `pull_request` | CI만 실행. 배포하지 않음 | 머지 차단, PR에 실패 원인 기록 |
| Dev | `develop` 반영 후 CI 성공 | 이미지 push, Dev 자동 배포, health/readiness, smoke test | Dev 배포 중단 및 직전 Dev 이미지 복구 |
| Prod 전달 | 승인된 Dev 릴리즈의 `release_id` 또는 `v*` 태그 | 동일 Digest 확인, Production 승인 대기, 배포 준비 | Prod에는 변경 없음 |
| Prod 배포 | Production 환경 승인 | Compose 배포, health/readiness, smoke test, 관찰 | 자동 rollback 조건 또는 담당자 판단 |
| 긴급 rollback | `workflow_dispatch`로 이전 `release_id` 선택 | 이전 Digest 배포 및 검증 | rollback 자체가 실패하면 장애 대응 절차로 전환 |

Prod의 `push to main`을 사용해야 한다면, 해당 이벤트에서 바로 무인 배포하지 않고 “릴리즈 후보 생성 → Production 승인 → 배포” 단계로 나눈다. 단순히 `main`에 push되었다는 이유만으로 운영 변경이 실행되면 검증된 Dev artifact를 정확히 승격하기 어렵다.

## Artifact와 이미지 승격
CI는 frontend·backend 이미지를 빌드하고 테스트·취약점 검사를 통과한 뒤 ECR에 push한다. CD는 환경에 따라 이미지를 다시 빌드하지 않고 같은 Digest를 사용한다.
```plain text
Git SHA
  → release_id 생성
  → frontend/backend 이미지 build
  → 테스트·취약점 검사
  → ECR push
  → manifest에 tag·Digest 기록
  → Dev 배포
  → 동일 manifest로 Prod 승격
```

## 배포 전략 비교와 선택
| 전략 | 장점 | 단점 | 현재 서비스 적용 판단 |
| --- | --- | --- | --- |
| **Recreate** | Compose에서 가장 단순하고 비용이 낮음. 배포 절차와 rollback이 이해하기 쉬움 | 이전 버전을 내린 뒤 새 버전을 올리므로 중단 발생. 요청·WebSocket이 끊길 수 있음 | Dev 기본. Prod도 V1에서 여분 리소스가 없으면 계획 배포로 사용 |
| Rolling | 일부 인스턴스만 교체해 무중단에 가까움 | 다중 인스턴스, 로드밸런서, 세션·WebSocket·공유 상태가 필요 | 단일 EC2 Compose의 기본 전략으로 선택하지 않음 |
| **Blue-Green** | 새 버전을 별도로 기동하고 검증한 뒤 트래픽을 전환. 빠른 rollback 가능 | 구·신 버전 동시 실행으로 CPU·메모리 약 2배 여유 필요. DB migration 하위 호환과 연결 drain 필요 | Prod 무중단 요구가 확정되면 다음 단계의 권장안 |
| Canary | 소량 트래픽으로 위험을 낮추고 지표 기반으로 확대 가능 | 트래픽 분할, 관측성, 자동 판정이 필요. 낮은 트래픽에서는 통계적 의미가 약함 | 현재 V1에는 과도함. ECS/ALB 전환 후 검토 |
| Shadow | 실제 요청을 새 버전에 복제해 검증 가능 | 쓰기 요청의 중복 부작용과 데이터 격리가 어려움 | 기본 CD 전략으로 사용하지 않음 |
### 무중단 배포 도입 여부
서비스의 중요도만으로 무중단을 결정할 수 없고, 실제 운영 비용·트래픽·인프라 여유를 함께 고려해 무중단 배포 전략을 도입할 지 고민해야 한다. 
- 서비스 핵심 기능은 팟 모집·참여와 채팅이다.
- 운영 구조는 단일 EC2 + Docker Compose + MySQL이다.
- MySQL은 EBS에 저장된다.
- 팀은 MVP 단계이며 운영 복잡도를 크게 늘리지 않는 방향을 채택하고 있다.
- 현재 트래픽, 동시 WebSocket 수, 배포 중단 비용, EC2 여유 리소스는 확정되지 않았다.

무중단의 이점은 있지만 현재 Blue-Green을 도입하면 얻는 이익과 운영 복잡도를 비교해야 한다. 
| 전략 | 얻는 것 | 감수할 것 | 현재 판단 |
| --- | --- | --- | --- |
| Recreate | 구현·운영이 가장 단순하고 비용이 낮음 | 배포 중 짧은 중단 발생 | V1 기본 선택 |
| Rolling | 일부 인스턴스 교체로 무중단 가능 | 다중 인스턴스, 로드밸런서, 세션·WebSocket 관리 필요 | 현재 구조와 맞지 않음 |
| Blue-Green | 새 버전을 검증한 뒤 트래픽 전환, rollback이 빠름 | 앱 리소스 약 2배, DB 하위 호환, 연결 drain 필요 | 향후 조건부 도입 |
| Canary | 일부 사용자에게만 노출해 위험 축소 | 트래픽 분할·관측·자동 판정 필요 | 현재 규모에는 과도함 |
### 다운타임과 배포 시간대
| 항목 | 초기 제안 | 확정 방법 |
| --- | --- | --- |
| 계획 배포 중단 | 배포 1회당 60초 이내를 목표로 시작 | Dev에서 10회 이상 리허설 후 p95 배포 중단 시간 측정 |
| Prod 배포 시간대 | KST 02:00\~05:00를 기본 창으로 제안 | 1\~2주 access log에서 시간대별 요청·팟 생성·채팅 연결 분포 확인 |
| 피해야 할 시간대 | 통근으로 추정되는 07:00\~10:00, 17:00\~21:00 | 실제 운영 데이터로 재평가 |
| 배포 후 관찰 | Prod 배포 직후 최소 15분 집중 관찰 | 오류율·p95·핵심 이벤트 baseline 수집 후 조정 |

최종적으로 Dev, Prod 둘 다 `Recreate` 배포 전략을 선택했다. 
### Dev
Dev는 배포 빈도가 높고, 짧은 중단을 허용할 수 있다. 
- 이미지 pull 후 배포
- readiness 확인
- smoke test
- 실패 시 직전 이미지 Digest rollback
- 동시 배포 잠금
### Prod (V1)
- Production 승인 후 배포
- 트래픽이 낮은 시간대에 배포
- graceful shutdown
- readiness 및 smoke test
- 이전 이미지 Digest 보존
- 실패 시 직전 버전으로 rollback

V1의 목표는 무중단이 아니라 배포 중단 시간을 예측 가능하게 제한하고 실패 시 짧은 시간 안에 정상 버전으로 복구한다. 
## CD 배포 흐름
### Dev 지속적 배포
1. PR의 CI가 lint, unit/integration test, build, 취약점 검사를 통과한다.
2. `develop`에 반영되면 CI가 release manifest를 생성한다.
3. frontend·backend 이미지를 ECR에 push하고 Digest를 저장한다.
4. GitHub Actions가 Dev EC2에 SSM 명령을 보낸다.
5. EC2 배포 스크립트가 배포 잠금을 획득하고 manifest·환경·권한을 확인한다.
6. 이미지를 pull하고, 필요하면 backward-compatible migration을 실행한다.
7. Compose로 새 컨테이너를 기동하고 readiness를 기다린다.
8. 외부 endpoint와 핵심 read-only smoke test를 실행한다.
9. 성공하면 release를 Dev의 현재 버전으로 기록한다. 실패하면 직전 Dev Digest로 rollback한다.

### Prod 지속적 전달
1. Dev에서 검증된 `release_id`를 선택하거나 해당 릴리즈의 `v*` 태그를 생성한다.
2. CD가 manifest의 Digest가 Dev에 실제 배포·검증된 것인지 확인한다.
3. Production environment approval에서 담당자가 변경 내용, smoke 결과, migration 여부, rollback 대상을 확인한다.
4. 승인 후 동일 manifest를 Prod EC2에 전달한다. Prod에서 재빌드하지 않는다.
5. 배포 전 현재 release와 rollback 대상 release를 기록한다.
6. 이미지 pull, 설정 검증, migration, Compose 기동, readiness, smoke test 순으로 실행한다.
7. 배포 직후 오류율·p95 latency·재시작·DB 연결 수·WebSocket 재접속을 관찰한다.
8. 기준을 벗어나면 자동 또는 수동 rollback하고, 데이터 정합성 문제는 별도 장애 절차로 전환한다.


## CD 파이프라인 다이어그램
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/227fcb5d-94d8-43c7-9837-a6e78a0a4b17/5868061c-d7a5-4424-b1b0-9cfa2f373fda/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662NRJLE2I%2F20260907%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20260907T042749Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGsaCXVzLXdlc3QtMiJHMEUCIHJ89OZzlh4S1YkCF8520W9xbhOENcSIDwVyo4wKT6dHAiEAhU7JaVnu8t55ByAmjGTxVfrBRhHCjkgnjISPwgjHMZ0q%2FwMIMxAAGgw2Mzc0MjMxODM4MDUiDAbXoiKn0fsGliRArSrcA%2FJP79stB3HwqzDhBK0zJPbr46twxylT7yM6mwmqVi4SkOUQCo7fjC7dV%2FrYusMamx%2Bfm4P5XYFhaYDjlaK7ZZTfQVbWoE2UZJLpWgKkLv69GxhapOoipDaa0IOwz1hikE9GWLNlt3OxfP7ldolF9EanQqX1p0XrXRAEt0ONmag6adqsTzpTXDmhs39xOF9JOc9Bu6L%2FTKN6xwxTKrYYmDYV%2BDktiykxn3DBTGHdZf%2BnJgYJ8Oi1XiH6xs87Xn4RWGRs3DOMzkY%2F5dFYTSVZ%2FmFUvNcLVWDlxJp%2F3i9hTjCNovsASdRPUSIPUZ09BcKjEbWHDJ1ndKAk%2BKfQQx6riobUsRY9BDzXD6MPT7g3a8lZY%2FCD%2FuT5mkSXXXGvAozbcX8KnDwQn2qKNMlKhUETQmlqYThadALwJKVDflQEOoLHmRzx2edPwgdi%2FJw%2FxXdg9tkl%2FtusL3%2Br%2Fs%2BkUDn5R6JohSE9l%2BsZm414rB44StYgnmonGcps5r%2B6dNwpKj2ZYJBGdmX%2FvX1psFfaiQOHaC%2Ff9PSlddJN6AM%2FOYnwetrAf%2BwWW%2FB4bgnjLTQzunVnLKsMCx9u5hBkiJDlIdxKYsRIKDDvos2Xzob70CQ0O33bqQepBZ9Uq3xWWyfSMMa%2B%2BNQGOqUBQRm7%2FbtnsNdmDfDsHmCaEEo30syAMPIhGU2jnNxXQi4Y3nyUXvyj9BxhI9jVZPHyutRzqQo6bdmNR9nE0RE%2BDa2zaMfLF75zOiyXG0mh%2BFeT8sTLKHfb%2F1Kf8J1s%2BIMoKLwjJx2YY0CcEi8091A%2Bf9pA6T34Cfe8JR%2BxUg1akLRe6AvlJ%2FUpFQp1oq1wXMMfYCZnfc%2Bf8dDrfoKdjyzinnFKg6xt&X-Amz-Signature=f896308df88451a4e6ff84a24cab5f76b4ddabdc07a67483461d1b227f1d3d57&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


## V1 배포 구조의 한계
- **단일 EC2 의존성**: EC2, Docker, Nginx, 애플리케이션, MySQL이 같은 호스트에 있어 EC2 장애 발생 시 전체 서비스가 중단된다.
- **Recreate 배포의 다운타임**: 기존 컨테이너를 내리고 새 컨테이너를 기동하므로 배포 중 짧은 서비스 중단과 WebSocket 재연결이 발생할 수 있다.
- **무중단 배포**: Blue-Green이나 다중 인스턴스 구조가 아니므로 Prod에서도 무중단 배포를 보장할 수 없다.
- **Rollback 중 추가 중단 가능성**: 배포 실패 시 이전 Image Digest로 다시 Recreate해야 하므로 rollback 과정에서도 서비스 중단이 발생한다.
- **DB 장애와 migration 위험**: MySQL이 동일 EC2의 EBS에 있어 DB 장애가 애플리케이션 전체 기능에 영향을 주며, DB migration은 애플리케이션 rollback만으로 되돌릴 수 없다.
- **수평 확장 한계**: 단일 backend·frontend 컨테이너 기반이므로 트래픽 증가나 동시 채팅 연결 증가에 즉시 대응하기 어렵다.
- **배포 동시성 관리 필요**: Dev에 여러 변경이 연속으로 반영되면 배포가 겹치거나 이전 버전이 최신 버전을 덮어쓸 수 있으므로 배포 lock이 필요하다.
- **환경 격리 필요**: Dev와 Prod가 EC2, DB, Secret을 공유할 경우 Dev 배포가 Prod 장애로 이어질 수 있으므로 환경별 분리가 필요하다.
- **운영 장애 대응의 수동성**: EC2, EBS, MySQL 장애에 대한 자동 대체 경로가 없어 백업 복구와 수동 조치에 의존한다.
### V1에서 수용하는 범위
V1은 운영 비용과 구성 복잡도를 낮추기 위해 단일 EC2와 Docker Compose 기반의 계획 배포를 사용한다. 따라서 무중단 배포, 자동 호스트 장애 복구, 수평 확장은 보장하지 않는다. 대신 immutable Image Digest, 배포 lock, readiness·smoke test, 이전 버전 rollback, MySQL 백업·복구 절차를 통해 배포 실패와 장애 영향을 제한한다.
