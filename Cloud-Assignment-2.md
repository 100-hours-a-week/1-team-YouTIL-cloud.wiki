# 1. CI 도입 개요

## 1.1 문서 개요

이 문서는 본 프로젝트에 **지속적 통합(CI, Continuous Integration)** 환경을 설계하고 도입하기 위한 계획과 구체적인 구현 명세를 담고 있다. CI는 개발자가 코드 변경 사항을 자주 통합하고, 그에 따른 **자동화된 빌드, 테스트, 코드 품질 검사** 를 수행함으로써 프로젝트의 안정성과 개발 생산성을 동시에 확보할 수 있게 해준다. 본 문서에서는 CI 도구 선택 배경, 브랜치 전략과의 연계, 파이프라인 설계 및 활용 방안을 포함하고 있습니다.

## 1.2 CI 도입 배경

현재 프로젝트는 프론트엔드(Next.js), 백엔드(Spring Boot), AI 서버(FastAPI)로 구성되어 있으며, 각 파트의 개발 및 통합이 **동시에 병렬적으로 진행**되고 있다. 이 과정에서 다음과 같은 문제가 반복적으로 발생하고 있다:

- 코드 병합 이후에야 빌드/테스트 오류가 발견되는 경우
- 팀원 간 스타일 불일치 및 정적 분석 누락으로 인한 코드 품질 저하
- 테스트 수행 누락으로 인한 기능 불안정성
- 통합 주기 지연으로 발생하는 충돌 및 장애

이러한 문제를 사전에 방지하고, 병합 및 배포 과정에서의 **신뢰성과 자동화 수준을 높이기 위해 CI 도입이 필수적** 이라고 판단하였다.

## 1.3 기대 효과

CI 도입을 통해 다음과 같은 효과를 기대한다:

- **빌드 및 테스트 자동화** 로 통합 오류를 사전에 발견하여 품질 안정성 향상
- 코드 스타일 및 품질 검사를 통해 일관된 코드베이스 유지
- Pull Request 기반 워크플로우에 테스트/검사 자동화를 적용함으로써 리뷰 효율화
- 각 서비스별 빌드 결과물을 자동 저장 및 시각화함으로써 관리 효율 증가
- 장기적으로는 **CD(지속적 배포)** 로 확장 가능한 기반 확보

이를 통해 개발 과정에서 **“더 빠르고, 더 안정적인 통합”** 이 가능하며, 배포 주기를 줄이면서도 서비스 신뢰도를 향상시킬 수 있다.

# 2. CI 도구 선택 및 도입 필요성

## 2.1 후보 도구 비교 (GitHub Actions / GitLab CI / Jenkins)


도구 | 장점 | 단점
-- | -- | --
GitHub Actions | GitHub 저장소와 기본 연동, 설정이 간단함, 러닝커브 낮음, 커뮤니티 활발 | 고급 파이프라인 제어는 제한적
GitLab CI | GitLab과 완전 통합, 브랜치/머지 기반 조건 처리 유리, CD 강력 | GitLab을 쓰지 않는다면 도입 부담이 큼
Jenkins | 오픈소스 CI의 대표주자, 자유도와 유연성 최고 | 설정 복잡, 자체 서버 유지 필요, 초기 러닝커브 높음

## 2.2 최종 도구 선정 및 선정 이유

- **GitHub 기반 저장소 사용 중**이므로 별도 플랫폼 연동 없이 CI를 바로 구성 가능
- **YAML 기반 설정 방식**으로 러닝커브가 낮고, 설정이 직관적이며 빠르게 테스트 가능
- Node.js(Next.js), Java(Spring Boot), Python(FastAPI) 등 다양한 런타임 환경을 **공식적으로 지원**하며, 커뮤니티 제공 액션도 풍부함
- 워크플로우를 **브랜치 및 Pull Request 이벤트 기반으로 세밀하게 트리거** 가능
- GitHub 내부에서 **테스트 결과 확인, 배지 표시, PR 승인 차단 등** 다양한 개발 흐름과 연계 가능

