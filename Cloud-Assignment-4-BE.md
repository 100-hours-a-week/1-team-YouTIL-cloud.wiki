### **1. Docker 기본 구성 정보**

항목 | 값 / 설명
-- | --
베이스 이미지 | openjdk:17-jdk-slim
워크 디렉토리 | /app
노출 포트 | 8080
실행 명령어 | ENTRYPOINT ["java", "-jar", "app.jar"]
네트워크 | bridge (기본 Docker 네트워크)
의존 서비스 | DB (MySQL), Redis 등
볼륨 마운트 | 없음 (설정 및 jar는 이미지에 포함)
빌드 방식 | jar 빌드 후 Docker 이미지로 패키징

---

### **2. 환경 변수 예시**

변수명 | 설명
-- | --
SPRING_PROFILES_ACTIVE | dev, prod 등
DB_URL | MySQL 접속 URL
REDIS_HOST | Redis 연결 주소
JWT_SECRET | JWT 서명 키

```
SPRING_PROFILES_ACTIVE=prod
DB_URL=jdbc:mysql://db.youtil.co.kr:3306/app
REDIS_HOST=redis.youtil.co.kr
JWT_SECRET=your-jwt-secret
```

---

### **3. Dockerfile**

```docker
FROM openjdk:17-jdk-slim

WORKDIR /app

COPY build/libs/app.jar ./app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

---

### 4. CI/CD 파이프라인
![becicd](https://github.com/user-attachments/assets/3bff68e5-f78a-4c22-878a-8ebde7c711f0)

---

### **5. GitHub Actions 스크립트**

```yaml
name: Backend CI/CD

on:
  push:
    branches: [main]

env:
  AWS_REGION: ap-northeast-2
  IMAGE_TAG: backend-${{ github.sha }}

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
        run: |
          ECR_URI=$(aws ssm get-parameter --name "/deploy/backend/ecr_uri" --with-decryption --query "Parameter.Value" --output text)
          APP_NAME=$(aws ssm get-parameter --name "/deploy/backend/app_name" --with-decryption --query "Parameter.Value" --output text)
          DEPLOY_GROUP=$(aws ssm get-parameter --name "/deploy/backend/deploy_group" --with-decryption --query "Parameter.Value" --output text)
          echo "ECR_URI=${ECR_URI}" >> $GITHUB_ENV
          echo "APP_NAME=${APP_NAME}" >> $GITHUB_ENV
          echo "DEPLOY_GROUP=${DEPLOY_GROUP}" >> $GITHUB_ENV

      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Build with Gradle
        run: ./gradlew clean build -x test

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
              destination: /home/ec2-user/app/backend
          hooks:
            AfterInstall:
              - location: scripts/deploy.sh
                timeout: 300
                runas: ec2-user
          EOF
          zip -r backend-deploy.zip appspec.yml scripts/

      - name: Upload bundle to S3
        run: |
          aws s3 cp backend-deploy.zip s3://$DEPLOY_GROUP-artifacts/backend-deploy-${{ github.run_number }}.zip

      - name: Deploy to EC2 using CodeDeploy
        run: |
          aws deploy create-deployment \
            --application-name $APP_NAME \
            --deployment-group-name $DEPLOY_GROUP \
            --s3-location bucket=$DEPLOY_GROUP-artifacts,bundleType=zip,key=backend-deploy-${{ github.run_number }}.zip \
            --file-exists-behavior OVERWRITE
```