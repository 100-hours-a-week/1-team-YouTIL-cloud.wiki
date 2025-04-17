# 1. 도입 배경

### “왜 이 설계를 택했는가 ?”

YOUTIL 프로젝트는 초기 단계에서 빠른 기능 구현과 실험 중심의 개발을 목표로 하고 있습니다. 이에 따라 복잡한 자동화 인프라보다 단순하고 직관적인 방식으로 서비스 전체를 운영할 수 있는 환경이 필요했습니다. 이 설계는 다음과 같은 맥락과 판단을 바탕으로 선택되었습니다.

---

# 2. 서비스 현황과 우선순위

- **서비스 구성**: 프론트엔드(Next.js), 백엔드(Spring Boot), AI 서버(FastAPI with Hugging Face)
- **개발 인원**: FE 1명, BE 2명, AI 2명, 클라우드 2명
- **서비스 트래픽**: 초기 사용자 수가 적고, 사용 시간도 비교적 예측 가능함 → **다운타임 감수 가능**

---

# 3. 수동 배포(Big Bang) 방식을 선택한 이유

## 💰 비용 측면

- GCP 프리티어를 최대한 활용하여 별도 오토스케일링, 로드밸런서, CI/CD 인프라를 구성하지 않고 **단일 인스턴스로 모든 서비스를 운영**함으로써 비용을 최소화함.

## 🧪 빠른 기능 실험 우선

- 자동화보다는 코드 변경 후 바로 서버에 적용하여 테스트하는 것이 중요함.
- 복잡한 배포 전략보다, git pull → 빌드 → 실행의 단순 루틴이 현 시점에서는 효과적.

## 👨‍💻 운영 부담 감소

- 초기에는 모든 배포를 클라우드 담당자 1~2명이 직접 관리함.
- GitHub → GCP Compute Engine으로 연결된 단순한 수동 배포 프로세스를 통해 전체 아키텍처를 명확히 이해하고 통제할 수 있음.

---

# 4. 현재 구조 요약

| 구성 요소 | 설명 |
|-----------|-------|
| **인프라** | GCP Compute Engine (Ubuntu 22.04 기반) |
| **프론트** | Next.js 빌드 후 Nginx로 서빙 |
| **백엔드** | Spring Boot, Gradle 빌드 후 jar 실행 |
| **AI 서버** | FastAPI + Hugging Face 모델 로딩 |
| **배포 방식** | 수동 SSH 접속 → Git pull → 빌드 및 실행 (`deploy.sh` 활용 예정) |
| **보안** | SSH 키 인증 기반 접속, GCP 방화벽에서 포트 제어 (ex. 8000) |

---

# 5. 현행 배포 방식의 주요 문제점 및 한계

## 5.1 ⏰ 시간 및 효율성 문제

- **수동 배포로 인한 과도한 시간 소요**  
  FE/BE/AI 각 인스턴스에 직접 SSH 접속해 git pull, build, 실행하는 방식이므로 평균 15~30분 소요됨

- **다운타임 발생**  
  기존 프로세스를 중지하고 새로 실행하는 구조라, 평균 3~5분간 서비스 중단이 발생함

- **작업 반복성**  
  프로젝트가 커질수록 명령어 반복, 순서 조정 등 작업자의 피로도와 실수 가능성 증가

- **배포 주체 집중화**  
  특정 클라우드 담당자에 의존하여 병목 발생 (업무 분산 어려움)

## 5.2 ⚠️ 품질 및 안정성 문제

- **인적 오류에 취약**  
  수작업 배포 방식은 명령어 오타, 설정 누락, 순서 오류 등 인적 실수 발생 가능성 높음

- **배포 순서 의존성 존재**  
  예시: BE API 변경 → FE 반영 필요 → AI 서빙 동기화 등 순서 중요하지만 자동화 미비

- **테스트 자동화 부족**  
  QA 테스트가 수동으로 이뤄지고, 전체 통합 테스트 환경이 부재함

## 5.3 🧱 환경 불일치 문제

- **로컬/운영 간 환경 차이**  
  버전 차이 (Java, Node, Python), 설정 누락 등으로 배포 후 예외 발생 빈번

- **환경 변수 관리 미흡**  
  `.env`, `application.yml`, 모델 경로 등 수동 작성 → 누락/오탈자 가능

## 5.4 🚧 구조적 한계 및 확장성 제약

- **모놀리식 서버 구조**  
  프론트엔드, 백엔드, AI 서버가 단일 GCP 인스턴스에 독립적으로 배포되어 리소스 병목 가능성 존재

- **무중단 배포 불가**  
  Blue-Green, Canary 전략 미적용 → 실시간 사용 중에도 서비스 일시 중단 발생

- **운영 자동화 부재**  
  CI/CD, 상태 알림, 모니터링 도구 등이 미비하여 장애 발생 시 실시간 감지 어려움

- **롤백 구조 한계**  
  `.jar`, 모델 파일, 정적 자산의 자동 백업 및 복원 구조 부재  
  `deploy.sh` 스크립트를 도입하면 일부 개선 가능하지만 완전 자동은 아님

- **테스트/운영 환경 미분리**  
  운영 인프라에 바로 코드가 배포됨 → staging 환경 없음  
  → A/B 테스트, 피처 플래그 등 적용에 제약

- **보안 위험 요소 존재**  
  SSH 키, GCP IAM, DB 접근 권한 공유 또는 노출 위험

---

# 배포 절차 설명서

## 프론트 배포

### 👀 스택

GCP Compute Engine + Nginx

---

### 🪧 구성 개요

| 항목 | 설명 |
|------|------|
| 코드 저장소 | https://github.com/100-hours-a-week/1-team-YouTIL-fe |
| 서버 OS | Ubuntu |
| 서버 사양 | e2-medium (vCPU 2개, 메모리 4GB) |
| 환경 | Node.js 18+, npm |
| 프레임워크 | React or Next.js |
| 웹 서버 | Nginx (정적 파일 서빙) |
| 빌드 위치 | `/home/ubuntu/1-team-YouTIL-fe/` |
| 정적 배포 경로 | `/var/www/youtil-fe/` |

---

### ⚙️ 환경 설정

<details> <summary>① 우분투 서버 기본 설정</summary>

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl git unzip nginx

curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

export NVM_DIR="$HOME/.nvm"
source "$NVM_DIR/nvm.sh"
```
</details>

<details> <summary>② NVM & Node.js 설치</summary>

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

export NVM_DIR="$HOME/.nvm"
source "$NVM_DIR/nvm.sh"

nvm install 18
nvm use 18
nvm alias default 18

node -v
npm -v
```
</details>

<details> <summary>③ GitHub 연동</summary>
```bash
# ssh-keygen 키 생성
ssh-keygen 

# 저장소 clone
git clone git@github.com:100-hours-a-week/1-team-YouTIL-fe.git
```
</details>

<details> <summary>④ Nginx 설치 및 방화벽 설정</summary>
```bash
sudo apt install -y nginx
sudo ufw allow 'Nginx Full'  # 방화벽 허용
```
</details>

<details> <summary>⑤ React 앱 정적 배포 환경 설정</summary>
```bash
server {
    listen 80;
    server_name your-domain.com;

    root /var/www/frontend;
    index index.html;

    location / {
        try_files $uri /index.html;
    }
}
```
</details>

<details> <summary>⑥ SSL 인증서 (HTTPS) 설정</summary>
```sudo apt install certbot python3-certbot-nginx

# Let's Encrypt SSL 발급
sudo certbot --nginx -d your-domain.com
```
</details>
