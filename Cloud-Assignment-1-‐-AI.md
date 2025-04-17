<h2>AI 배포</h2>
<h3>👀 스택</h3>
<p><strong>GCP Compute Engine 2대 + Cloud Storage</strong></p>
<h3>🪧 구성 개요</h3>
<ul>
<li><strong>학습 서버</strong></li>
</ul>

항목 | 설명
-- | --
코드 저장소 | https://github.com/100-hours-a-week/1-team-YouTIL-ai
서버 OS | Ubuntu
서버 사양 | a2-highgpu-1g(vCPU 12개, 코어 6개, 메모리 85GB)
환경 | OpenJDK 17+, Python 3.10+, Conda
주요 프레임워크 | PyTorch, FastAPI
주요 라이브러리 | llama-cpp-python, Transformers
애플리케이션 경로 | /home/ubuntu/1-team-YouTIL-ai/


<h3>⚙️ 환경 설정</h3>
<h3>1. 우분투 서버 기본 설정</h3>
<pre><code class="language-bash">sudo apt update &amp;&amp; sudo apt upgrade -y

sudo apt install -y curl git unzip build-essential htop
</code></pre>
<hr>
<h3>2. Conda 및 Python 환경 구성 &amp; PyTorch + HuggingFace + VLLM 설치</h3>
<pre><code class="language-bash"># Miniconda 설치
wget &lt;https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh&gt;
bash Miniconda3-latest-Linux-x86_64.sh

# conda 가상환경 생성
conda create -n youtil python=3.10 -y
conda activate youtil

# PyTorch (CUDA 11.8 이상)
pip install torch torchvision torchaudio --index-url &lt;https://download.pytorch.org/whl/cu118&gt;

# Hugging Face 관련
pip install transformers sentencepiece accelerate huggingface_hub

# VLLM (Inference 가속)
pip install vllm

# 기타
pip install fastapi uvicorn
</code></pre>
<p>☑️ nvcc --version으로 CUDA 확인</p>
<p>☑️ nvidia-smi로 GPU 상태 확인</p>
<hr>
<h3>3. GitHub 연동</h3>
<pre><code class="language-bash"># Git 설치 및 사용자 정보 설정
sudo apt install -y git
git config --global user.name &quot;yourname&quot;
git config --global user.email &quot;your-email@example.com&quot;

# 백엔드 저장소 clone
git clone git@github.com:100-hours-a-week/1-team-YouTIL-ai.git
</code></pre>
<blockquote>
<p>☑️ SSH 연동 시 ~/.ssh/id_rsa.pub 등록 필요</p>
<p>☑️ 퍼블릭 저장소는 HTTPS로도 clone 가능</p>
</blockquote>
<hr>
<h3>4. 방화벽 포트 열기 (포트 8000)</h3>
<pre><code class="language-bash"># UFW 방화벽이 설정된 경우 (Ubuntu 기본 방화벽 도구)
sudo ufw allow 8000/tcp
</code></pre>
<blockquote>
<p>☑️ GCP 콘솔에서도 VPC 네트워크 → 방화벽 규칙에서</p>
<p>포트 8000 인바운드 규칙을 허용해야 외부 접속 가능</p>
</blockquote>
<hr>
<h3>🛠 배포 절차</h3>
<h3>1. 서버 접속</h3>
<pre><code class="language-bash">ssh ubuntu@&lt;서버 IP&gt;
conda activate youtil
</code></pre>
<hr>
<h3>2. Git 저장소 Pull</h3>
<pre><code class="language-bash">cd ~/youtil-ai
git pull origin main
</code></pre>
<hr>
<h3>3. 실행 중인 API 종료 (필요시)</h3>
<pre><code class="language-bash">lsof -i :8000
kill -9 &lt;PID&gt;
</code></pre>
<hr>
<h3>4. FastAPI 재실행</h3>
<pre><code class="language-bash">nohup uvicorn inference:app --host 0.0.0.0 --port 8000 &gt; ~/youtil-api.log 2&gt;&amp;
</code></pre>
<hr>
<h3>5. 확인</h3>
<pre><code class="language-bash">curl &lt;http://localhost:8000/docs&gt;
# 또는 http://&lt;서버 IP&gt;:8000/docs
</code></pre>
<hr>
<h3>✅ 배포 체크리스트</h3>
<ul>
<li>[ ]  Cloud Storage 모델 최신화</li>
<li>[ ]  서버에 모델 최신화</li>
<li>[ ]  AI 서버 실행 상태</li>
</ul>
<h3>⚠️ 유의사항</h3>
<ul>
<li><strong>다운타임</strong> 발생: 기존 API 중단 후 재기동</li>
<li><strong>버전 관리 어려움</strong>: 로그나 배포 버전 히스토리 불분명</li>
<li><strong>복구 어려움</strong>: 롤백을 위한 아티팩트 관리 필요</li>
<li><strong>환경 오염 위험</strong>: 수동 환경 설정 실수로 의존성 충돌 가능</li>
</ul>
<h3>🔧 향후 개선 제안</h3>
<ul>
<li>GitHub Actions + FastAPI 테스트/배포 자동화</li>
<li><code>Dockerfile</code> 기반 환경 통일 → 컨테이너화 배포 (vllm도 포함)</li>
<li>GCP Cloud Logging + Alert → 디스코드/슬랙 연동</li>
<li>systemd 서비스 등록으로 안정적 재기동 구조 구성</li>
<li>VLLM 서버 → OpenAI compatible endpoint로 추론용 API 제공</li>
<li>ECR + GKE 배포 전환으로 확장성 확보 (멀티 모델 대응 등)</li>
</ul>
<!-- notionvc: d73f2ee0-3293-40b7-b544-dbbc5300264f -->