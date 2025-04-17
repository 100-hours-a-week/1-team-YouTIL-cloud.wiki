<h2>프론트 배포</h2>
<h3>👀 스택</h3>
<p>GCP Compute Engine + Nginx</p>
<h3>🪧 구성 개요</h3>

항목 | 설명
-- | --
코드 저장소 | https://github.com/100-hours-a-week/1-team-YouTIL-fe
서버 OS | Ubuntu
서버 사양 | e2-medium (vCPU 2개, 메모리 4GB)
환경 | Node.js 18+, npm
프레임워크 | React or Next.js
웹 서버 | Nginx (정적 파일 서빙)
빌드 위치 | /home/ubuntu/1-team-YouTIL-fe/
정적 배포 경로 | /var/www/youtil-fe/


<h3>⚙️ 환경 설정</h3>
<h3>1. 우분투 서버 기본 설정</h3>
<pre><code class="language-bash"># 패키지 업데이트
sudo apt update &amp;&amp; sudo apt upgrade -y

# 필수 유틸리티 설치
sudo apt install -y curl git unzip nginx
</code></pre>
<pre><code class="language-bash">curl -o- &lt;https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh&gt; | bash

export NVM_DIR=&quot;$HOME/.nvm&quot;
source &quot;$NVM_DIR/nvm.sh&quot;
</code></pre>
<h3>2. NVM &amp; Node.js 설치</h3>
<pre><code class="language-bash">curl -o- &lt;https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh&gt; | bash

export NVM_DIR=&quot;$HOME/.nvm&quot;
source &quot;$NVM_DIR/nvm.sh&quot;

nvm install 18
nvm use 18
nvm alias default 18

node -v
npm -v
</code></pre>
<h3>3. GitHub 연동</h3>
<pre><code class="language-bash"># ssh-keygen 키 생성
ssh-keygen 

# 저장소 clone
git clone git@github.com:100-hours-a-week/1-team-YouTIL-fe.git
</code></pre>
<h3>4. 웹 서버: Nginx 설치 및 설정</h3>
<pre><code class="language-bash">sudo apt install -y nginx
sudo ufw allow 'Nginx Full'  # 방화벽 허용
</code></pre>
<h3>5. React 앱 배포용 환경 (정적 파일)</h3>
<pre><code class="language-bash">server {
    listen 80;
    server_name your-domain.com;

    root /var/www/frontend;
    index index.html;

    location / {
        try_files $uri /index.html;
    }
}
</code></pre>
<h3>6. SSL 인증서 (HTTPS)</h3>
<pre><code class="language-bash">sudo apt install certbot python3-certbot-nginx

# Let's Encrypt SSL 발급
sudo certbot --nginx -d your-domain.com
</code></pre>
<h3>🛠 배포 절차</h3>
<h3>1. 서버 접속</h3>
<pre><code class="language-bash">ssh ubuntu@your-server-ip
</code></pre>
<h3>2. Git 저장소 Pull</h3>
<pre><code class="language-bash">cd ~/youtil_fe
git pull origin main
</code></pre>
<hr>
<h3>3. 의존성 설치</h3>
<pre><code class="language-bash">npm install
# 또는 yarn install
</code></pre>
<hr>
<h3>4. 빌드 실행</h3>
<ul>
<li>React:</li>
</ul>
<pre><code class="language-bash">npm run build  # build/ 폴더 생성됨
</code></pre>
<ul>
<li>Next.js (Static Export 방식):</li>
</ul>
<pre><code class="language-bash">npm run build &amp;&amp; npm run export  # out/ 폴더 생성됨
</code></pre>
<hr>
<h3>5. 기존 정적 파일 백업 및 삭제</h3>
<pre><code class="language-bash">sudo mv /var/www/youtil-fe /var/www/youtil-fe-backup-$(date +%F-%H%M)
sudo mkdir -p /var/www/frontend
</code></pre>
<hr>
<h3>6. 빌드 결과 복사</h3>
<ul>
<li>React:</li>
</ul>
<pre><code class="language-bash">sudo cp -r build/* /var/www/youtil-fe/
</code></pre>
<ul>
<li>Next.js (Static Export):</li>
</ul>
<pre><code class="language-bash">sudo cp -r out/* /var/www/youtil-fe/
</code></pre>
<hr>
<h3>7. Nginx 설정 확인 및 reload</h3>
<pre><code class="language-bash">sudo nginx -t
sudo systemctl reload nginx
</code></pre>
<hr>
<h3>8. 최종 확인</h3>
<p>브라우저에서 <code>https://your-domain.com</code> 접속</p>
<p>→ 새 버전이 잘 뜨면 OK 🎉</p>
<h3>✅ 배포 체크리스트</h3>
<ul>
<li>[ ]  Git 최신 버전 Pull 확인</li>
<li>[ ]  의존성 설치 에러 확인</li>
<li>[ ]  빌드 성공 여부 확인</li>
<li>[ ]  기존 파일 백업 완료 - /var/www/youtil-fe</li>
<li>[ ]  Nginx 설정 및 포트 정상 동작 확인</li>
<li>[ ]  페이지 정상 노출 확인</li>
</ul>
<h3>✈️ 배포 스크립트 예시</h3>
<p>📑<code>deploy.sh</code></p>
<pre><code class="language-bash">#!/bin/bash
echo &quot;[프론트엔드(Next.js) 배포 시작] $(date)&quot;

if [ &quot;$1&quot; == &quot;--rollback&quot; ]; then
  if [ -f prev-deploy.txt ]; then
    echo &quot;🔙 롤백 실행&quot;
    git checkout $(cat prev-deploy.txt) || exit 1
  else
    echo &quot;❌ 롤백 실패: prev-deploy.txt 없음&quot;
    exit 1
  fi
else
  echo &quot;1. 최신 코드 Pull&quot;
  git pull origin main || exit 1

  if [ -f last-deploy.txt ]; then
    cp last-deploy.txt prev-deploy.txt
  fi
fi

echo &quot;2. 패키지 설치&quot;
npm install || exit 1

echo &quot;3. 빌드&quot;
npm run build || exit 1

echo &quot;4. 기존 Next.js 프로세스 종료&quot;
pkill -f 'next start'

echo &quot;5. 애플리케이션 실행&quot;
nohup npm run start &gt; ~/next-frontend.log 2&gt;&amp;1 &amp;

if [ &quot;$1&quot; != &quot;--rollback&quot; ]; then
  git rev-parse HEAD &gt; last-deploy.txt
  echo &quot;6. 배포 커밋 기록 저장 완료&quot;
fi

echo &quot;7. 프론트엔드 배포 완료&quot;
</code></pre>
<h3>⚠️ 유의사항</h3>
<ul>
<li>배포 시 다운타임 발생 가능성 존재</li>
<li>수동 작업 특성상 사람 실수에 취약</li>
<li>버전 관리 및 롤백 기능 부족</li>
</ul>
<h3>🔧 향후 개선 제안</h3>
<ul>
<li>GitHub Actions + S3 + Cloud CDN 기반 자동 배포</li>
<li>무중단 배포 전략 (Blue-Green, Canary 등)</li>
<li>Docker + Nginx 기반 롤백 가능한 구조 도입</li>
<li>Vercel, Netlify 등의 플랫폼으로 배포 자동화 고려</li>
</ul>
<!-- notionvc: 07e1e8f2-7ea1-460e-8acc-faa19d91dec7 -->