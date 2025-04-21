### 1. 개요

항목 | 내용
-- | --
빌드 산출물 | app.jar (Spring Boot 실행 파일)
배포 대상 서버 | GCP CPU 인스턴스
배포 경로 | /home/ubuntu/youtil-be-deploy
백업 파일 | app-<timestamp>.jar
실행 명령 | nohup java -jar app.jar > app.log 2>&1 &
헬스체크 URL | http://localhost:8080/actuator/health (status: "UP")

---

### 2. 배포 스크립트 실행

1. 전송된 `.jar`파일을 `/home/ubuntu/youtil-be-deploy` 디렉토리에 초치
2. 기존 Java 프로세스 종료 (`pkill -f 'java -jar'`)
3. 결정 파일을 timestamp로 백업:
    
    ```bash
    cp app.jar app-$(date +%Y%m%d%H%M).jar
    ```
    
4. `start.sh`를 실행해 새 버전을 nohup으로 시작
    
    ```bash
    nohup java -jar app.jar > app.log 2>&1 &
    ```
    
5. 배포 시점 기록:
    
    ```bash
    echo "[`date '+%F %T'`] ✅ 백엔드 배포 완료" >> /var/log/deploy.log
    ```
    

---

### 3. 배포 후 헬스 체크

- 다음 명령을 통해 서비스 정상 여부를 확인한다:
    
    ```bash
    curl -f http://localhost:8080/api/docs
    ```
    
- 응답 코드가 `200 OK`일 경우 배포 성공으로 간주
- 실패 시, 자동 롤백과 디스코드 알림 전송

---

### 4. 롤백 전략

### 4.1 자동 백업 ( 배포 전 )

- `.jar`파일을 timestamp기본으로 백업:
    
    ```bash
    cp app.jar app-$(date +%Y%m%d%H%M).jar
    ```
    

### 4.2 롤백 실행 방법

- 이전 백업된 `.jar`파일을 복원하고, `start.sh`를 다시 실행:
    
    ```bash
    cp app-<timestamp>.jar app.jar
    bash start.sh
    ```
    

### 5. 배포 스크립트(`start.sh`)

```bash
#!/bin/bash

APP_DIR="/home/ubuntu/youtil-be-deploy"
JAR_FILE="$APP_DIR/app.jar"
BACKUP_FILE="$APP_DIR/app-$(date +%Y%m%d-%H%M).jar"
LOG_FILE="/var/log/deploy.log"

echo "[INFO] 기존 .jar 백업: $BACKUP_FILE"
cp "$JAR_FILE" "$BACKUP_FILE"

echo "[INFO] 기존 Java 프로세스 종료"
pkill -f "java -jar"

echo "[INFO] 새 .jar 실행 시작"
nohup java -jar "$JAR_FILE" > "$APP_DIR/app.log" 2>&1 &

echo "[`date '+%F %T'`] ✅ 백엔드 배포 완료" >> "$LOG_FILE"
```

### 6. 롤백 스크립트(`rollback.sh`)

```bash
#!/bin/bash

APP_DIR="/home/ubuntu/youtil-be-deploy"
LOG_FILE="/var/log/deploy.log"

ROLLBACK_TIMESTAMP=$1
if [ -z "$ROLLBACK_TIMESTAMP" ]; then
  echo "[ERROR] 롤백 타임스탬프를 입력하세요. 예: bash rollback.sh 20250421-1530"
  exit 1
fi

BACKUP_FILE="$APP_DIR/app-${ROLLBACK_TIMESTAMP}.jar"

if [ ! -f "$BACKUP_FILE" ]; then
  echo "[ERROR] 백업 파일이 존재하지 않습니다: $BACKUP_FILE" | tee -a "$LOG_FILE"
  exit 1
fi

echo "[INFO] 롤백 실행 중: $BACKUP_FILE → app.jar"
cp "$BACKUP_FILE" "$APP_DIR/app.jar"

echo "[INFO] 기존 Java 프로세스 종료"
pkill -f "java -jar"

echo "[INFO] 롤백 버전 실행"
nohup java -jar "$APP_DIR/app.jar" > "$APP_DIR/app.log" 2>&1 &

echo "[`date '+%F %T'`] ⚠️ 백엔드 롤백 수행됨 → $BACKUP_FILE 복원" >> "$LOG_FILE"
```

### 7. Github Actions CD(`backend-cd.yml`)

```yaml
name: Backend CD (with rollback)

on:
  push:
    branches:
      - dev

jobs:
  deploy-backend:
    runs-on: ubuntu-latest
    name: Deploy Backend

    steps:
      - name: Checkout repository
        uses: actions/checkout@v3

      - name: Set up JDK
        uses: actions/setup-java@v3
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Build with Gradle
        run: ./gradlew clean build

      - name: Upload JAR via SCP
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          source: "build/libs/*.jar"
          target: "/home/ubuntu/youtil-be-deploy"

      - name: Run start.sh remotely
        id: deploy
        uses: appleboy/ssh-action@v0.1.10
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          script: bash /home/ubuntu/youtil-be-deploy/start.sh

      - name: Health check
        id: healthcheck
        run: curl -f http://api.youtil.co.kr/actuator/health

      - name: Rollback if healthcheck fails
        if: failure() && steps.healthcheck.outcome == 'failure'
        uses: appleboy/ssh-action@v0.1.10
        with:
          host: ${{ secrets.GCP_HOST }}
          username: ${{ secrets.GCP_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          script: |
            echo "[ROLLBACK] Healthcheck failed. Rolling back..."
            LATEST=$(ls -1t /home/ubuntu/youtil-be-deploy/app-*.jar | head -n 1)
            TIMESTAMP=$(basename $LATEST | sed 's/app-\(.*\)\.jar/\1/')
            bash /home/ubuntu/youtil-be-deploy/rollback.sh $TIMESTAMP
```