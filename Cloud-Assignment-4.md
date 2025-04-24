## **1. Docker 도입 배경 및 필요성**

### 1.1 기존 배포 방식

현재 서비스는 GitHub Actions 기반의 CI/CD 파이프라인을 통해 테스트, 빌드, 배포 절차가 자동화되어 있다.

전체 배포 흐름은 다음과 같다:

- 코드 푸시 → GitHub Actions 트리거
- 테스트 및 빌드 → 애플리케이션 파일(jar, 정적 파일 등) 생성
- GCP 인스턴스에 **SCP로 파일 전송**
- 전송 후, **SSH를 통해 실행 스크립트 실행**

이는 CI/CD의 기초적인 자동화는 갖춘 구조이지만, 서비스 실행은 **호스트 OS의 환경에 직접 의존**하는 구조로 남아있다. Docker 기반 배포는 도입되지 않은 상태다.

---

### 1.2 문제점

이와 같은 구조는 초기에는 단순하고 가벼운 배포 환경을 제공하지만, 운영이 확장되거나 팀이 협업하는 단계에서는 다음과 같은 문제점이 발생한다:

- **환경 일관성 부족**:
    
    로컬, CI, 운영 서버 간 Java 버전, Node 버전, Python 패키지 등 환경이 상이하여, "로컬에서는 되는데 서버에서는 안 되는" 문제가 반복됨.
    
- **운영 서버 종속성**:
    
    애플리케이션이 호스트 OS 위에서 직접 실행되므로, 서버 설정, 패키지 설치 여부, 사용자 권한 등에 민감하게 영향을 받음.
    
- **확장성 한계**:
    
    Auto Scaling Group으로 새로운 인스턴스를 띄우더라도, 각 서버에 필요한 런타임/환경/파일 배치 과정을 별도로 수행해야 하며 자동화에 제약이 있음.
    
- **버전 관리 및 롤백의 어려움**:
    
    코드 중심의 Git 버전은 존재하지만, 운영 서버에 어떤 파일이 어떤 설정으로 실행되고 있는지 상태 추적이 어렵고, 특정 시점으로의 롤백이 구조적으로 불편함.
    
- **리소스 제어 불가**:
    
    실행 중인 애플리케이션에 대해 CPU/메모리 제한을 걸 수 없고, 서버 전체 자원을 공유하는 방식으로 비효율적인 운영이 발생.

---

### 1.3 Docker 도입의 기대 효과

Docker 기반의 컨테이너화는 위 문제들을 다음과 같이 구조적으로 해소할 수 있다:

기존 문제점 | Docker 기반 해결 전략
-- | --
환경 일관성 부족 | Dockerfile 기반 이미지로 실행 환경 표준화. 개발/운영 완전 동일
운영 서버 종속성 | OS 독립적인 이미지 실행으로 서버 의존 제거
확장성 한계 | 이미지만 pull하면 즉시 실행 가능. Auto Scaling에 최적
버전 관리 어려움 | 이미지 태깅으로 실행 환경 자체를 버전 관리
리소스 제어 불가 | 컨테이너 단위로 CPU, 메모리 등 리소스 제한 가능

특히 GitHub Actions 내에서 Docker 이미지 빌드 → 이미지 저장소(ECR/S3) 푸시 → 서버에서 pull & 실행까지 자동화하면 **완전한 CI/CD 컨테이너 배포 체계**를 확립할 수 있다.

---

### **1.4 도입 전후 비교**

항목 | 도입 전 (파일 기반 배포) | 도입 후 (Docker 기반)
-- | -- | --
실행 환경 | 서버에 직접 설치 | Docker 이미지 기반
배포 방식 | SCP + SSH + 실행 스크립트 | Docker 이미지 pull + run
환경 구성 | 수동으로 설치 및 관리 | Dockerfile 기반으로 일관화
버전 관리 | 코드만 Git으로 관리 | 실행 환경까지 이미지로 버전 관리
롤백 | 이전 파일 재배포 필요 | 이전 이미지 태그 실행만으로 가능
확장 대응 | 새 서버마다 셋업 필요 | 이미지로 즉시 확장 가능
리소스 제어 | 없음 | CPU/메모리 제한 가능 (컨테이너 단위)

---

## **2. 컨테이너화 대상 및 범위**

### 2.1 서비스 구성 요소

현재 서비스는 다음과 같은 주요 구성 요소로 이루어져 있으며, 각 컴포넌트는 독립적으로 운영되거나 서로 간 연동되는 구조이다:

구성 요소 | 설명 | 현재 배포 방식
-- | -- | --
프론트엔드 (Next.js) | 정적/동적 웹 UI 제공 | 정적 파일 빌드 후 S3 + CloudFront 배포 또는 EC2 내 직접 실행
백엔드 (Spring Boot) | 비즈니스 로직, REST API | EC2 인스턴스에서 jar 파일 실행
인공지능 (FastAPI) | 자연어 처리 모델 API 제공 | GCP GPU 인스턴스에서 수동 실행
DB(MySQL) | 데이터 저장소 | AWS RDS로 외부 관리
Redis | 세션, Pub/Sub 캐시 서버 | EC2 또는 Redis 서비스 활용 예정

---

### 2.2 컨테이너화 대상 선정 이유

- **프론트엔드 (Next.js)**

Docker로 Node.js 런타임과 의존성을 일관되게 패키징하여, 로컬/운영 환경 차이를 제거할 수 있다.

정적 빌드 또는 SSR 서버를 이미지 단위로 관리하여, 빠른 재배포 및 버전 통제가 가능하다.

- **백엔드 (Spring Boot)**

