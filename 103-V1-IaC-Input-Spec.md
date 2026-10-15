# V1 아키텍처 IaC 입력 명세

> 기준 문서
>
> - [103 V1 아키텍쳐 설계](https://github.com/100-hours-a-week/KTB4-3rd-CLOUD/wiki/103-V1-%EC%95%84%ED%82%A4%ED%85%8D%EC%B3%90-%EC%84%A4%EA%B3%84)
> - [101 서버 구성](https://github.com/100-hours-a-week/KTB4-3rd-CLOUD/wiki/101-%EC%84%9C%EB%B2%84-%EA%B5%AC%EC%84%B1)
> - `docs/103-Milestones-Docker-Compose.md`

## 1. 목적과 값의 상태

이 문서는 V1 아키텍처의 결정을 Terraform 등의 IaC 코드에 바로 옮길 수 있도록
리소스, 변수, 권한과 미결정 값을 분리한다. 아직 부하 테스트와 운영 정책으로
확정되지 않은 수치를 확정 사양으로 취급하지 않는다.

| 상태 | 의미 |
| --- | --- |
| 확정 | 기준 문서에 직접 명시된 값 |
| 초기 권장 | IaC 구현을 시작하기 위한 기본값. 배포 전 검토 필요 |
| 결정 필요 | 실제 계정, 네트워크, 도메인 또는 운영 정책 입력 필요 |

## 2. IaC가 보장해야 하는 아키텍처 결정

| 구분 | 값 | 상태 |
| --- | --- | --- |
| AWS 리전 | `ap-northeast-2` (서울) | 확정 |
| 환경 | `dev`, `prod` | 확정 |
| 컴퓨팅 | 환경별 EC2 1대, 총 2대 | 확정 |
| 환경 격리 | Dev와 Prod를 서로 다른 EC2로 분리 | 확정 |
| 배치 방식 | 각 EC2에서 Docker Compose 실행 | 확정 |
| 외부 진입점 | 각 EC2의 Nginx `80`, `443`만 공개 | 확정 |
| 애플리케이션 | Next.js, Spring Boot, 선택적인 FastAPI | 확정 |
| 데이터베이스 | 환경별 EC2의 MySQL 컨테이너 | 확정 |
| 로드 밸런서 | 사용하지 않음 | 확정 |
| NAT Gateway | 사용하지 않음 | 확정 |
| 서브넷 | 인터넷 게이트웨이 경로가 있는 Public Subnet | 확정 |
| 운영 접속 | Prod는 SSM, Dev는 SSM 및 제한된 SSH | 확정 |
| 이미지 저장소 | Amazon ECR | 확정 |
| 로그 | CloudWatch Logs로 외부 보존 | 확정 |
| 백업·사용자 파일 | S3에 저장하고 용도와 환경별로 분리 | 확정 |
| 배포 인증 | GitHub Actions OIDC로 AWS Role 사용 | 확정 |
| 고가용성 | 제공하지 않음. 환경별 EC2가 단일 장애점 | 확정 |

### 2.1 단일 AZ 기준 적용 수치

아래 값은 V1 Terraform의 기본 입력값으로 사용한다. 실제 값 없이는 정할 수 없는
팀 공인 IP와 도메인만 필수 변수로 남긴다.

#### VPC, Subnet, Route Table

| 항목 | 값 |
| --- | --- |
| Region | `ap-northeast-2` |
| VPC 수 | `1` |
| VPC CIDR | `10.20.0.0/16` |
| DNS support / hostname | `true` / `true` |
| Instance tenancy | `default` |
| IPv6 CIDR | 사용하지 않음 |
| Availability Zone 수 | `1` |
| Availability Zone | `ap-northeast-2a` |
| Public Subnet 수 | `1` |
| Prod Subnet | `10.20.10.0/24`, `ap-northeast-2a` |
| Dev Subnet | `10.20.20.0/24`, `ap-northeast-2a` |
|  |
| `map_public_ip_on_launch` | `false` — EC2별 EIP 사용 |
| Internet Gateway | `1`개 |
| NAT Gateway | `0`개 |
| Elastic IP | `2`개 — Dev 1, Prod 1 |
| Route Table | `2`개 — Dev 1, Prod 1 |
| 각 Route Table local route | `10.20.0.0/16 -> local` |
| 각 Route Table public route | `0.0.0.0/0 -> Internet Gateway` |
| Custom Network ACL | `0`개 — VPC default NACL 사용 |

단일 AZ이므로 AZ 장애 시 Dev와 Prod가 동시에 영향을 받는다. 이 구성은 환경별 배포와
리소스 경합은 분리하지만 가용 영역 장애를 격리하지는 않는다.

#### EC2

| 항목 | Dev | Prod |
| --- | --- | --- |
| 인스턴스 수 | `1` | `1` |
| Instance type | `t3.medium` | `t3.medium` |
| vCPU / Memory | `2 vCPU / 4 GiB` | `2 vCPU / 4 GiB` |
| Architecture | `x86_64` | `x86_64` |
| AMI | Ubuntu 24.04 LTS (Noble) 최신 x86_64 SSM parameter | 동일 |
| AMI parameter | `/aws/service/canonical/ubuntu/server/noble/stable/current/amd64/hvm/ebs-gp3/ami-id` | 동일 |
| OS 접속 사용자 | `ubuntu` | `ubuntu` |
| Root EBS | `gp3`, `30 GiB`, `3,000 IOPS`, `125 MiB/s` | 동일 |
| Data EBS | `gp3`, `30 GiB`, `3,000 IOPS`, `125 MiB/s` | `gp3`, `30 GiB`, `3,000 IOPS`, `125 MiB/s` |
| EBS encryption | `true` | `true` |
| Root delete on termination | `true` | `true` |
| Data delete on termination | `false` | `false` |
| Data mount | `/mnt/docker-data` | `/mnt/docker-data` |
| Elastic IP | `1` | `1` |
| Detailed monitoring | `false` — 기본 5분 metric | `false` — 기본 5분 metric |
| IMDS endpoint | enabled, token required, hop limit `2` | 동일 |
| EC2 key pair | 기존 Dev 운영자 key 이름 | `null` |
| 운영 접속 | 제한된 SSH | SSM only |

#### Security Group

| 환경 | Ingress 규칙 수 | Egress 규칙 수 | IPv6 규칙 수 |
| --- | ---: | ---: | ---: |
| Prod | `2` | `1` | `0` |
| Dev | `3` | `1` | `0` |

Prod는 `80/443`을 `0.0.0.0/0`에 공개하고 SSH 규칙을 생성하지 않는다. Dev의
`80/443`은 `dev_qa_cidrs`, `22`는 `admin_cidrs`의 실제 공인 IPv4 `/32` 목록만
허용한다. 두 목록에는 `0.0.0.0/0`를 허용하지 않는다. 양쪽 환경의 egress는
`tcp/443 -> 0.0.0.0/0` 한 개다.

#### IAM

| 항목 | 수치/값 |
| --- | --- |
| EC2 IAM role | `2`개 — `moyeota-ec2-dev`, `moyeota-ec2-prod` |
| Instance profile | `2`개 |
| GitHub Actions role | `3`개 — CI, Dev CD, Prod CD |
| GitHub OIDC provider | `1`개 |
| 총 IAM role | `5`개 |
| Role max session duration | `3,600`초 |
| EC2 managed policy | `AmazonSSMManagedInstanceCore` 1개씩 연결 |
| EC2 custom policy | 환경별 `1`개 |
| GitHub OIDC audience | `sts.amazonaws.com` |

EC2 custom policy는 ECR pull 4개 action, CloudWatch Logs 3개 action과 자기 환경의 S3
backup/deployment prefix 접근만 허용한다. GitHub role trust의 `sub`에는 실제 FE, BE,
AI, CLOUD repository와 branch 또는 GitHub Environment를 입력한다.

#### ECR

| 항목 | 수치/값 |
| --- | --- |
| Repository 수 | `4`개 |
| Repository | `moyeota/nginx`, `moyeota/fe`, `moyeota/be`, `moyeota/ai` |
| Tag mutability | `IMMUTABLE` |
| Scan on push | `true` |
| Encryption | `AES256` |
| Force delete | `false` |
| `dev-*` 보존 | repository별 최근 `20`개 |
| `rc-*` 보존 | repository별 최근 `10`개 |
| `prod-*` 보존 | repository별 최근 `10`개 |
| Untagged image | `7`일 후 삭제 |

배포에는 tag가 아닌 `@sha256:<digest>`를 사용한다. 질문에서 중복된 ECR 항목은
repository 설정과 EC2의 ECR pull 권한으로 나누어 반영한다.

#### SSM

| 항목 | 수치/값 |
| --- | --- |
| SSM managed instance | `2`대 |
| SSM VPC endpoint | `0`개 — Public Subnet의 HTTPS egress 사용 |
| Session idle timeout | `20`분 |
| Maximum session duration | `60`분 |
| Run Command document | `AWS-RunShellScript` |
| Command execution timeout | `900`초 |
| Max concurrency | `1` |
| Max errors | `0` |
| Prod SSH ingress | `0`개 |

Secret을 Parameter Store에 둘 경우 경로만 IaC에서 만들고 실제 `SecureString` 값은
Terraform 밖에서 주입한다. V1 필수 secret은 환경별 MySQL 사용자 비밀번호, MySQL
root 비밀번호, JWT secret의 `3`개이며 Dev/Prod 합계 `6`개다. AI 활성화 시 환경별
외부 API key를 추가한다.

#### CloudWatch

| 항목 | Dev | Prod |
| --- | --- | --- |
| App log group | `5`개 | `5`개 |
| SSM session log group | `1`개 | `1`개 |
| 총 log group | `6`개 | `6`개 |
| Log retention | `14`일 | `30`일 |
| CloudWatch Agent metric interval | `60`초 | `60`초 |
| EC2 alarm | `4`개 | `4`개 |

환경별 alarm 초기값은 다음과 같다.

| Alarm | Threshold | Period / Evaluation |
| --- | --- | --- |
| CPU high | `CPUUtilization >= 80%` | `300`초 x `3`회 |
| Instance status failed | `StatusCheckFailed >= 1` | `60`초 x `2`회 |
| Memory high | `mem_used_percent >= 85%` | `300`초 x `3`회 |
| Data disk high | `disk_used_percent >= 80%` | `300`초 x `3`회 |

알람 수신용 SNS topic은 공용 `1`개를 만들고 실제 구독 이메일 또는 ChatOps endpoint는
별도 입력값으로 받는다.

#### Route 53

| 항목 | 수치/값 |
| --- | --- |
| Hosted Zone | 기존 public hosted zone `1`개 사용 |
| A record | `2`개 |
| Prod record | `app.<domain> -> Prod EIP` |
| Dev record | `dev.<domain> -> Dev EIP` |
| TTL | `300`초 |
| Alias record | `false` — EIP 값을 사용하는 일반 A record |
| AAAA record | `0`개 |
| Route 53 health check | `0`개 |
| Failover/weighted policy | 사용하지 않음 |

실제 `<domain>`, hosted zone ID, `dev_qa_cidrs`, `admin_cidrs`, Dev key pair 이름과
알람 구독 대상은 apply 전 필수 입력값이다.

## 3. Terraform 리소스 목록

| 영역 | Terraform 리소스 예시 | 수량/범위 | 주요 입력 |
| --- | --- | --- | --- |
| Provider | `aws` provider | 1 | `ap-northeast-2`, 공통 태그 |
| Network | `aws_vpc` | 1 | VPC CIDR |
| Network | `aws_internet_gateway` | 1 | VPC 연결 |
| Network | `aws_subnet` | 2 | Dev/Prod Public CIDR, AZ |
| Network | `aws_route_table`, association | 환경별 1 | `0.0.0.0/0 -> IGW` |
| Address | `aws_eip` | 2 | Dev/Prod EC2 고정 공인 IP |
| Security | `aws_security_group` | 2 | 환경별 ingress/egress |
| Compute | `aws_instance` 또는 EC2 module | 2 | AMI, type, profile, user data |
| Storage | root EBS | EC2별 1 | encrypted `gp3` |
| Storage | 별도 data EBS | EC2별 1 권장 | Docker/MySQL 영속 데이터 |
| IAM | EC2 role, instance profile | 환경별 1 | SSM, ECR pull, S3, Logs |
| Registry | `aws_ecr_repository` | 4 | `nginx`, `fe`, `be`, `ai` |
| Object storage | `aws_s3_bucket` | 3 권장 | backup, upload, deployment |
| Logging | `aws_cloudwatch_log_group` | 환경·서비스별 | retention, encryption |
| DNS | `aws_route53_record` | 2 | Prod/Dev 도메인 -> EIP |
| CI/CD IAM | GitHub OIDC provider와 roles | provider 1, role 3 권장 | CI, Dev CD, Prod CD |
| Secret path | SSM Parameter Store 또는 Secrets Manager | 환경별 | 이름만 IaC 관리, 값은 별도 주입 |
| State | 원격 state S3와 잠금 | bootstrap 1식 | workload와 분리 |

IPv6, ALB, NAT Gateway, RDS, Auto Scaling Group은 V1 범위에 포함하지 않는다.

## 4. 환경별 초기 입력값

다음 값은 IaC 골격을 만들기 위한 초기 권장값이다. 특히 인스턴스와 볼륨 크기는
부하 테스트 및 실제 데이터 증가량으로 조정한다.

| 변수 | Dev | Prod | 상태/근거 |
| --- | --- | --- | --- |
| `environment` | `dev` | `prod` | 확정 |
| `aws_region` | `ap-northeast-2` | `ap-northeast-2` | 확정 |
| `vpc_cidr` | `10.20.0.0/16` 공용 | `10.20.0.0/16` 공용 | 초기 권장, 사내/VPN CIDR 충돌 확인 |
| `subnet_cidr` | `10.20.20.0/24` | `10.20.10.0/24` | 초기 권장 |
| `availability_zone` | `ap-northeast-2a` | `ap-northeast-2a` | 단일 AZ 기준, 계정에서 사용 가능 여부 확인 |
| `public_ip` | EIP 1개 | EIP 1개 | 초기 권장, DNS와 stop/start 안정성 |
| `ami_architecture` | `x86_64` | `x86_64` | 현재 이미지 build 대상 `linux/amd64`와 일치 |
| `ami` | 최신 Ubuntu 24.04 LTS SSM parameter 조회 | 동일 | 초기 권장, AMI ID 하드코딩 금지 |
| `instance_type` | `t3.medium` | `t3.large` | 초기 권장, AI 비활성 기준 |
| `root_volume_type` | `gp3` | `gp3` | 초기 권장 |
| `root_volume_size_gib` | `30` | `30` | 초기 권장 |
| `data_volume_type` | `gp3` | `gp3` | 초기 권장 |
| `data_volume_size_gib` | `30` | `50` | 초기 권장, DB·이미지 증가량으로 조정 |
| `ebs_encrypted` | `true` | `true` | 초기 권장 |
| `delete_data_volume_on_termination` | `false` | `false` | 초기 권장 |
| `ai_enabled` | `false` | `false` | V1 기본값 |
| `log_retention_days` | `14` | `30` | 초기 권장 |
| `backup_retention_days` | `7` | `30` | 초기 권장, RPO/RTO 결정 후 확정 |
| `stop_when_unused` | `true` | `false` | Dev 비용 절감 방침 |

컨테이너 제한의 합계는 AI를 제외해도 CPU `2.0`, 메모리 약 `2.125 GiB`다. OS,
Docker daemon, 로그 수집기, 파일 캐시와 배포 작업의 여유가 필요하므로 Dev는
`t3.medium`을 시작점으로, Prod는 `t3.large`를 시작점으로 둔다. 이는 성능 보장값이
아니며 HTTP p95/p99, WebSocket 동시 연결, JVM GC, MySQL buffer와 OOM 발생 여부로
검증해야 한다. FastAPI를 활성화하면 별도 측정 후 인스턴스 타입을 다시 선택한다.

### 4.1 EC2 내부 Compose 계약

IaC가 직접 컨테이너를 생성하지는 않지만, 인스턴스 크기와 Security Group 검증에는
다음 실행 계약을 사용한다.

| 서비스 | 내부 포트 | 외부 공개 | CPU | Memory | Swap | 영속 데이터 |
| --- | ---: | --- | ---: | ---: | ---: | --- |
| Nginx | 80/443 | Host 80/443 | 0.25 | 128 MB | 없음 | 인증서 read-only mount |
| Next.js | 3000 | 없음 | 0.50 | 512 MB | 없음 | 없음 |
| Spring Boot | 8080 | 없음 | 0.75 | 768 MB | 256 MB | 없음 |
| MySQL | 3306 | 없음 | 0.50 | 768 MB | 없음 | named volume -> data EBS |
| FastAPI | 8000 | 없음 | 측정 필요 | 측정 필요 | 측정 필요 | V1 기본 비활성 |

```text
/       -> frontend:3000
/api/*  -> backend:8080
/ws/*   -> backend:8080 (WebSocket Upgrade)
/ai/*   -> ai:8000 (선택 기능)
```

## 5. 보안 그룹 규칙

### 5.1 Prod EC2

| 방향 | Protocol | Port | Source/Destination | 설명 |
| --- | --- | ---: | --- | --- |
| Ingress | TCP | 80 | `0.0.0.0/0` | HTTPS redirect 또는 인증서 발급 |
| Ingress | TCP | 443 | `0.0.0.0/0` | Nginx HTTPS |
| Egress | TCP | 443 | `0.0.0.0/0` | ECR, S3, SSM, CloudWatch, 외부 API |

Prod에는 22번 ingress를 만들지 않는다. 운영 접속과 배포는 SSM을 사용한다.

### 5.2 Dev EC2

| 방향 | Protocol | Port | Source/Destination | 설명 |
| --- | --- | ---: | --- | --- |
| Ingress | TCP | 80 | `dev_qa_cidrs` | 통합 테스트, HTTPS redirect |
| Ingress | TCP | 443 | `dev_qa_cidrs` | 통합 테스트 HTTPS |
| Ingress | TCP | 22 | `admin_cidrs` | 임시 운영 SSH |
| Egress | TCP | 443 | `0.0.0.0/0` | ECR, S3, SSM, CloudWatch, 외부 API |

`dev_qa_cidrs`와 `admin_cidrs`는 `/32` 또는 조직의 고정 CIDR만 허용한다. 두 변수에
`0.0.0.0/0`가 들어오면 plan 단계의 validation으로 실패시킨다.

AWS Security Group의 목적지는 도메인 이름이 아니라 CIDR, Security Group 또는
Prefix List로 표현한다. 따라서 문서의 "외부 전체 또는 허용 도메인" 중 V1 IaC로
직접 구현 가능한 값은 `tcp/443 -> 0.0.0.0/0`이다. 도메인 단위 egress 통제가
필수라면 HTTP proxy, DNS Firewall, Network Firewall 등의 별도 설계가 필요하며 V1
최소 구성에는 포함하지 않는다.

## 6. EC2와 부트스트랩

### 6.1 EC2 공통 태그

```text
Project     = moyeota
Environment = dev | prod
ManagedBy   = terraform
Service     = compose-host
Owner       = cloud
```

### 6.2 user data 또는 이미지 빌드가 준비할 항목

1. Docker Engine과 Docker Compose v2 설치
2. SSM Agent와 CloudWatch Agent 설치·활성화
3. data EBS format/mount 및 재부팅 후 자동 mount
4. Docker `data-root`를 data EBS로 지정
5. `/opt/moyeota/{deploy,certs,backup}` 생성과 권한 설정
6. `/opt/moyeota/deploy/runtime.env`와 `release.env`를 `0600`으로 관리
7. CloudWatch 로그 전송 설정
8. 배포 스크립트가 사용할 AWS region과 환경명 설정

MySQL named volume을 root EBS가 아니라 별도 data EBS에 보존하려면 Docker의
`data-root`를 data EBS mount 아래로 이동한다. 이 설정 없이 EC2를 교체하면 named
volume도 함께 잃을 수 있다. Prod data volume은 Terraform의 실수로 삭제되지 않도록
별도의 보호 정책과 삭제 전 수동 승인 절차를 둔다.

실제 비밀번호, JWT Secret, 외부 API key, 인증서 private key를 user data, Terraform
variable, `tfvars`, output에 넣지 않는다. IaC는 secret의 경로와 접근 권한만 만들고,
실제 값은 배포 과정에서 별도로 주입한다.

## 7. IAM 권한 매트릭스

### 7.1 EC2 instance role

Dev와 Prod role을 분리하고 각 환경의 S3 prefix와 CloudWatch log group만 접근하게 한다.

| 목적 | 최소 action 범위 |
| --- | --- |
| SSM 접속 | AWS managed policy `AmazonSSMManagedInstanceCore` |
| ECR 인증 | `ecr:GetAuthorizationToken` (`Resource = *`) |
| ECR pull | `ecr:BatchCheckLayerAvailability`, `ecr:GetDownloadUrlForLayer`, `ecr:BatchGetImage`를 4개 repository ARN으로 제한 |
| DB 백업 업로드 | `s3:PutObject`, 필요한 multipart action을 자기 환경의 backup prefix로 제한 |
| 배포 bundle 조회 | `s3:GetObject`를 자기 환경의 deployment prefix로 제한 |
| 로그 전송 | `logs:CreateLogStream`, `logs:DescribeLogStreams`, `logs:PutLogEvents`를 자기 환경 log group으로 제한 |

`s3:*`, `ecr:*`, `logs:*`와 같은 광범위 권한은 사용하지 않는다.

### 7.2 GitHub Actions OIDC roles

| Role | 사용 주체 | 권한 |
| --- | --- | --- |
| `moyeota-ci-ecr-push` | FE/BE/AI/CLOUD 이미지 workflow | ECR 인증과 대상 repository push |
| `moyeota-cd-dev` | CLOUD Dev environment | Dev deployment prefix upload, Dev EC2에 SSM command 실행·결과 조회 |
| `moyeota-cd-prod` | CLOUD Prod environment | Prod deployment prefix upload, Prod EC2에 SSM command 실행·결과 조회 |

OIDC provider는 `https://token.actions.githubusercontent.com`, audience는
`sts.amazonaws.com`을 사용한다. Trust policy의 `sub` 조건을 조직 전체 wildcard로
두지 않고 실제 repository와 branch 또는 GitHub Environment로 제한한다. Prod role은
GitHub의 Prod Environment 승인 이후에만 assume할 수 있게 분리한다.

## 8. ECR, S3와 CloudWatch

### 8.1 ECR repositories

| 이름 | 설정 |
| --- | --- |
| `moyeota/nginx` | tag immutable, scan on push, AES256 |
| `moyeota/fe` | tag immutable, scan on push, AES256 |
| `moyeota/be` | tag immutable, scan on push, AES256 |
| `moyeota/ai` | tag immutable, scan on push, AES256 |

이미지는 `dev-<sha7>`, `rc-v<version>-<sha7>`, `prod-v<version>-<sha7>` tag로 push하되
배포 manifest에는 tag가 아닌 `@sha256:<digest>`를 저장한다. MySQL도 floating tag가
아닌 digest를 사용한다.

### 8.2 S3 buckets

버킷 이름은 전역 유일성이 필요하므로 AWS account ID 또는 별도 suffix를 포함한다.

| 논리 이름 | 이름 예시 | Prefix | 초기 lifecycle |
| --- | --- | --- | --- |
| Deployment | `moyeota-<account-id>-deployments` | `dev/`, `prod/` | 7일 후 삭제 |
| DB backup | `moyeota-<account-id>-backups` | `dev/mysql/`, `prod/mysql/` | Dev 7일, Prod 30일 |
| User upload | `moyeota-<account-id>-uploads` | `dev/`, `prod/` | 자동 삭제 없음 |

세 버킷 모두 Public Access Block, server-side encryption, versioning을 활성화한다.
사용자 파일 버킷은 public ACL을 사용하지 않고 애플리케이션의 서명 URL 또는 이후
도입할 CloudFront를 통해 제공한다. DB backup과 사용자 파일은 IAM policy에서도
prefix를 분리한다.

### 8.3 CloudWatch log groups

```text
/moyeota/dev/nginx
/moyeota/dev/frontend
/moyeota/dev/backend
/moyeota/dev/mysql
/moyeota/dev/ai
/moyeota/prod/nginx
/moyeota/prod/frontend
/moyeota/prod/backend
/moyeota/prod/mysql
/moyeota/prod/ai
```

IaC는 log group과 retention을 먼저 생성한다. Compose는 서비스별 `awslogs` driver를
사용하거나 CloudWatch Agent가 Docker log를 서비스별로 구분해 전송하도록 후속 설정이
필요하다. 현재의 로컬 `json-file` rotation만으로는 EC2 장애 후 로그를 보존할 수 없다.

## 9. DNS와 TLS

| 변수 | 예시 | 상태 |
| --- | --- | --- |
| `hosted_zone_name` | `example.com` | 결정 필요 |
| `prod_fqdn` | `app.example.com` | 결정 필요 |
| `dev_fqdn` | `dev.example.com` | 결정 필요 |
| Prod record | `A -> Prod EIP` | 초기 권장 |
| Dev record | `A -> Dev EIP` | 초기 권장 |

ALB 없이 EC2 Nginx에서 TLS를 종료하므로 Route 53 record만 만드는 것으로 인증서가
설치되지는 않는다. Certbot/ACME 사용, 외부에서 발급한 인증서 배포, 또는 향후 ALB와
ACM 사용 중 하나를 별도 결정해야 한다. 인증서 private key는 Terraform state에 넣지
않는다.

## 10. Terraform 입력 예시

아래 값은 실제 Secret을 포함하지 않는 root module 입력의 예시다.

```hcl
project_name = "moyeota"
aws_region   = "ap-northeast-2"

network = {
  vpc_cidr = "10.20.0.0/16"
  prod = {
    subnet_cidr      = "10.20.10.0/24"
    availability_zone = "ap-northeast-2a"
  }
  dev = {
    subnet_cidr      = "10.20.20.0/24"
    availability_zone = "ap-northeast-2a"
  }
}

environments = {
  dev = {
    instance_type        = "t3.medium"
    root_volume_size_gib = 30
    data_volume_size_gib = 30
    log_retention_days   = 14
    backup_retention_days = 7
    public_ingress_cidrs = ["<DEV_QA_PUBLIC_IP>/32"]
    ssh_ingress_cidrs    = ["<ADMIN_PUBLIC_IP>/32"]
    ssh_enabled          = true
  }
  prod = {
    instance_type        = "t3.large"
    root_volume_size_gib = 30
    data_volume_size_gib = 50
    log_retention_days   = 30
    backup_retention_days = 30
    public_ingress_cidrs = ["0.0.0.0/0"]
    ssh_ingress_cidrs    = []
    ssh_enabled          = false
  }
}

ecr_repositories = ["moyeota/nginx", "moyeota/fe", "moyeota/be", "moyeota/ai"]
```

`<DEV_QA_PUBLIC_IP>`와 `<ADMIN_PUBLIC_IP>`는 placeholder이므로 그대로 apply할 수 없게
validation을 추가한다.

## 11. 권장 state와 module 경계

```text
infra/
├── bootstrap/       # remote state bucket와 잠금
├── modules/
│   ├── network/
│   ├── compute/
│   ├── iam-ec2/
│   ├── ecr/
│   ├── s3/
│   ├── observability/
│   └── github-oidc/
└── live/
    ├── shared/      # VPC, ECR, OIDC, 공용 bucket
    ├── dev/         # Dev EC2, EIP, SG, IAM, logs
    └── prod/        # Prod EC2, EIP, SG, IAM, logs
```

Dev와 Prod state를 분리해 Dev 변경이 Prod 리소스를 함께 수정하거나 삭제하는 위험을
줄인다. Prod state, S3 backup bucket과 data EBS에는 삭제 방지와 별도 승인 절차를 둔다.

## 12. Apply 전에 반드시 확정할 값

- [ ] AWS account ID와 Terraform 실행 role
- [ ] VPC CIDR이 학교·회사·VPN 네트워크와 충돌하지 않는지
- [ ] 사용할 Availability Zone
- [ ] Dev/QA public CIDR과 운영자 SSH CIDR
- [ ] Dev SSH public key 또는 기존 EC2 Key Pair 이름
- [ ] 실제 도메인과 Route 53 hosted zone ID
- [ ] Nginx TLS 인증서 발급·갱신 방식
- [ ] FE, BE, AI, CLOUD의 정확한 GitHub repository 이름과 허용 branch/environment
- [ ] 실제 S3 bucket 이름 또는 이름 suffix
- [ ] DB backup 주기, RPO, 보존기간과 정기 복구 훈련 절차
- [ ] 사용자 파일의 보존·삭제·CORS 정책
- [ ] CloudWatch 로그 보존기간과 알람 수신 대상
- [ ] Dev/Prod 인스턴스와 data EBS의 최종 용량
- [ ] FastAPI 활성화 여부와 활성화 시 CPU·메모리 측정값
- [ ] EC2 교체 시 MySQL data volume을 재연결하고 복구하는 runbook

## 13. 검증 기준

1. `terraform fmt`, `validate`와 정적 보안 검사를 통과한다.
2. plan에 NAT Gateway, ALB, RDS, Prod SSH ingress가 없어야 한다.
3. Dev의 80/443/22 source에 `0.0.0.0/0`가 없어야 한다.
4. Prod에는 80/443 ingress만 있고 운영 접속은 SSM으로 가능해야 한다.
5. EC2에서 ECR pull, S3 backup upload, CloudWatch log 전송이 최소 권한으로 동작한다.
6. 내부 서비스 포트 `3000`, `8080`, `8000`, `3306`은 호스트나 Security Group에 공개되지 않는다.
7. EC2를 교체해도 별도 data EBS와 S3 backup을 이용해 MySQL을 복구할 수 있어야 한다.
8. Dev와 Prod의 IAM role, S3 prefix, log group, state가 서로 분리되어야 한다.
9. 배포 manifest의 모든 애플리케이션 이미지는 ECR digest를 사용해야 한다.
10. 인스턴스 타입은 실제 부하 테스트 후 확정하고, AI 활성화 시 다시 검증한다.