# 3. CI 파이프라인 설계 및 명세

## 3.1 CI 파이프라인 개요

### 3.1.1 CI 테스트 및 빌드 도구

단계 | 프론트엔드 (Next.js) | 백엔드 (Spring Boot) | AI 서버 (FastAPI)
-- | -- | -- | --
빌드 | next build, next export(정적/SSR 빌드) | ./gradlew build(.jar 생성) | poetry build
테스트 | Jest, Cypress (E2E) | JUnit, Mockito | pytest, httpx
정적 분석 | ESLint, TypeScript | Checkstyle, Jacoco | flake8
산출물 저장 | out/ 또는 .next/→ GCP 서버 | build/libs/*.jar→ GCP 서버 | .whl → GCP 서버

---

### 3.1.1 CI 파이프라인 다이어그램

![youtil-ci](https://github.com/user-attachments/assets/f4f8c5ff-bbf5-4e0f-9e93-3a5c1357c377)

## 3.2 브랜치 전략

CI 파이프라인은 Git 브랜치 전략과 밀접하게 연결되어 있으며, 브랜치별로 **CI 트리거 조건과 실행 단계**를 차별화하여 구성하였다.

이를 통해 **기능 개발, 통합 테스트, 배포 준비** 각 단계에서 적절한 자동화 검증이 이루어질 수 있도록 한다.

### 3.2.1 `feature/*` 브랜치 전략 및 CI 정책

- `feature/*` 브랜치는 **개별 기능 개발**을 위한 작업 공간으로, 개발자가 자유롭게 커밋 및 push할 수 있습니다.
- 해당 브랜치에서는 **CI 파이프라인이 자동 실행되지 않으며**, 빠른 개발과 실험을 우선시합니다.
- 대신, 개발자는 로컬 또는 pre-commit 단계에서 다음 항목들을 직접 점검해야 합니다:
    - 코드 스타일 검사 (`eslint`, `prettier`, `flake8` 등)
    - 단위 테스트 (`npm test`, `pytest`, `./gradlew test`)
- 이 전략은 **개발의 자유도와 반복 속도를 확보**하면서, 이후 `dev` 브랜치 병합 시 엄격한 검증 단계를 적용할 수 있도록 구성됩니다.

---

### 3.2.2 `dev` 브랜치 CI 트리거 조건

- `feature/*` 브랜치의 작업은 `dev` 브랜치로 **Pull Request(또는 직접 머지)** 되며, 이 시점에 **CI 파이프라인이 자동 트리거**됩니다.
- 실행 항목:
    - 서비스별 빌드 검사 (Next.js, Spring Boot, FastAPI)
    - 단위 테스트 및 테스트 커버리지 측정
    - 코드 스타일 및 정적 분석 (ESLint, flake8, Checkstyle 등)
- `dev` 브랜치는 **통합 테스트 및 코드 품질 점검의 핵심 브랜치**로, PR 병합 전 자동 리뷰와 테스트를 통해 코드 안정성을 확보합니다.

---

### 3.2.3 `main` 브랜치 CI 트리거 조건

- `dev` 또는 `hotfix/*` 브랜치에서 **검증을 통과한 코드만 `main`(또는 `prod`) 브랜치로 머지**됩니다.
- `main` 브랜치에 머지될 경우, 아래 작업이 자동으로 수행됩니다:
    - 최종 빌드 및 통합 테스트
    - 산출물 생성 및 저장 (`.jar`, `out/`, `model.pt`)
    - GCP 서버로 전송 또는 배포 준비
- 해당 단계는 **운영 환경 반영 직전의 최종 검증 및 패키징 단계**이며, 필요 시 CD 파이프라인과 연결되어 자동 배포로 확장 가능합니다.

## 3.3 파이프라인 단계 구성

### 3.3.1 [프론트엔드 CI](./Cloud-Assignment-2-FE)

### 3.3.2 [벡엔드 CI](./Cloud-Assignment-2-BE)

### 3.3.3 [인공지능 CI](./Cloud-Assignment-2-AI)

# 4. CI 결과 활용 방안

## 4.1 빌드 결과 확인 방식

GitHub Actions를 기반으로 구성된 CI 파이프라인은 다음과 같은 경로를 통해 **빌드, 테스트, 분석 결과를 확인**할 수 있다:

- **GitHub UI 상 Workflows 탭**
    
    Pull Request 또는 커밋 상세 페이지에서 실행된 CI의 로그 확인 가능
    
    → 단계별 성공/실패 여부, 콘솔 출력, 테스트 리포트 확인
    
- **워크플로우 콘솔 로그**
    
    각 job에 대해 출력된 표준 로그를 실시간으로 확인 가능하며, 오류 발생 위치까지 추적 가능
    
- **PR 주석 / 상태 표시**
    
    PR 상단에서 CI 성공 여부가 아이콘(✓/✗)으로 표시되며, 클릭 시 상세 로그로 이동 가능

## 4.2 실패 시 알림

CI 실패 상황에서는 다음과 같은 방식으로 즉각적인 피드백이 가능하도록 설정할 수 있다:

- **Pull Request 차단**
    
    GitHub의 **Required Status Check** 기능을 활용하여, CI가 실패할 경우 PR을 머지할 수 없도록 설정
    
- **Discord 알림 연동**
    
    **Discord Webhook** 기능을 활용하여, **GitHub Actions에서 빌드 성공/실패 알림을 Discord 채널로 전송**
    
- **이메일 알림**
    
    GitHub 기본 설정을 통해 Actions 실패 시 관련 사용자에게 이메일 자동 발송 가능
    

> 📌 CI 실패 시 즉시 감지 → 수정 → 재실행 → 머지 승인이라는 자연스러운 피드백 루프를 구축
>

## 4.3 빌드 배지 표시

CI 파이프라인의 실행 상태를 **프로젝트의 README 파일에 배지 형태로 시각화**

이는 외부 기여자나 팀원들이 빌드 상태를 빠르게 인지하는 데 도움

- **GitHub Actions 빌드 배지**

> ✅ 파일명(frontend-ci.yml, backend-ci.yml, ai-ci.yml)은 실제 .github/workflows/ 경로의 파일명과 일치해야 함
> 
> 
> ✅ 사용자명 / 레포명 경로는 자신의 GitHub 계정 및 저장소 이름으로 바꿔야 함
>

- **적용 예 (README 상단)**:

```markdown
# YouTIL 프로젝트

![Frontend CI](https://github.com/100-hours-a-week/1-team-YouTIL-fe/actions/workflows/frontend-ci.yml/badge.svg)
![Backend CI](https://github.com/100-hours-a-week/1-team-YouTIL-be/actions/workflows/backend-ci.yml/badge.svg)
![AI CI](https://github.com/100-hours-a-week/1-team-YouTIL-ai/actions/workflows/ai-ci.yml/badge.svg)
```

- **결과 화면**

✅ Frontend CI | ✅ Backend CI | ✅ AI CI
-- | -- | --
성공 상태가 초록색, 실패 시 빨간색으로 자동 표시됨 |   |  


## 4.4 향후 확장 계획

CI 구축 이후, 다음 단계로 **지속적 배포(CD)**로의 확장이 가능

- **서비스별 자동 배포 연동**
    - `main` 브랜치 머지 시, S3 정적 업로드 / EC2 배포 스크립트 자동 실행
    - Docker 이미지 생성 + ECR 푸시 → ECS, GKE 배포 자동화
- **태그 기반 릴리스 트리거**
    - `v1.0.0` 태그 생성 시 GitHub Release 자동 발행 + 아티팩트 첨부
- **테스트 자동화 고도화**
    - 테스트 커버리지 기준 미달 시 PR 차단
    - 코드 품질 기준 점수화 (SonarQube Quality Gate 등)

> CI → CD 확장을 통해 "테스트 → 배포 → 피드백" 전체 파이프라인을 자동화하여 배포 속도와 안정성을 동시에 확보할 수 있다.
>