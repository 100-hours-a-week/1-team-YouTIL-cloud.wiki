### 1. 개요

단계 | 설명 | 추천 툴
-- | -- | --
빌드 | Next.js 앱 정적/SSR 빌드 | next build
테스트 | 단위/통합 테스트 | Jest, Cypress
정적 분석 | 코드 스타일 & 품질 검사 | ESLint, TypeScript
산출물 저장 | 정적 파일 저장 | GCP Server

### 2. 테스트 단계

- **도구**: `Jest`
- **목표**: UI 컴포넌트, 유틸 함수 등 프론트엔드 단위 로직 검증
- **명령어**:
    
    ```bash
    npm run test -- --coverage
    ```
    
- **결과 처리**:
    - 커버리지 리포트 생성 (`coverage/`)
    - 실패 시 CI 단계 종료 (PR 차단)

---

### 3. 빌드 단계

- **도구**: Next.js 기본 빌더 (`next build`)
- **명령어**:
    
    ```bash
    npm run build
    ```
    
- **출력물**:
    - `.next/` 폴더 생성 (SSR/Hydration)
    - 정적 export 시 `out/` 생성 가능 (`npm run export`)

---

### 4. 정적 분석 단계

- **도구**: `ESLint`, `TypeScript`
- **목표**:
    - 문법 오류 및 스타일 검사
    - 타입 불일치 사전 탐지
- **명령어**:
    
    ```bash
    npm run lint
    npx tsc --noEmit
    ```
    

---

### 5. 산출물 저장

- **출력 디렉토리**:
    - `.next/`: SSR(Server Side Rendering) 환경용 빌드 결과물
    - `out/`: `next export`를 통한 정적 배포용 HTML 파일
- **전송 대상**:
    - **정적 호스팅 서버**
        - GitHub Actions에서 `scp`를 통해 GCP VM 인스턴스로 빌드 산출물 전송
        - 서버 내 `/var/www/youtil-fe/` 등 Nginx의 정적 서빙 경로에 저장
        - 이후 Nginx를 통해 정적 페이지 제공
- **예시 GitHub Actions 설정**:

```yaml
- name: Deploy Frontend to GCP
  uses: appleboy/scp-action@v0.1.4
  with:
    host: ${{ secrets.GCP_HOST }}
    username: ${{ secrets.GCP_USERNAME }}
    key: ${{ secrets.GCP_SSH_KEY }}
    source: out/*
    target: /var/www/youtil-fe/
```

> ☑️ SSR 환경이 아닌 정적 배포 방식(next export) 기준이며,
> 
> 
> ☑️ `.next/` 디렉토리로 SSR 앱을 직접 배포하려면 별도 Node.js 서버가 필요합니다.
> 
> ☑️ Nginx 설정은 `/var/www/youtil-fe/index.html`을 기준으로 `try_files $uri /index.html;` 형태로 구성합니다.
> 

---

### 6. 스크립트

### 6.1. `feature/* → dev` : **단위 테스트 + 코드 품질 검사**

```yaml
# .github/workflows/feature-to-dev.yml

name: Feature → Dev Check

on:
  pull_request:
    branches: [ dev ]
    paths-ignore: ["README.md"]

jobs:
  quality-check:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18

      - name: Install deps
        run: npm ci

      - name: Lint
        run: npm run lint

      - name: Type Check
        run: npx tsc --noEmit

      - name: Unit Test
        run: npm run test -- --coverage
```

---

### 6.2. `dev` or `hotfix` → `prod` : **통합 테스트 + 빌드 + GCP 전송**

```yaml
# .github/workflows/dev-to-prod.yml

name: Frontend Dev/Hotfix → Prod Deploy

on:
  pull_request:
    branches: [ prod ]

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18

      - name: Install deps
        run: npm ci

      - name: Integration Test
        run: npm run test:e2e

      - name: Build & Export
        run: |
          npm run build
          npm run export

      - name: Deploy to GCP
        uses: appleboy/scp-action@v0.1.4
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USERNAME }}
          key: ${{ secrets.GCP_SSH_KEY }}
          source: "out/*"
          target: "/var/www/youtil-fe"
```