# 트러블슈팅 보고서

> 작성일: 2026-12-23 · 대상 환경: AWS `ap-northeast-2` / IAM 사용자 `idk`

## 사례 1: CLI 루트 계정 인증 및 신규 IAM 사용자(`idk`) 권한/액세스 키 부재

### 1. 증상
- 실습 시작 시 `aws sts get-caller-identity`가 루트 계정(`arn:aws:iam::896094201368:root`)을 반환해 보안 요구사항(루트 계정 사용 금지)을 충족하지 못함.
- 사용자가 새로 생성한 IAM 사용자 `idk`의 CSV(`idk_credentials.csv`)는 콘솔 로그인용(`사용자 이름,암호,콘솔 로그인 URL`)이어서 AWS CLI용 Access Key가 존재하지 않았음.
- 또한 `idk` 사용자와 소속 그룹 `mola`에 EC2/VPC 생성 권한이 없어 CLI 실습 진행이 불가능한 상태였음.

### 2. 가설
1. 신규 IAM 사용자 생성 시 기본 콘솔 로그인 CSV만 발급되고 프로그래밍 방식 액세스 키(CLI용)는 별도 생성되지 않았을 것이다.
2. 사용자 `idk` 또는 그룹 `mola`에 비밀번호 변경 권한(`IAMUserChangePassword`)만 연결되어 있고 EC2/VPC 리소스 생성 정책이 아직 연결되지 않았을 것이다.

### 3. 검증
```bash
aws sts get-caller-identity
# -> arn:aws:iam::896094201368:root

head -n 1 ~/다운로드/idk_credentials.csv
# -> 사용자 이름,암호,콘솔 로그인 URL

aws iam list-attached-user-policies --user-name idk
# -> IAMUserChangePassword 만 존재

aws iam list-attached-group-policies --group-name mola
# -> [] (비어 있음)
```
가설 1, 2 모두 사실로 확인됨.

### 4. 조치
- `AdministratorAccess`, S3, RDS 등 무관한 권한을 제외하고, VPC·Subnet·IGW·Route Table·Security Group·EC2·EBS·Key Pair 실습 및 정리 액션만 허용하는 최소권한 인라인 정책 **`LabVpcEc2LeastPrivilege`**를 `idk`에 연결.
- `idk`용 CLI Access Key를 발급해 비밀값을 출력하지 않고 로컬 AWS CLI 프로파일(`idk`, 기본 리전 `ap-northeast-2`)에 직접 저장.

### 5. 결과
- `aws sts get-caller-identity --profile idk`가 `arn:aws:iam::896094201368:user/idk`를 정상 반환함.
- 이후 모든 VPC, Public Subnet, IGW, Route Table, Security Group, EC2 생성·검증·정리를 `--profile idk`로만 수행 완료.
- 외부 `GET http://52.78.192.139/` 및 `GET http://52.78.192.139/health` 모두 `HTTP/1.1 200 OK`, SSH 내부 `curl http://localhost` `200`, 아웃바운드 `curl https://example.com` `200` 확인.

### 6. 재발 방지
- 실습 착수 직후 반드시 `aws sts get-caller-identity`로 루트 계정 여부를 점검하고, 전용 프로파일(`--profile <lab>`)을 명시적으로 지정해 실행한다.
- 신규 IAM 사용자 생성 시 콘솔 로그인 자격증명과 CLI Access Key를 구분해 발급하고, 비밀 키/암호는 채팅·문서·저장소에 절대 기록하지 않는다.
- 최소권한 정책은 `AdministratorAccess` 대신 리소스·서비스 범위가 제한된 인라인 정책 템플릿으로 재사용한다.
