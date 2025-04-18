
## 🪧 구성 개요

### AI 서버

| 항목 | 설명 |
| --- | --- |
| 코드 저장소 | https://github.com/100-hours-a-week/1-team-YouTIL-ai |
| 서버 OS | Ubuntu |
| 서버 사양 | g2-standard-8 (vCPU 8개, 코어 4개, 메모리 32GB) |
| 환경 | OpenJDK 17+, Python 3.10+, Conda |
| 주요 프레임워크 | PyTorch, VLLM, FastAPI |
| 주요 라이브러리 | llama-cpp-python, Transformers |
| 애플리케이션 경로 | `/home/ubuntu/1-team-YouTIL-ai/` |

---

## ⚙️ 환경 설정

### 1. 우분투 서버 기본 설정

\`\`\`bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl git unzip build-essential htop
\`\`\`

---

### 2. Conda 및 Python 환경 구성 & PyTorch + HuggingFace + VLLM 설치

\`\`\`bash
# Miniconda 설치
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh

# conda 가상환경 생성
conda create -n youtil python=3.10 -y
conda activate youtil

# PyTorch (CUDA 11.8 이상)
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118

# Hugging Face 관련
pip install transformers sentencepiece accelerate huggingface_hub

# VLLM (Inference 가속)
pip install vllm

# 기타
pip install fastapi uvicorn
\`\`\`

- ☑️ `nvcc --version`으로 CUDA 확인  
- ☑️ `nvidia-smi`로 GPU 상태 확인

---

### 3. GitHub 연동

\`\`\`bash
# Git 설치 및 사용자 정보 설정
sudo apt install -y git
git config --global user.name "wjdalsdk70"
git config --global user.email "dlwjdals7073@gmail.com"

# 저장소 clone
git clone git@github.com:100-hours-a-week/1-team-YouTIL-ai.git
\`\`\`

> ☑️ SSH 연동 시 `~/.ssh/id_rsa.pub` 등록 필요  
> ☑️ 퍼블릭 저장소는 HTTPS로도 clone 가능

---

### 4. 방화벽 포트 열기 (포트 8000)

\`\`\`bash
# UFW 방화벽이 설정된 경우
sudo ufw allow 8000/tcp
\`\`\`

> ☑️ GCP 콘솔에서도 VPC 네트워크 → 방화벽 규칙에서 포트 8000 인바운드 규칙을 허용해야 외부 접속 가능

---

## 🛠 배포 절차

### 1. 서버 접속

\`\`\`bash
ssh ubuntu@<youtil-dev-ip>
conda activate youtil
\`\`\`

---

### 2. Git 저장소 Pull

\`\`\`bash
cd ~/youtil-ai
git pull origin main
\`\`\`

---

### 3. 실행 중인 API 종료 (필요 시)

\`\`\`bash
lsof -i :8000
kill -9 <PID>
\`\`\`

---

### 4. FastAPI 재실행

\`\`\`bash
nohup uvicorn inference:app --host 0.0.0.0 --port 8000 > ~/youtil-api.log 2>&1 &
\`\`\`

---

### 5. 확인

\`\`\`bash
curl http://<youtil-dev-ip>:8000/docs
\`\`\`

---

## ✈️ 배포 스크립트

### deploy.sh

\`\`\`bash
#!/bin/bash

echo "[AI 서버(FastAPI) 배포 시작] $(date)"

# 1. conda 환경 활성화
echo "1. conda 환경 활성화"
source ~/anaconda3/etc/profile.d/conda.sh
conda activate youtil || { echo "conda 환경 활성화 실패"; exit 1; }

# 2. 코드 디렉토리 이동
echo "2. 코드 디렉토리 이동"
cd ~/youtil-ai || { echo "디렉토리 없음"; exit 1; }

# 3. 롤백 여부 판단
echo "3. 롤백 여부 확인"
if [ "$1" == "--rollback" ]; then
  if [ -f prev-deploy.txt ]; then
    echo "3-1. 롤백 실행"
    git checkout $(cat prev-deploy.txt) || { echo "롤백 실패"; exit 1; }
  else
    echo "3-1. 롤백 실패: prev-deploy.txt 없음"
    exit 1
  fi
else
  echo "3-2. 최신 코드 Pull"
  git pull origin main || { echo "git pull 실패"; exit 1; }

  echo "3-3. 이전 커밋 정보 백업"
  if [ -f last-deploy.txt ]; then
    cp last-deploy.txt prev-deploy.txt
  fi
fi

# 4. 실행 중인 FastAPI 프로세스 종료
echo "4. 실행 중인 프로세스 종료"
PID=$(lsof -ti :8000)
if [ -n "$PID" ]; then
  kill -9 $PID
  echo "기존 프로세스 종료 (PID: $PID)"
else
  echo "실행 중인 프로세스 없음"
fi

# 5. FastAPI 서버 재실행
echo "5. FastAPI 서버 재실행"
nohup uvicorn inference:app --host 0.0.0.0 --port 8000 > ~/youtil-api.log 2>&1 &
echo "서버 재시작 완료"

# 6. 배포 커밋 기록
if [ "$1" != "--rollback" ]; then
  echo "6. 배포 커밋 해시 저장"
  git rev-parse HEAD > last-deploy.txt
fi

# 7. 상태 확인
echo "7. FastAPI 상태 확인"
sleep 2
curl -s http://localhost:8000/docs > /dev/null && echo "정상 실행 확인 완료" || echo "FastAPI 실행 확인 실패"

echo "[배포 완료]"
\`\`\`

---

### 롤백 전략

\`\`\`bash
# 기본 배포 명령어
./deploy.sh

# 롤백 명령어
./deploy.sh --rollback
\`\`\`

---

## ✅ 배포 체크리스트

- [ ] Cloud Storage 모델 최신화
- [ ] 서버에 모델 최신화
- [ ] AI 서버 실행 상태

---

## 🔧 향후 개선 제안

- GitHub Actions + FastAPI 테스트/배포 자동화
- Dockerfile 기반 환경 통일 → 컨테이너화 배포 (vllm도 포함)
- GCP Cloud Logging + Alert → 디스코드/슬랙 연동
- systemd 서비스 등록으로 안정적 재기동 구조 구성
- VLLM 서버 → OpenAI compatible endpoint로 추론용 API 제공
- ECR + GKE 배포 전환으로 확장성 확보 (멀티 모델 대응 등)
