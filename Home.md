<html><head></head><body><h1>YouTIL Cloud Wiki ☁️</h1>
<h3><a href="">서비스 바로가기</a></h3>
<p><a href="https://github.com/100-hours-a-week/1-team-YouTIL-cloud">Cloud Repository</a></p>

## 목차
> - [인프라 개발 일정](#인프라-개발-일정)
> - [인프라 콘베션 루르](#인프라-콘베션-루르)
> - [트러블 슈팅](#트러블-슈팅)
> - [인프라 구성도](#인프라-구성도)
> - [CI/CD 파이프라인](#CI/CD-파이프라인)
> - [IaC 및 보안 관리 도구](#IaC-및-보안-관리-도구)

## 설계 문서
### 1단계: [Big Bang 방식 수작업 배포](./Cloud-Assignment-1)

### 2단계: [CI(지속적 통합) 파이프라인 구축](./Cloud-Assignment-2)

### 3단계: [CD(지속적 배포) 파이프라인 구축](./Cloud-Assignment-3)

## 인프라-개발-일정

기간 | 주요 작업
-- | --
25/04 ~ | Web-3Tier 구축
25/05 ~ | 장애 테스트
25/06 ~ | EKS, ArgoCD 도입
25/07 ~ | 부하 테스트

## 인프라 콘베션 루르

### 1. 테러폴 파일 구조 안
```
terraform/
  ├── environments/
  │   ├── dev/
  │   └── prod/
  └── modules/
      ├── network/
      ├── compute/
      ├── security/
      ├── storage/
      └── monitoring/
```
- environments: 현객별 terraform 구성
- modules: VPC, EC2, ALB, RDS, IAM 등 단위별 모듈 구현

### 2. 환경 변수 설정 자료
- 파일명: `terraform.tfvars`
- 변수명: snake_case

### 3. Git 코리아 설정
- 인프라 바위로그 또한 사용
- `.gitignore` 설정: `*.tfstate`, `.terraform/`, `*.backup` 등 제외

### 4. 파일/변수 명명 권칭
- main.tf, variables.tf, outputs.tf 등 버퍼티 시간 도움

<br />

## 트러블 슈팅
- [[1. Terraform backend state lock issue](./)](링크)
- [[2. ALB routing 문제](./)](링크)
- [[3. CloudWatch Metrics 누락 이슈](./)](링크)

<br />

## 인프라 구성도
> 인프라 구성 이미지 (png/svg) 또는 Diagram 링크 삽입

<br />

## CI/CD 파이프라인
- GitHub Actions 기반 Terraform CI 구축
- PR 시 `terraform plan`, merge 시 `terraform apply`
- 환경별 워크플로우 분리 (dev/prod)
- 배포 전후 slack 알림 연계

<br />

## IaC 및 보안 관리 도구
| 도구 | 역할 | 목적 |
|--------|---------|---------|
| Terraform | IaC 구현 | AWS 및 자유 조절과 자본과도 관리 |
| tfsec | 보안 linter | 사용자 대응 전 보안 오류 사전 검증 |
| checkov | 정책 및 misconfiguration 검증 | 방지 가능한 이익 검증 |
| Terragrunt | Terraform wrapper | 복잡한 탐색 구조 및 DRY 구현 |
| AWS Config | 관리 도구 | AWS 자유 조절 검사 |

<br />

최종적으로 Cloud Wiki는 하위 조치, 파이프라인, 정책 관리까지 한 구조의 IaC 활성화를 통해, 자본과도화 가능한 파이프라인 및 개발 환경을 가지고 입니다.