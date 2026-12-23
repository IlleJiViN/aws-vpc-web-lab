# AWS VPC + EC2 Nginx Web Lab

> 검증 기준일: 2026-12-23 · 리전: `ap-northeast-2` (서울) · IAM 사용자: `idk` (`LabVpcEc2LeastPrivilege` 최소권한 인라인 정책)

## 1. 최종 제출물

| 항목 | 파일 경로 |
| --- | --- |
| 아키텍처 다이어그램 | [docs/architecture.png](./docs/architecture.png) |
| 외부 접속 증빙 | 본 `README.md` + [docs/screenshots/external-access.png](./docs/screenshots/external-access.png) |
| 트러블슈팅 보고서 | [docs/troubleshooting.md](./docs/troubleshooting.md) |
| 리소스 정리 체크리스트 | [docs/cleanup-checklist.md](./docs/cleanup-checklist.md) |

## 2. 아키텍처 다이어그램

![AWS VPC + EC2 Nginx Web Lab Architecture](./docs/architecture.png)

## 3. 접속 정보 및 외부 접속 증빙 (방식 A + B 모두 검증)

- **리전**: `ap-northeast-2`
- **EC2 인스턴스**: `i-066d621ea7d69b542` (`t3.micro`, Ubuntu 24.04 LTS, EBS 8 GiB gp3)
- **퍼블릭 IP**: `52.78.192.139` *(실습 종료 후 과금 방지를 위해 정리 완료됨)*
- **프라이빗 IP**: `10.0.1.229`
- **접속 방식**:
  - (A) `GET http://52.78.192.139/` → `HTTP/1.1 200 OK`
  - (B) `GET http://52.78.192.139/health` → `HTTP/1.1 200 OK` (`{"status":"ok","service":"nginx"}`)
  - SSH: `ssh -i aws-vpc-web-lab-key.pem ubuntu@52.78.192.139` (내 IP `211.178.11.54/32`만 허용)

### 외부 접속 및 내부/아웃바운드 검증 캡처

![External Access & EC2 Verification Capture](./docs/screenshots/external-access.png)

## 4. 필수 기능 & 보안 요구사항 충족 요약

- **네트워크**: VPC(`vpc-0f0ba887a5931e373`, `10.0.0.0/16`), Public Subnet(`subnet-006a7e8d2f54ff9e1`, `10.0.1.0/24`), IGW(`igw-08bd15ed4a68939c0`), Route Table(`rtb-083892a8da76d0668`, `0.0.0.0/0 → igw-08bd15ed4a68939c0`), EC2 아웃바운드 `curl https://example.com` → `HTTP 200`
- **컴퓨트/웹 서버**: `t3.micro`, Ubuntu 24.04 LTS, 8 GiB gp3, Nginx `active`, 내부 `curl http://localhost` → `HTTP 200`
- **보안 그룹(`sg-05976cf6c5b6c8930`)**:
  - TCP `80`: `0.0.0.0/0` 허용
  - TCP `22`: `211.178.11.54/32`만 허용
  - `0.0.0.0/0` 전체 포트(`0-65535`) 허용 없음
- **IAM 최소권한**: 루트 계정 사용 금지, 실습 전용 IAM 사용자 `idk`에 EC2/VPC 실습 액션만 허용하는 `LabVpcEc2LeastPrivilege` 인라인 정책만 연결 (`AdministratorAccess`, S3, RDS 등 무관 권한 제외)
- **과금 방지 정리**: [docs/cleanup-checklist.md](./docs/cleanup-checklist.md) 참고
