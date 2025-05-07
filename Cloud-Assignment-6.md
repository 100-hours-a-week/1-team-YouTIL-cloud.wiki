## 1. 도입 배경 및 필요성

### 1.1 프로젝트 개요

YouTIL 프로젝트는 프론트엔드(Next.js), 백엔드(Spring Boot), AI 추론 서버(vLLM 기반) 등으로 구성된 마이크로서비스 아키텍처를 기반으로 합니다. 초기에는 `kubeadm`을 통해 수동/반자동 방식의 Kubernetes 클러스터를 직접 구성하며, 클러스터 구성과 관리에 대한 이해를 높이는 데 집중했습니다.

이제 서비스의 본격적인 운영을 위해, **AWS EKS(Elastic Kubernetes Service)**를 도입하여 **관리 부담을 줄이고, 고가용성과 자동화를 갖춘 프로덕션 수준의 클러스터 환경**으로 전환하고자 합니다.

---

### 1.2 도입 배경

- **기존 kubeadm 기반 구성의 이점**
    - Kubernetes의 내부 구성 요소(Control Plane, etcd, CNI 등)에 대한 학습 효과
    - 온프레미스 또는 테스트 환경에서 비용 효율적 운영 가능
    - 클러스터 구성을 커스터마이징하기에 유연함
- **kubeadm의 한계**

항목 | 설명
-- | --
직접 관리의 부담 | Control Plane(마스터 노드) 운영, 보안 패치, 장애 대응을 수작업으로 처리해야 함
고가용성 구성의 복잡성 | HA 구성 시 etcd 클러스터, 외부 LB 설정, 다중 마스터 관리 등이 필요
AWS 리소스 통합 미비 | IAM, ELB, VPC, CloudWatch 등과의 연동이 수동 설정에 의존
확장성과 신뢰성 한계 | 오토스케일링, 롤링 업데이트, Canary 배포 등 고급 전략 구현의 제약

---

### 1.3 도입 필요성

- 관리형 인프라
    - **Control Plane 자동 구성 및 유지관리**: 고가용성, 버전 업그레이드, 장애 복구가 AWS에 의해 관리됨
    - **Node Group 관리 자동화**: Managed Node Group + Cluster Autoscaler 연동으로 확장성과 안정성 확보
- AWS 서비스와의 통합
    - **IAM 통합**: IRSA(IAM Role for Service Account)를 통해 Pod 수준 권한 제어 가능
    - **VPC 네트워킹**: Pod에 VPC IP 직접 할당 (ENI 기반) → 성능과 보안성 향상
    - **ELB(ALB/NLB)**: Ingress 리소스와 AWS Load Balancer를 자동 연계
- 운영 자동화 체계 구축
    - **CI/CD**: GitHub Actions + Helm + ArgoCD 기반 GitOps 체계 수립
    - **모니터링/로깅**: Prometheus, Grafana, Loki 구성 또는 CloudWatch와 연동 가능
    - **오토스케일링**: HPA(Pod), CA(노드) 구성으로 탄력적 리소스 관리

---

### 1.4 기대 효과

항목 | 효과
-- | --
운영 안정성 향상 | Control Plane 이중화 및 자동 복구 구조 확보
관리 효율 증가 | 클러스터 유지보수, 패치, 보안 업데이트 자동화
서비스 배포 안정성 강화 | Rolling Update, Canary 배포 전략 적용 용이
비용 효율성 확보 | 노드 오토스케일링 기반 리소스 최적화 가능
Dev/Prod 환경 분리 용이 | 네임스페이스, VPC, NodeGroup 기반 멀티 환경 운영

---

## 2. EKS 아키텍처 개요

