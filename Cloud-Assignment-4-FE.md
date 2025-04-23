### **1. Docker 기본 구성 정보**

항목 | 값 / 설명
-- | --
베이스 이미지 | node:18-alpine
워크 디렉토리 | /app
노출 포트 | 3000
실행 명령어 | CMD ["yarn", "start"]
네트워크 | bridge (기본 Docker 네트워크)
의존 서비스 | backend (API 요청 시)
볼륨 마운트 | 없음 (이미지 내 정적 리소스 포함)
빌드 방식 | Dockerfile 내부에서 yarn build 실행 (멀티스테이지 가능)

---

### **2. 환경 변수 예시**

변수명 | 설명
-- | --
PORT | 실행 포트 (3000)
API_BASE_URL | 백엔드 API 경로
NODE_ENV | production 또는 development

```
PORT=3000
API_BASE_URL=https://prod-api.youtil.co.kr
NODE_ENV=prod or dev
```

---

### 3. Dockerfile

```bash
FROM node:18-alpine

# 작업 디렉토리 설정
WORKDIR /app

# 코드 복사
COPY . .

# 의존성 설치 및 빌드
RUN yarn install && yarn build

# 포트 오픈
EXPOSE 3000

# 서버 실행
CMD ["yarn", "start"]
```

---

### 4. CI/CD 파이프라인

![fecicd](https://github.com/user-attachments/assets/b257fcb8-7683-4006-91a9-120b56130f94)

---

### 5. GitHub Actions 스크립트

```bash
name: Frontend CI/CD

on:
  push:
    branches: [main]

env:
  AWS_REGION: ap-northeast-2
  IMAGE_TAG: frontend-${{ github.sha }}

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source
        uses: actions/checkout@v3

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Get parameters from SSM
        id: ssm
        run: |
          ECR_URI=$(aws ssm get-parameter --name "/deploy/frontend/ecr_uri" --with-decryption --query "Parameter.Value" --output text)
          APP_NAME=$(aws ssm get-parameter --name "/deploy/frontend/app_name" --with-decryption --query "Parameter.Value" --output text)
          DEPLOY_GROUP=$(aws ssm get-parameter --name "/deploy/frontend/deploy_group" --with-decryption --query "Parameter.Value" --output text)
          echo "ECR_URI=${ECR_URI}" >> $GITHUB_ENV
          echo "APP_NAME=${APP_NAME}" >> $GITHUB_ENV
          echo "DEPLOY_GROUP=${DEPLOY_GROUP}" >> $GITHUB_ENV

      - name: Log in to ECR
        uses: aws-actions/amazon-ecr-login@v1

      - name: Build and Push Docker Image
        run: |
          docker build -t $ECR_URI:$IMAGE_TAG .
          docker push $ECR_URI:$IMAGE_TAG

      - name: Create CodeDeploy AppSpec Bundle
        run: |
          mkdir -p codedeploy
          cat <<EOF > codedeploy/appspec.yml
          version: 0.0
          os: Linux
          files:
            - source: /
              destination: /home/ec2-user/app/frontend
          hooks:
            AfterInstall:
              - location: scripts/deploy.sh
                timeout: 300
                runas: ec2-user
          EOF
          zip -r frontend-deploy.zip appspec.yml scripts/

      - name: Upload bundle to S3
        run: |
          aws s3 cp frontend-deploy.zip s3://$DEPLOY_GROUP-artifacts/frontend-deploy-${{ github.run_number }}.zip

      - name: Deploy to EC2 using CodeDeploy
        run: |
          aws deploy create-deployment \
            --application-name $APP_NAME \
            --deployment-group-name $DEPLOY_GROUP \
            --s3-location bucket=$DEPLOY_GROUP-artifacts,bundleType=zip,key=frontend-deploy-${{ github.run_number }}.zip \
            --file-exists-behavior OVERWRITE
```