### **1. 개요**

| 항목 | 내용 |
| --- | --- |
| **빌드 산출물** | `out/` (Next.js 정적 파일) |
| **배포 대상 서버** | GCP CPU 인스턴스 |
| **배포 경로** | `/var/www/youtil-fe` |
| **백업 경로** | `/var/www/youtil-fe-backup-<timestamp>` |
| **헬스체크 URL** | [`https://youtil.co.kr/`](https://youtil.co.kr/) |
| **웹서버** | Nginx (`nginx -s reload` 사용) |

---

### **2. 배포 스크립트 실행**

1. 전송된 `out/` 디렉토리의 내용을 `/var/www/youtil-fe`로 복사
2. 기존 정적 파일은 백업 디렉토리(`/var/www/youtil-fe-backup-$(timestamp)`)로 복사
    - 백업 디렉토리가 없으면 자동 생성
3. Nginx 설정 문법 검증:

```bash
nginx -t
```

1. 설정이 정상일 경우 무중단 재시작:

```bash
nginx -s reload
```

1. 배포 로그 출력 및 시점 기록

```bash
echo "[`date '+%F %T'`] ✅ 프론트엔드 배포 완료" >> /var/log/deploy.log
```

---

### **3. 배포 후 헬스체크**

- 아래 명령을 통해 서비스 정상 동작 여부를 확인한다:

```bash
curl -f https://youtil.co.kr
```

- 응답 코드가 `200 OK`일 경우 배포 성공으로 간주
- 실패 시, 자동 롤백과 디스코드 알림 전송

---

### **4. 롤백 전략**

### **4.1 자동 백업 (배포 전)**

- 배포 전에 현재 정적 파일을 자동 백업한다:

```swift
/var/www/youtil-fe → /var/www/youtil-fe-backup-$(timestamp)
```

- 백업 디렉토리 예시: `/var/www/youtil-fe-backup-20250421-1530`

### **4.2 롤백 실행 방법**

- 이전 백업된 빌드 파일을 복원하고, `start.sh`를 다시 실행:

```bash
rm -rf /var/www/youtil-fe
cp -r /var/www/youtil-fe-backup-<timestamp> /var/www/youtil-fe
nginx -s reload
```

### **5. 배포 스크립트 (`start.sh`)**

```bash
#!/bin/bash

TARGET_DIR="/var/www/youtil-fe"
BACKUP_DIR="/var/www/youtil-fe-backup-$(date +%Y%m%d-%H%M)"
LOG_FILE="/var/log/deploy.log"

echo "[INFO] 백업 디렉토리 생성: $BACKUP_DIR"
mkdir -p "$BACKUP_DIR"
cp -r "$TARGET_DIR"/* "$BACKUP_DIR"

echo "[INFO] 새 정적 파일 덮어쓰기"
cp -r ./out/* "$TARGET_DIR"

nginx -t
if [ $? -ne 0 ]; then
  echo "[ERROR] Nginx 설정 오류 - 배포 중단" | tee -a "$LOG_FILE"
  exit 1
fi

nginx -s reload

echo "[`date '+%F %T'`] ✅ 프론트엔드 배포 완료" >> "$LOG_FILE"
```

---

### **6. 롤백 스크립트 (`rollback.sh`)**

```bash
#!/bin/bash

ROLLBACK_TIMESTAMP=$1
TARGET_DIR="/var/www/youtil-fe"
BACKUP_DIR="/var/www/youtil-fe-backup-${ROLLBACK_TIMESTAMP}"
LOG_FILE="/var/log/deploy.log"

if [ ! -d "$BACKUP_DIR" ]; then
  echo "[ERROR] 백업 디렉토리 없음: $BACKUP_DIR" | tee -a "$LOG_FILE"
  exit 1
fi

echo "[INFO] 롤백 진행 중: $BACKUP_DIR → $TARGET_DIR"
rm -rf "$TARGET_DIR"
cp -r "$BACKUP_DIR" "$TARGET_DIR"

nginx -t
if [ $? -ne 0 ]; then
  echo "[ERROR] Nginx 설정 오류 - 롤백 중단" | tee -a "$LOG_FILE"
  exit 1
fi

nginx -s reload

echo "[`date '+%F %T'`] ⚠️ 롤백 수행됨 → $BACKUP_DIR 복원" >> "$LOG_FILE"
```
---

### 7. GitHub Actions CD(`frontend-cd.yml`)

```YAML
name: Frontend CD

on:
  push:
    branches:
      - dev

jobs:
  deploy:
    name: Deploy Frontend to GCP
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v3

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm install

      - name: Build frontend
        run: |
          npm run build
          npm run export

      - name: Upload build files via SCP
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          source: "out/*"
          target: "/home/ubuntu/youtil-fe-deploy/out"
          strip_components: 1

      - name: Execute remote deploy script
        id: deploy
        uses: appleboy/ssh-action@v0.1.10
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          script: |
            bash /home/ubuntu/youtil-fe-deploy/start.sh

      - name: Health check
        id: healthcheck
        run: |
          curl -f https://youtil.co.kr

      - name: Auto rollback if healthcheck fails
        if: failure() && steps.healthcheck.outcome == 'failure'
        uses: appleboy/ssh-action@v0.1.10
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          script: |
            echo "[ROLLBACK] Healthcheck failed. Attempting rollback..."
            LATEST_BACKUP=$(ls -td /var/www/youtil-fe-backup-* | head -n1)
            TIMESTAMP=$(basename $LATEST_BACKUP | cut -d'-' -f5,6)
            bash /home/ubuntu/youtil-fe-deploy/rollback.sh $TIMESTAMP
```