Docker로 Java 버전과 빌드 환경을 고정하여, 환경 차이로 인한 실행 오류를 예방할 수 있다.

jar 파일을 이미지에 포함해 배포를 표준화하고, 빠른 롤백 및 재현 가능한 운영을 지원한다.

- **인공지능 서버 (FastAPI)**

Python, PyTorch, Transformers 등 복잡한 의존성을 이미지로 통합하여 일관된 실행 환경을 보장한다.

GPU 드라이버가 포함된 베이스 이미지를 사용해, 인스턴스 간 이동성과 관리 편의성을 높일 수 있다.

---

### 2.3 제외 대상 및 이유

컨테이너화의 실익이 낮거나, 상태 저장성이 높아 외부 서비스 형태가 적합한 구성 요소는 도입 대상에서 제외하였다:

- **RDS (MySQL)**

DB 데이터의 영속성과 백업/복구 측면에서 AWS RDS 관리형 서비스를 그대로 유지.

---

## **3. 시스템 구성도**

### 3.1 메인 서버
![main-docker](https://github.com/user-attachments/assets/d4ad042d-3267-49c0-9bad-e918c0e75b9f)

---

### 3.2 AI 서버
![ai_server](https://github.com/user-attachments/assets/d0436806-d537-4665-b32e-26847c9c4cf3)

---

## **4. Docker 기반 배포 전략**

### **4.1 이미지 빌드 전략**

Dockerfile을 통해 각 서비스별 실행 환경을 정의하고, Github Actions CI 환경에서 이를 자동 빌드하여 Docker 이미지를 생성한다.

---

### **4.1.1** Dockerfile 작성 규칙

1. **베이스 이미지**
    - 언어별 공식 slim/alpine 이미지 사용
    - 예: `openjdk:17-jdk-slim`, `node:18-alpine`
2. **작업 디렉토리 통일**
    - `WORKDIR /app`
    - 복사 위치도 `/app` 기준
3. **환경변수 설정은 `ENV` 또는 런타임 주입**
    - 민감 정보는 이미지에 직접 포함하지 않음
4. **`.dockerignore` 필수**
    - 불필요한 파일 제외 (예: `node_modules`, `.git`, `.log` 등)
5. **포트는 명시적으로 열기**
    - `EXPOSE 8080`
6. **ENTRYPOINT로 실행 명령 고정**
    - 예: `ENTRYPOINT ["java", "-jar", "app.jar"]`

---

### **4.1.2** 태그 관리 정책

- `latest`: 기본 개발 브랜치 (e.g., `main`)에서 빌드 시 할당
- `v{version}`: 릴리즈 태그 기반 (예: `v1.2.3`)으로 버전 관리
- `commit-{short_sha}`: 디버깅 또는 롤백 용도로 커밋 단위 태그 활용

이렇게 함으로써 `latest`로 간편 배포하고, 문제가 생겼을 때는 특정 태그로 빠르게 롤백 가능하다.

---

### **4.2 이미지 저장소 전략**

빌드된 Docker 이미지는 다음과 같은 저장소(Registry)에 업로드하여 관리한다:

저장소 | 사용 대상 | 장점 | 비고
-- | -- | -- | --
Amazon ECR | 프론트엔드, 백엔드 | AWS 기반 EC2 인프라와 연계 최적화 | IAM 기반 권한 설정 용이
GCP Artifact Registry | AI 서버 (FastAPI) | GCP GPU 인스턴스와 동일 리전 사용 시 레이턴시 최소화 | 서비스별 권한 세분화 필요
GHCR (GitHub Container Registry) | 보조 저장소 또는 테스트 용도 | GitHub Actions와 연동 간편 | 프라이빗 지원, 기본 플랫폼에 통합

> 현재 프로젝트는 GitHub Actions 기반의 CI/CD를 사용하고 있으며,
> 
> 
> **프론트엔드와 백엔드는 AWS EC2 환경에서 배포되므로 Amazon ECR을 기본 이미지 저장소로 사용**하고,
> 
> **AI 서버는 GCP GPU 인스턴스에서 운영되므로 GCP Artifact Registry에 별도로 관리**하는 방안을 채택한다.
>

---

### **4.3 리소스 사용 전략**

### 4.3.1 Prod

서버 이름 | 인프라 | 인스턴스 타입 | 주요 컨테이너
-- | -- | -- | --
youtil-web-prod | AWS | EC2 (t3.medium) | youtil-fe-prod (Next.js)
youtil-server-prod | AWS | EC2 (t3.medium) | youtil-be-prod (Spring Boot)
ryoutil-db-prod | AWS | EC2 (t3.micro) | youtil-redis-prod (Redis)
youtil-til-prod | GCP | GCE (a2-highgpu-1g) | youtil-til-prod (FastAPI + 모델)
youtil-interview-prod | GCP | GCE(n1-standard-4) | youtil-interview-prod (FastAPI + 모델)

---

### 4.3.2 Dev

서버 이름 | 인프라 | 인스턴스 타입 | 주요 컨테이너
-- | -- | -- | --
youtil-web-dev | AWS | EC2 (t3.medium) | youtil-fe-dev (Next.js)
youtil-server-dev | AWS | EC2 (t3.medium) | youtil-be-dev (Spring Boot)
youtil-db-dev | AWS | EC2 (t3.small) | youtil-mysql-dev (MySQL), youtil-redis-dev (Redis)

## **5. 기술 구성 및 배포 전략**

### 5.1 [프론트엔드](./Cloud-Assignment-4-FE)

### 5.2 [백엔드](./Cloud-Assignment-4-BE)

### 5.3 [인공지능](./Cloud-Assignment-4-AI)