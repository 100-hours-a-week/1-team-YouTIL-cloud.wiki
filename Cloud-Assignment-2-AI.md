### 1. 개요

단계 | 설명 | 추천 툴
-- | -- | --
빌드 | 파이썬은 빌드보다 패키징 중심 | poetry
테스트 | 유닛/기능 테스트 | pytest, httpx
정적 분석 | 코드 스타일, 품질 검사 | flake8
산출물 저장 | 모델, 패키지, Docker 이미지 등 | GCP Server

---

### 2. 테스트 단계

- **도구**: `pytest`, `httpx`
- **목표**: 라우터, 서비스 함수, 의존성 모킹 등을 포함한 단위 및 통합 테스트 수행
- **명령어**:
    
    ```bash
    pytest --disable-warnings --cov=.
    ```
    
- **결과 처리**:
    - 커버리지 리포트 출력 (`htmlcov/`, `.coverage`)
    - 실패 시 PR 차단 가능
- **http 요청 기반 테스트**:
    - `httpx.AsyncClient`로 FastAPI 엔드포인트 테스트

---

### 3. 빌드 단계

- **도구**: `poetry`
- **명령어**:
    
    ```bash
    poetry install
    poetry build
    ```
    
- **설명**:
    - `pyproject.toml`을 기반으로 의존성 설치 및 배포 가능한 패키지 생성
    - `.whl`, `.tar.gz` 형식으로 Python 패키지를 `dist/` 디렉토리에 출력
    - 빌드된 패키지는 PyPI 업로드, 내부 배포, Docker 이미지화 등 다양한 방식으로 활용 가능

> ☑️ 빌드 결과 위치: dist/*.whl, dist/*.tar.gz
> 
> 
> ☑️ 실행형 서비스로 직접 배포할 경우에는 Docker 방식이 병행 사용되기도 함
> 

---

### 4. 정적 분석 단계

- **도구**: `flake8`
- **명령어**:
    
    ```bash
    flake8 .
    ```
    
- **설명**:
    - Python 코드의 스타일 및 문법 오류를 **PEP8 기준**에 따라 검사
    - 불필요한 공백, 들여쓰기 오류, 변수 사용 오류 등 기본적인 코드 품질 문제를 사전에 방지
- **목표**:
    - 협업 시 일관된 코드 스타일 유지
    - 린트 오류를 PR 단계에서 미리 차단하여 품질 관리

> ☑️ 설정 파일로 .flake8 또는 setup.cfg에 룰 커스터마이징 가능
> 
> 
> ☑️ GitHub Actions에 쉽게 통합 가능 (예: `flake8 .` 실패 시 PR 차단)
> 

---

### 5. 산출물 저장

- **출력 디렉토리**:
    - 프로젝트 루트 또는 `/app/` 내 모델 파일(`model.pt`, `model.pkl` 등)
    - `dist/` 디렉토리 내 Python 패키지 (`.whl`, `.tar.gz`) – `poetry build` 결과물
- **전송 대상**:
    - **GCP AI 서버**
        - GitHub Actions에서 `scp`를 통해 GCP VM 인스턴스로 모델 파일 또는 패키지 파일 전송
        - GCP 서버 내 지정 디렉토리(예: `/home/ubuntu/youtil-ai/`)에 저장
        - 이후 서버에서 직접 실행하거나 `deploy.sh` 등 배포 스크립트를 통해 FastAPI 서버 재시작

---

### 6. 스크립트

### 6.1. `feature/*` → `dev` : **단위 테스트 + 코드 품질 검사**

```yaml
# .github/workflows/feature-to-dev.yml

name: AI Feature → Dev Check

on:
  pull_request:
    branches: [ dev ]
    paths-ignore: ["README.md"]

jobs:
  ai-quality:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: 3.10

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Lint Check (flake8)
        run: flake8 .

      - name: Unit Test (pytest)
        run: pytest tests/unit --maxfail=1 --disable-warnings
```

---

### 6.2. `dev` or `hotfix/*` → `prod` : **통합 테스트 + 빌드 + GCP 서버 전송**

```yaml
# .github/workflows/dev-to-prod.yml

name: AI Dev/Hotfix → Prod Deploy

on:
  pull_request:
    branches: [ prod ]

jobs:
  ai-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: 3.10

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Integration Test
        run: pytest tests/integration --maxfail=1 --disable-warnings

      - name: Deploy Model/API to GCP
        uses: appleboy/scp-action@v0.1.4
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USERNAME }}
          key: ${{ secrets.GCP_SSH_KEY }}
          source: model.pt
          target: /home/ubuntu/youtil-ai/
```

> ☑️ 필요 시 source 경로를 dist/*.whl, api/, 또는 .env 등으로 변경 가능
> 
> 
> ☑️ `tests/unit`과 `tests/integration`은 프로젝트 구조에 맞게 조정 가능
> 
> ☑️ 서버에 배포된 파일은 `deploy.sh` 또는 `uvicorn` 실행 스크립트와 연동해 실행 가능
>