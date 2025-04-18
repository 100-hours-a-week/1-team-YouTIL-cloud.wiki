
## 🪧 구성 개요

### Main 서버

| 항목 | 설명 |
| --- | --- |
| 코드 저장소 | https://github.com/100-hours-a-week/1-team-YouTIL-be |
| 서버 OS | Ubuntu |
| 서버 사양 | e2-medium (vCPU 2개, 메모리 4GB) |
| 환경 | OpenJDK 17+, Gradle |
| 프레임워크 | Spring Boot |
| 애플리케이션 경로 | `/home/ubuntu/1-team-YouTIL-be/` |
| 실행 파일 위치 | `/home/ubuntu/youtil-be/build/libs/` |
| 실행 명령 | `nohup java -jar *.jar &` |
| 기본 포트 | 8000 |

---

## ⚙️ 환경 설정

### 1. 우분투 서버 기본 설정

```
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl git unzip default-jdk
```

> ☑️ Java는 OpenJDK 17 이상 필요  
> ☑️ 서버 재부팅 후 `java -version`으로 설치 확인

---

### 2. Gradle 설치 (Wrapper 방식 권장)

```
# gradlew 사용 권장. 수동 설치 시:
sudo apt install -y gradle
gradle -v
```

---

### 3. GitHub 연동

```
sudo apt install -y git
git config --global user.name "wjdalsdk70"
git config --global user.email "dlwjdals7073@gmail.com"
git clone git@github.com:100-hours-a-week/1-team-YouTIL-be.git
```

> ☑️ SSH 연동 시 `~/.ssh/id_rsa.pub` 등록 필요  
> ☑️ 퍼블릭 저장소는 HTTPS로도 clone 가능

---

### 4. 방화벽 포트 열기 (포트 8000)

```
sudo ufw allow 8000/tcp
```

> ☑️ GCP 콘솔에서도 VPC 네트워크 → 방화벽 규칙에서 포트 8000 인바운드 허용 필요

---

### 5. 백엔드 실행 경로 준비

```
cd ~/1-team-YouTIL-be
# 실행 파일은 build/libs/*.jar 로 생성됨
```

---

### 6. Spring Boot 실행

```
./gradlew build
cd build/libs
nohup java -jar *.jar > ~/youtil-be.log 2>&1 &
```

> ☑️ 실행 후 로그 확인: `tail -f ~/youtil-be.log`  
> ☑️ 접속 테스트: `curl http://localhost:8000/docs`

---

## 🛠 배포 절차

### 1. 서버 접속

```
ssh ubuntu@<youtil-dev-ip>
```

---

### 2. Git 저장소 Pull

```
cd ~/youtil_be
git pull origin main
```

---

### 3. Gradle 빌드

```
./gradlew clean build
```

---

### 4. 기존 프로세스 종료

```
lsof -i :8000
kill -9 <PID>
```

---

### 5. 애플리케이션 실행

```
cd build/libs
nohup java -jar *.jar > ~/youtil.log 2>&1 &
```

---

### 6. 확인

```
curl http://localhost:8000/docs
# 또는 브라우저에서 http://<서버 IP>:8000 접속
```

---

## ✈️ 배포 스크립트

### deploy.sh

```
#!/bin/bash
echo " [백엔드(Spring Boot) 배포 시작] $(date)"

if [ "$1" == "--rollback" ]; then
  if [ -f prev-deploy.txt ]; then
    echo " 롤백 실행"
    git checkout $(cat prev-deploy.txt) || exit 1
  else
    echo "❌ 롤백 실패: prev-deploy.txt 없음"
    exit 1
  fi
else
  echo "1. 최신 코드 Pull"
  git pull origin main || exit 1

  if [ -f last-deploy.txt ]; then
    cp last-deploy.txt prev-deploy.txt
  fi
fi

echo "2. Gradle 빌드"
./gradlew build || exit 1

echo "3. 기존 프로세스 종료"
pkill -f 'java'

echo "4. 애플리케이션 실행"
nohup java -jar build/libs/*.jar > ~/youtil-be.log 2>&1 &

if [ "$1" != "--rollback" ]; then
  git rev-parse HEAD > last-deploy.txt
  echo "5. 배포 커밋 기록 저장 완료"
fi

echo "7. 배포 완료"
```

---

### 롤백 전략

```
# 기본 배포
./deploy.sh

# 롤백
./deploy.sh --rollback
```

---

## ✅ 배포 체크리스트

- [ ] Git 최신 코드 Pull 완료
- [ ] 빌드 성공 여부 확인 (`build/libs/*.jar` 생성 확인)
- [ ] 기존 실행 중인 프로세스 종료 및 포트 해제 확인
- [ ] 애플리케이션 정상 실행 (`nohup`, 로그 확인)
- [ ] 오류 로그 없는지 `youtil-be.log` 확인
- [ ] 브라우저 접속 또는 curl 요청으로 응답 확인

---

## 🔧 향후 개선 제안

- GitHub Actions를 통한 자동 빌드 및 배포 파이프라인 도입
- Docker 도입으로 환경 구성 일관성 확보
- GCP IAM 권한 분리 및 안전한 배포를 위한 접근 제어 설계
- Blue-Green 배포 및 롤백 가능한 구조로 개선
- CI/CD + ECR + EKS 연동을 통한 확장성 확보