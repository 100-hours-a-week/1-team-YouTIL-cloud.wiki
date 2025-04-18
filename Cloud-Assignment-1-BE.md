<h2>백엔드 배포</h2>
<h3>👀 스택</h3>
<p>GCP Compute Engine + Spring Boot + Gradle</p>
<h3>🪧 구성 개요</h3>

항목 | 설명
-- | --
코드 저장소 | https://github.com/100-hours-a-week/1-team-YouTIL-be
서버 OS | Ubuntu
서버 사양 | e2-medium (vCPU 2개, 메모리 4GB)
환경 | OpenJDK 17+, Gradle
프레임워크 | Spring Boot
애플리케이션 경로 | /home/ubuntu/1-team-YouTIL-be/
실행 파일 위치 | /home/ubuntu/youtil-be/build/libs/
실행 명령 | nohup java -jar *.jar &
기본 포트 | 8000


<blockquote>
<p>⏱ 소요 시간: 약 5~7분</p>
<p>⛔ <strong>다운타임</strong>: 평균 1분 (기존 프로세스 종료 후 재시작)</p>
</blockquote>
<h3>✈️ 배포 스크립트 예시</h3>
<p>📑<code>deploy.sh</code></p>
<pre><code class="language-bash">#!/bin/bash
echo &quot; [백엔드(Spring Boot) 배포 시작] $(date)&quot;

if [ &quot;$1&quot; == &quot;--rollback&quot; ]; then
  if [ -f prev-deploy.txt ]; then
    echo &quot; 롤백 실행&quot;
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

echo &quot;2. Gradle 빌드&quot;
./gradlew build || exit 1

echo &quot;3. 기존 프로세스 종료&quot;
pkill -f 'java'

echo &quot;4. 애플리케이션 실행&quot;
nohup java -jar build/libs/*.jar &gt; ~/youtil-be.log 2&gt;&amp;1 &amp;

if [ &quot;$1&quot; != &quot;--rollback&quot; ]; then
  git rev-parse HEAD &gt; last-deploy.txt
  echo &quot;5. 배포 커밋 기록 저장 완료&quot;
fi

echo &quot;7. 배포 완료&quot;
</code></pre>
<p>롤백 전략</p>
<pre><code class="language-bash"># 기본 배포 명령어
./deploy.sh

# 롤백 명령어
./deploy.sh --rollback
</code></pre>
<h3>✅ 배포 체크리스트</h3>
<ul>
<li>[ ]  Git 최신 코드 Pull 완료</li>
<li>[ ]  빌드 성공 여부 확인 (<code>build/libs/*.jar</code> 생성 확인)</li>
<li>[ ]  기존 실행 중인 프로세스 종료 및 포트 해제 확인</li>
<li>[ ]  애플리케이션 정상 실행 (<code>nohup</code>, 로그 확인)</li>
<li>[ ]  오류 로그 없는지 <code>youtil-be.log</code> 확인</li>
<li>[ ]  브라우저 접속 또는 curl 요청으로 응답 확인</li>
</ul>
<h3>⚠️ 유의사항</h3>
<ul>
<li><strong>다운타임 발생 가능</strong>: 실행 중인 앱 종료 후 재실행이므로 순간적인 서비스 중단 발생</li>
<li><strong>오타 등 수작업 위험</strong>: 명령어 직접 입력으로 인한 실수 가능성 높음</li>
<li><strong>버전 롤백 어려움</strong>: 이전 <code>.jar</code> 백업을 하지 않으면 복구 불가</li>
<li><strong>가시성 부족</strong>: 어떤 버전이 배포되었는지 명확히 남지 않음</li>
</ul>
<h3>🔧 향후 개선 제안</h3>
<ul>
<li>GitHub Actions를 통한 자동 빌드 및 배포 파이프라인 도입</li>
<li>Docker 도입으로 환경 구성 일관성 확보</li>
<li>GCP IAM 권한 분리 및 안전한 배포를 위한 접근 제어 설계</li>
<li>Blue-Green 배포 및 롤백 가능한 구조로 개선</li>
<li>CI/CD + ECR + EKS 연동을 통한 확장성 확보</li>
</ul>
<!-- notionvc: bf5479af-72de-4036-aed1-54f03ff17977 -->