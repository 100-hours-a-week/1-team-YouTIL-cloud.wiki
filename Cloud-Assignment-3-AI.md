### 1. 개요

| 항목 | 내용 |
| --- | --- |
| **빌드 산출물** | `out/` (Next.js 정적 파일) |
| **배포 대상 서버** | GCP CPU 인스턴스 |
| **배포 경로** | `/var/www/youtil-fe` |
| **백업 경로** | `/var/www/youtil-fe-backup-<timestamp>` |
| **웹서버** | Nginx (`nginx -s reload`) |
| **헬스체크 URL** | [`https://youtil.co.kr/`](https://youtil.co.kr/) |

---

### 2. 배포 스크립트 실행

1. 전송된 `.whl` 파일을 `/home/ubuntu/youtil-ai` 디렉토리에 초치
2. 결정 파일 백업:
    
    ```bash
    mkdir -p backup-$(date +%Y%m%d%H%M)
    cp *.whl backup-$(date +%Y%m%d%H%M)/
    ```
    
3. 기존 uvicorn 프로세스 종료:
    
    ```bash
    pkill -f "uvicorn"
    ```
    
4. `.whl` 파일 새로 설치:
    
    ```bash
    pip install --force-reinstall *.whl
    ```
    
5. 시작 스크립트(`start.sh`)를 실행:
    
    ```basic
    nohup uvicorn app.main:app --host 0.0.0.0 --port 8000 > ai.log 2>&1 &
    ```
    
6. 배포 시점 기록:
    
    ```bash
    echo "[`date '+%F %T'`] ✅ AI 서버 배포 완료" >> /var/log/deploy.log
    ```
    

---

### 3. 배포 후 헬스 체크

- 다음 명령을 통해 FastAPI 서버의 정산 동작 여부를 확인한다:
    
    ```bash
    curl -f http://localhost:8000/docs
    ```
    
- 응답 코드가 `200 OK`이면 성공으로 간주

> 이후 /health과 같은 헤르스체크 전의 구성도 권장한다.
> 

---

### 4. 롤백 전략

### 4.1 자동 백업 ( 배포 전 )

- `.whl`가 전송되기 전에 backup-가 자동 생성되어 백업 진행:
    
    ```bash
    mkdir -p backup-$(date +%Y%m%d%H%M)
    cp *.whl backup-$(date +%Y%m%d%H%M)/
    ```
    

### 4.2 롤백 실행 방법

- 이전 백업된 `.whl` 파일을 설치한 후 `start.sh`를 다시 실행:
    
    ```bash
    pip install --force-reinstall backup-<timestamp>/*.whl
    bash start.sh
    ```
    

---

### 5. 배포 스크립트(`start.sh`)

```bash
#!/bin/bash

APP_DIR="/home/ubuntu/youtil-ai"
WHL_FILE=$(ls $APP_DIR/*.whl | head -n 1)
TIMESTAMP=$(date +%Y%m%d-%H%M)
BACKUP_DIR="$APP_DIR/backup-$TIMESTAMP"
LOG_FILE="/var/log/deploy.log"

echo "[INFO] 백업 디렉토리 생성: $BACKUP_DIR"
mkdir -p "$BACKUP_DIR"
cp "$WHL_FILE" "$BACKUP_DIR/"

echo "[INFO] 기존 Uvicorn 프로세스 종료"
pkill -f "uvicorn"

echo "[INFO] .whl 설치 시작: $WHL_FILE"
pip install --force-reinstall "$WHL_FILE"

echo "[INFO] Uvicorn 실행"
nohup uvicorn app.main:app --host 0.0.0.0 --port 8000 > "$APP_DIR/ai.log" 2>&1 &

echo "[`date '+%F %T'`] ✅ AI 서버 배포 완료" >> "$LOG_FILE"
```

---

### 6. 롤백 스크립트(`rollback.sh`)

```bash
#!/bin/bash

APP_DIR="/home/ubuntu/youtil-ai"
ROLLBACK_TIMESTAMP=$1
BACKUP_DIR="$APP_DIR/backup-$ROLLBACK_TIMESTAMP"
LOG_FILE="/var/log/deploy.log"

if [ -z "$ROLLBACK_TIMESTAMP" ]; then
  echo "[ERROR] 롤백 타임스탬프를 입력하세요. 예: bash rollback.sh 20250421-1530"
  exit 1
fi

WHL_FILE=$(ls $BACKUP_DIR/*.whl 2>/dev/null)

if [ ! -f "$WHL_FILE" ]; then
  echo "[ERROR] 백업된 .whl 파일이 존재하지 않습니다: $BACKUP_DIR" | tee -a "$LOG_FILE"
  exit 1
fi

echo "[INFO] 롤백 대상 .whl 설치: $WHL_FILE"
pip install --force-reinstall "$WHL_FILE"

echo "[INFO] 기존 Uvicorn 프로세스 종료"
pkill -f "uvicorn"

echo "[INFO] 롤백 버전 실행"
nohup uvicorn app.main:app --host 0.0.0.0 --port 8000 > "$APP_DIR/ai.log" 2>&1 &

echo "[`date '+%F %T'`] ⚠️ AI 서버 롤백 수행됨 → $WHL_FILE 복원" >> "$LOG_FILE"
```

### 7. Github Actions CD(`ai-cd.yml`)

```yaml
name: AI CD (with rollback)

on:
  push:
    branches:
      - dev

jobs:
  deploy-ai:
    runs-on: ubuntu-latest
    name: Deploy AI Server

    steps:
      - name: Checkout repository
        uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'

      - name: Install Poetry
        run: curl -sSL https://install.python-poetry.org | python3 -

      - name: Build Wheel
        run: poetry build

      - name: Upload Wheel via SCP
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.GCP_GPU_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          source: "dist/*.whl"
          target: "/home/ubuntu/youtil-ai"

      - name: Run start.sh remotely
        id: deploy
        uses: appleboy/ssh-action@v0.1.10
        with:
          host: ${{ secrets.GCP_GPU_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          script: bash /home/ubuntu/youtil-ai/start.sh

      - name: Health check
        id: healthcheck
        run: curl -f http://ai.youtil.co.kr/health

      - name: Rollback if healthcheck fails
        if: failure() && steps.healthcheck.outcome == 'failure'
        uses: appleboy/ssh-action@v0.1.10
        with:
          host: ${{ secrets.GCP_GPU_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          script: |
            echo "[ROLLBACK] AI 서버 헬스체크 실패. 롤백 중..."
            LATEST=$(ls -td /home/ubuntu/youtil-ai/backup-* | head -n1)
            TIMESTAMP=$(basename $LATEST | cut -d'-' -f2)
            bash /home/ubuntu/youtil-ai/rollback.sh $TIMESTAMP
```