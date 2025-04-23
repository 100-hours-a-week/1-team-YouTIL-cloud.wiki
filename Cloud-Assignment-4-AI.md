### **1. Docker 기본 구성 정보**

항목 | 값 / 설명
-- | --
베이스 이미지 | python:3.10-slim or nvidia/cuda:11.8.0-cudnn8-runtime-ubuntu20.04 (GPU용)
워크 디렉토리 | /app
노출 포트 | 8000
실행 명령어 | CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
네트워크 | 기본 bridge, 또는 docker-compose 내 서비스 연동
의존 서비스 | 없음 (단독 추론 서버)
볼륨 마운트 | 모델 경로 (/app/model) 또는 외부 저장소
빌드 방식 | requirements.txt 기반 Python 패키지 설치

---

### **2. 환경 변수 예시**

변수명 | 설명
-- | --
MODEL_PATH | 모델 파일 경로 (./model/model.pt)
TOKENIZER_PATH | 토크나이저 경로
LOG_LEVEL | uvicorn 로그 레벨
GPU_ENABLED | GPU 사용 여부 (true / false)

```
MODEL_PATH=./model/model.pt
TOKENIZER_PATH=./tokenizer
GPU_ENABLED=true
```

---

### **3. Dockerfile**

```docker
FROM python:3.10-slim

WORKDIR /app

COPY . .

RUN pip install --upgrade pip && pip install -r requirements.txt

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

> 💡 GPU용으로는 nvidia/cuda:11.x 기반 이미지 사용 + --gpus all 옵션으로 실행 필요
>

---

### **4. CI/CD 파이프라인**
![aicicd](https://github.com/user-attachments/assets/dee84ec1-2fda-4882-a0a9-413e3b0c4eae)

---

### **5. GitHub Actions 스크립트**

```yaml
name: AI Server CI/CD

on:
  push:
    branches: [main]

env:
  IMAGE_TAG: ai-${{ github.sha }}
  REGION: asia-northeast3

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Auth to GCP
        uses: google-github-actions/auth@v1
        with:
          credentials_json: ${{ secrets.GCP_CREDENTIALS }}

      - name: Configure Docker for Artifact Registry
        run: |
          gcloud auth configure-docker asia-northeast3-docker.pkg.dev

      - name: Build and Push Docker Image
        run: |
          docker build -t asia-northeast3-docker.pkg.dev/${{ secrets.GCP_PROJECT }}/ai/ai-server:$IMAGE_TAG .
          docker push asia-northeast3-docker.pkg.dev/${{ secrets.GCP_PROJECT }}/ai/ai-server:$IMAGE_TAG

      - name: SSH into GCP and Deploy
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.GCP_VM_IP }}
          username: ${{ secrets.GCP_VM_USER }}
          key: ${{ secrets.GCP_SSH_KEY }}
          script: |
            docker pull asia-northeast3-docker.pkg.dev/${{ secrets.GCP_PROJECT }}/ai/ai-server:$IMAGE_TAG
            docker stop ai-server || true
            docker rm ai-server || true
            docker run -d --gpus all \
              --name ai-server \
              -p 8000:8000 \
              -e MODEL_PATH=/app/model/model.pt \
              asia-northeast3-docker.pkg.dev/${{ secrets.GCP_PROJECT }}/ai/ai-server:$IMAGE_TAG

```