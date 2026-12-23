# 리소스 정리 체크리스트 (과금 방지)

> 정리 및 검증 일시: 2026-12-23 · 리전: `ap-northeast-2` · 실행 주체: `arn:aws:iam::896094201368:user/idk` (`--profile idk`)

## 정리 완료 내역

| 체크 | 리소스 종류 | 리소스 ID / 이름 | 조치 | 확인 결과 |
| --- | --- | --- | --- | --- |
| [x] | EC2 인스턴스 | `i-066d621ea7d69b542` (`lab-web-ec2`) | `terminate-instances` + `wait instance-terminated` | `terminated` 완료 |
| [x] | EBS 볼륨 | 8 GiB gp3 (루트 볼륨) | `DeleteOnTermination=true`로 자동 삭제 | 잔여 볼륨 `0` |
| [x] | Elastic IP | (미할당, Auto-assign Public IP만 사용) | `describe-addresses` 확인 | 잔여 EIP `0` |
| [x] | Key Pair | `aws-vpc-web-lab-key` | `delete-key-pair` | 삭제 완료 |
| [x] | Security Group | `sg-05976cf6c5b6c8930` (`lab-web-sg`) | `delete-security-group` | 잔여 SG `0` |
| [x] | Route Table | `rtb-083892a8da76d0668` (`lab-public-rtb`) | `disassociate-route-table` → `delete-route-table` | 삭제 완료 |
| [x] | Public Subnet | `subnet-006a7e8d2f54ff9e1` (`lab-public-subnet`) | `delete-subnet` | 잔여 Subnet `0` |
| [x] | Internet Gateway | `igw-08bd15ed4a68939c0` (`lab-igw`) | `detach-internet-gateway` → `delete-internet-gateway` | 잔여 IGW `0` |
| [x] | VPC | `vpc-0f0ba887a5931e373` (`lab-vpc`) | `delete-vpc` | 잔여 VPC `0` |

## CLI 최종 검증 로그

```text
Terminating EC2: i-066d621ea7d69b542
EC2 terminated.
Remaining tagged EBS volumes: 0
Remaining Elastic IPs: 0
KeyPair deleted: aws-vpc-web-lab-key
SecurityGroup deleted: sg-05976cf6c5b6c8930
RouteTable deleted: rtb-083892a8da76d0668
Subnet deleted: subnet-006a7e8d2f54ff9e1
IGW deleted: igw-08bd15ed4a68939c0
VPC deleted: vpc-0f0ba887a5931e373
FINAL CHECK -> VPCs:0 Subnets:0 IGWs:0 SGs:0 Vols:0 EIPs:0
```

## 참고 사항
- 실습 후 사용하지 않는 IAM 사용자(`idk`)의 Access Key를 추가로 비활성화/삭제하려면 AWS 콘솔 **IAM → 사용자 → `idk` → 보안 자격 증명**에서 정리하실 수 있습니다.
