### 1. 개요

단계 | 설명 | 추천 툴
-- | -- | --
빌드 | Gradle을 통한 코드 컴파일 & 패키징 | ./gradlew build
테스트 | 단위/통합 테스트 자동 실행 | JUnit, Mockito
정적 분석 | 코드 품질 검사 | Checkstyle, JaCoCo
산출물 저장 | .jar 아티팩트 저장 | GCP Server

---

### 2. 테스트 단계

- **도구**: `JUnit`, `Mockito`
- **목표**: 핵심 서비스 로직 및 의존성 격리된 테스트 자동 실행
- **명령어**:
    
    ```bash
    ./gradlew test
    ```
    
- **출력물**:
    - 테스트 결과 리포트: `build/reports/tests/test/index.html`
    - 실패 시 파이프라인 중단 및 PR 차단
- **커버리지**:
    - `JaCoCo` 연동으로 커버리지 측정

---

### 3. 빌드 단계

- **도구**: `Gradle`
- **명령어**:
    
    ```bash
    ./gradlew build
    ```
    
- **설명**:
    - 소스 컴파일, 테스트 수행, 실행 가능한 `.jar` 생성
    - 결과 파일 위치: `build/libs/*.jar`

---

### 4. 정적 분석 단계

- **도구**: `Checkstyle`
- **목표**:
    - 코드 스타일, 코드 스멜, 보안 취약점 탐지
- **명령어**:
    
    ```bash
    ./gradlew checkstyleMain spotbugsMain pmdMain
    ```
    
- **결과**:
    - `build/reports/checkstyle/`
    - `build/reports/spotbugs/`
    - `build/reports/pmd/`

---

### 5. 산출물 저장

- **출력 디렉토리**:
    - `build/libs/` 내 `.jar` 실행 파일 (예: `app.jar`)
- **전송 대상**:
    - **GCP 애플리케이션 서버**
        - GitHub Actions에서 `scp`를 통해 GCP VM 인스턴스로 `.jar` 파일 전송
        - GCP 서버 내 지정 디렉토리(예: `/home/ubuntu/youtil-be-deploy/`)에 저장
        - 이후 `java -jar` 명령어로 실행하거나 배포 스크립트를 통해 자동 재시작
- **예시 GitHub Actions 설정**:

```yaml
- name: Deploy JAR to GCP
  uses: appleboy/scp-action@v0.1.4
  with:
    host: ${{ secrets.GCP_HOST }}
    username: ${{ secrets.GCP_USERNAME }}
    key: ${{ secrets.GCP_SSH_KEY }}
    source: build/libs/*.jar
    target: /home/ubuntu/youtil-be-deploy/
```

> ☑️ SSH 관련 비밀 값(GCP_HOST, GCP_USERNAME, GCP_SSH_KEY)은 GitHub Secrets에 사전 등록 필요
> 
> 
> ☑️ 서버에는 해당 `.jar` 파일을 실행하는 배포 스크립트(`deploy.sh` 등)가 위치해 있어야 합니다
> 

---

### 6. 스크립트

### 6.1. `feature/*` → `dev` : **단위 테스트 + 코드 품질 검사**

```yaml
# .github/workflows/feature-to-dev.yml

name: Backend Feature → Dev Check

on:
  pull_request:
    branches: [ dev ]
    paths-ignore: ["README.md"]

jobs:
  backend-quality:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          distribution: 'temurin'
          java-version: 17

      - name: Grant execute permission to Gradle
        run: chmod +x ./gradlew

      - name: Dependency Install & Lint Check
        run: ./gradlew checkstyleMain

      - name: Unit Test
        run: ./gradlew test --info
```

---

### 6.2. `dev` or `hotfix/*` → `prod` : **통합 테스트 + 빌드 + GCP 서버 전송**

```yaml
# .github/workflows/dev-to-prod.yml

name: Backend Dev/Hotfix → Prod Deploy

on:
  pull_request:
    branches: [ prod ]

jobs:
  backend-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          distribution: 'temurin'
          java-version: 17

      - name: Grant execute permission to Gradle
        run: chmod +x ./gradlew

      - name: Integration Test
        run: ./gradlew integrationTest --info

      - name: Build JAR
        run: ./gradlew clean build

      - name: Deploy .jar to GCP
        uses: appleboy/scp-action@v0.1.4
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USERNAME }}
          key: ${{ secrets.GCP_SSH_KEY }}
          source: build/libs/*.jar
          target: /home/ubuntu/youtil-be-deploy/
```