### 2.1 전체 아키텍처
![image](https://github.com/user-attachments/assets/58832567-a3ac-47d3-86af-653896c84e77)
![aiac](https://github.com/user-attachments/assets/aaf57843-ff29-4e92-b36d-24f16390df7a)

---

### 2.2 클러스터 구성

구성 요소 | 설명
-- | --
EKS 클러스터 | eks-youtil – AWS EKS Standard 모드, 서울 리전 (ap-northeast-2)
컨트롤 플레인 | AWS 관리형 (Multi-AZ 고가용성)
etcd | AWS 관리형 (사용자 직접 구성 없음)
노드 그룹 | ng-app – FE/BE용 일반 노드 (t3.medium, min=2, max=3)
Auto Scaling | HPA + Cluster Autoscaler
CNI | AWS VPC CNI
VPC | 전용 VPC (Public / Private Subnet 분리)

---

### 2.3. 워크로드 구성 전략

네임스페이스 | 용도 | 주요 리소스 및 전략
-- | -- | --
frontend | FE (Next.js) | Deployment + Service + Ingress, ConfigMap 사용. HPA 적용 가능
backend | BE (Spring Boot) | Deployment + Service + Ingress, Secret으로 민감 정보 관리. PVC 선택 사용
monitoring | 모니터링 시스템 | Prometheus, Grafana, Alertmanager, node-exporter 등 운영 툴 배포
logging | 로그 수집/전송 | Fluent Bit, Loki 등 로그 파이프라인 구성
shared | 공통 리소스 | ExternalDNS, cert-manager, 공통 ConfigMap 등 배포
argocd | GitOps 도구 | Argo CD 구성 요소 (server, repo-server, controller 등)
dev / prod | 환경 구분 | 서비스 전체를 dev/prod 네임스페이스로 이중 운영 가능

## 3. EKS **아키텍처 상세**

### 3.1  **EKS 리소스 명세서**

리소스 | 이름 | Replicas | CPU/Memory | 이미지 | HPA | Liveness / Readiness
-- | -- | -- | -- | -- | -- | --
Deployment | frontend-deploy | 2 | 200m / 512Mi | ghcr.io/youtil/frontend:latest | ✅ (CPU 50%) | /healthz, /readyz
Deployment | backend-deploy | 2 | 500m / 1Gi | ghcr.io/youtil/backend:latest | ✅ (CPU 60%) | /actuator/health
Service | frontend-svc | - | - | ClusterIP | - | -
Service | backend-svc | - | - | ClusterIP | - | -
Ingress | youtil-ingress | - | - | ALB 기반 | - | -
ConfigMap | frontend-config | - | - | NEXT_PUBLIC_API_URL 등 | - | -
Secret | backend-secret | - | - | DB_PASSWORD, JWT_SECRET 등 |   |  

### 3.2 YAML 매니페스트 예시

- **Deployment (FE)**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend-deploy
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: frontend
        image: ghcr.io/youtil/frontend:latest
        ports:
        - containerPort: 3000
        envFrom:
        - configMapRef:
            name: frontend-config
        resources:
          limits:
            cpu: "500m"
            memory: "512Mi"
        readinessProbe:
          httpGet:
            path: /readyz
            port: 3000
        livenessProbe:
          httpGet:
            path: /healthz
            port: 3000
```

- **Service & Ingress**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-svc
spec:
  selector:
    app: frontend
  ports:
  - port: 80
    targetPort: 3000
  type: ClusterIP
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: youtil-ingress
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:region:cert-id
spec:
  rules:
  - host: next.youtil.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend-svc
            port:
              number: 80
```

- **ConfigMap / Secret**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: frontend-config
data:
  NEXT_PUBLIC_API_URL: "https://api.youtil.com"
---
apiVersion: v1

kind: Secret
metadata:
  name: backend-secret
type: Opaque
stringData:
  DB_PASSWORD: "secure-password"
  JWT_SECRET: "jwt-secret-key"
```

---

## 4. 운영 및 배포 전략

### 4.1 **CI/CD 전략**

![cicdd](https://github.com/user-attachments/assets/f9633c6d-f26e-4df2-9936-c27923411745)

- **도구 구성**: GitHub Actions + Helm + ArgoCD
- **배포 방식**:
    - 코드 Push → GitHub Actions에서 Docker 이미지 빌드 & ECR 푸시
    - Helm Chart 값 변경 후 GitOps로 자동 배포
    - Canary 배포 필요 시 `-set strategy=Canary` 파라미터로 조절
- **예시 Workflow**:
    
    ```yaml
    - name: Build & Push Docker Image
      run: |
        docker build -t ghcr.io/youtil/frontend:${{ github.sha }} .
        docker push ghcr.io/youtil/frontend:${{ github.sha }}
    
    - name: Helm Upgrade
      run: helm upgrade frontend ./helm/frontend --set image.tag=${{ github.sha }}
    ```

---

### 4.2 **모니터링 전략**

![moni](https://github.com/user-attachments/assets/4b4e971d-2eb1-4661-a8fe-fd9c1f509431)

구성 요소 | 기능 | 주요 모니터링 대상 | 설명
-- | -- | -- | --
Prometheus | 시계열 메트릭 수집기 | Pod 상태, CPU/메모리 사용량, HTTP 요청 수, 오류율 등 | Kubernetes 리소스와 애플리케이션에서 수집한 메트릭을 저장하고 쿼리 가능하게 제공
Prometheus Operator | Prometheus 관리 자동화 | ServiceMonitor, AlertRule 등 CRD 관리 | Prometheus 인스턴스, 룰, Alert 설정 등을 Helm 또는 K8s 리소스로 관리 가능하게 함
Grafana | 대시보드 시각화 도구 | 애플리케이션 응답속도, 에러율, 시스템 사용량 | Prometheus, Loki 등 다양한 소스로부터 데이터를 가져와 시각화 (Grafana Dashboard)
Fluent Bit | 로그 수집 에이전트 | Pod 로그, Node 로그 (containerd, systemd) | DaemonSet으로 노드에 설치되어 로그를 Loki 또는 CloudWatch 등으로 전송
Loki | 분산 로그 저장 시스템 | 애플리케이션 로그, 에러 메시지, 상태 추적 | Prometheus처럼 로그를 시계열로 저장하고, Grafana에서 검색 가능
Micrometer | Spring 기반 앱 메트릭 수집 | 요청 지연 시간, 에러 비율, TPS, GC 횟수 등 | JVM 기반 앱에서 Prometheus-compatible 포맷으로 메트릭 export
Spring Boot Actuator | 헬스 체크 및 내부 상태 노출 | /actuator/health, /metrics, /info 등 | Spring Boot 앱의 상태, 메모리 사용, thread 등 관리 포인트를 노출
Kube State Metrics | 쿠버네티스 상태 정보 export | Deployment 상태, Replica 수, Node 상태 등 | Kubernetes 객체의 상태를 Prometheus가 수집할 수 있도록 변환해 제공
Alertmanager | 알림 처리 및 라우팅 | 임계값 초과 상태, Pod crash, 리소스 부족 등 | Prometheus에서 감지한 Alert를 Webhook, Slack, Discord 등으로 전송
Webhook (→ Discord) | 알림 연동 | 실시간 장애 알림 | Alertmanager에서 전달된 알림을 Discord로 연동하여 운영자에게 전달

---

### 4.3 **장애 대응 전략**

장애 유형 | 대응 시나리오
-- | --
앱 crash | Pod 상태 CrashLoopBackOff 발생 시 → 자동 재시작 (restartPolicy: Always)
헬름 배포 실패 | Helm rollback → helm rollback release N
트래픽 급증 | HPA에 의해 자동 Pod 증설 (CPU 사용률 기준)
DB 장애 | Spring Boot에서 Retry 로직 or Circuit Breaker 적용 (Resilience4j)
Ingress 장애 | ALB 상태 모니터링 + Route53 failover 구성 가능
배포 중 오류 발생 | Rolling Update → 이전 버전으로 롤백 (maxUnavailable, maxSurge 조정)

---

## 5. 비용 계산

구성 요소 | 단가 기준 | 수량 예시 | 월간 비용(예상)
-- | -- | -- | --
EKS Control Plane | 0.1 USD/시간 | 1 클러스터 | 약 88,000원
EKS Worker Node (t3.medium) | 약 0.05 USD/시간 | 2개 × 24시간 × 30일 | 약 216,000원
ALB (Load Balancer) | 기본 + LCU 사용 요금 | 1개 | 약 50,000원 ~ 100,000원
NAT Gateway | 약 0.065 USD/시간 + 트래픽 | AZ당 1개 = 2개 | 약 280,000원 이상
RDS (db.t3.medium) | 약 0.067 USD/시간 | 1개 | 약 175,000원
S3 / Route53 / EBS / 트래픽 등 | 소량 가정 | - | 약 50,000원 내외

**총 예상 월 비용** : 약 850,000원 ~ 950,000원/월