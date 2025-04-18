
## 🪧 구성 개요

### Main 서버

| 항목 | 설명 |
| --- | --- |
| 코드 저장소 | https://github.com/100-hours-a-week/1-team-YouTIL-fe |
| 서버 OS | Ubuntu |
| 서버 사양 | e2-medium (vCPU 2개, 메모리 4GB) |
| 환경 | Node.js 18+, npm |
| 프레임워크 | React or Next.js |
| 웹 서버 | Nginx (정적 파일 서빙) |
| 빌드 위치 | `/home/ubuntu/1-team-YouTIL-fe/` |
| 정적 배포 경로 | `/var/www/youtil-fe/` |

---

## ⚙️ 환경 설정

### 1. NVM & Node.js 설치

```
sudo apt update && sudo apt upgrade -y

curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

export NVM_DIR="$HOME/.nvm"
source "$NVM_DIR/nvm.sh"

nvm install 18
nvm use 18
nvm alias default 18

node -v
npm -v
```

---

### 2. GitHub 연동

```
sudo apt install -y git
git config --global user.name "wjdalsdk70"
git config --global user.email "dlwjdals7073@gmail.com"
git clone git@github.com:100-hours-a-week/1-team-YouTIL-fe.git
```

---

### 3. 웹 서버: Nginx 설치 및 설정

```
sudo apt install -y nginx
sudo ufw allow 'Nginx Full'
```

---

### 4. SSL 인증서 (HTTPS)

```
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d youtil.co.kr
```

---

### 5. React 앱 배포용 환경 (nginx.conf)

```
server {
    listen 80;
    server_name youtil.co.kr;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name youtil.co.kr;

    ssl_certificate /etc/letsencrypt/live/youtil.co.kr/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/youtil.co.kr/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    root /var/www/frontend;
    index index.html;

    location / {
        try_files $uri /index.html;
    }
}
```

---

## 🛠 배포 절차

### 1. 서버 접속

```
ssh ubuntu@<youtil-dev-ip>
```

---

### 2. Git 저장소 Pull

```
cd ~/youtil_fe
git pull origin main
```

---

### 3. 의존성 설치

```
npm install
# 또는 yarn install
```

---

### 4. 빌드 실행

React:
```
npm run build  # build/ 폴더 생성됨
```

Next.js (Static Export 방식):
```
npm run build && npm run export  # out/ 폴더 생성됨
```

---

### 5. 기존 정적 파일 백업 및 삭제

```
sudo mv /var/www/youtil-fe /var/www/youtil-fe-backup-$(date +%F-%H%M)
sudo mkdir -p /var/www/frontend
```

---

### 6. 빌드 결과 복사

React:
```
sudo cp -r build/* /var/www/youtil-fe/
```

Next.js:
```
sudo cp -r out/* /var/www/youtil-fe/
```

---

### 7. Nginx 설정 확인 및 reload

```
sudo nginx -t
sudo systemctl reload nginx
```

---

### 8. 최종 확인

브라우저에서 `https://youtil.co.kr` 접속  
→ 새 버전이 잘 뜨면 OK 🎉

---

## ✅ 배포 체크리스트

- [ ] Git 최신 버전 Pull 확인
- [ ] 의존성 설치 에러 확인
- [ ] 빌드 성공 여부 확인
- [ ] 기존 파일 백업 완료 - /var/www/youtil-fe
- [ ] Nginx 설정 및 포트 정상 동작 확인
- [ ] 페이지 정상 노출 확인

---

## ✈️ 배포 스크립트

### deploy.sh

```
#!/bin/bash
echo "[프론트엔드(Next.js) 배포 시작] $(date)"

if [ "$1" == "--rollback" ]; then
  if [ -f prev-deploy.txt ]; then
    echo "🔙 롤백 실행"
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

echo "2. 패키지 설치"
npm install || exit 1

echo "3. 빌드"
npm run build || exit 1

echo "4. 기존 Next.js 프로세스 종료"
pkill -f 'next start'

echo "5. 애플리케이션 실행"
nohup npm run start > ~/next-frontend.log 2>&1 &

if [ "$1" != "--rollback" ]; then
  git rev-parse HEAD > last-deploy.txt
  echo "6. 배포 커밋 기록 저장 완료"
fi

echo "7. 프론트엔드 배포 완료"
```

---

### 롤백 전략

```
# 기본 배포 명령어
./deploy.sh

# 롤백 명령어
./deploy.sh --rollback
```

---

## 🔧 향후 개선 제안

- GitHub Actions + S3 + Cloud CDN 기반 자동 배포
- 무중단 배포 전략 (Blue-Green, Canary 등)
- Docker + Nginx 기반 롤백 가능한 구조 도입
- Vercel, Netlify 등의 플랫폼으로 배포 자동화 고려
