YouTIL 프로젝트는 5단계 kubeadm 기반의 수동/반자동 클러스터 구성을 통해 Kubernetes 환경을 경험하고 구성하였습니다. 이제 운영 환경에서는 AWS EKS(Elastic Kubernetes Service)를 활용하여 **완전한 매니지드 Kubernetes 클러스터**를 구성하고, CI/CD, 오토스케일링, 보안 정책을 포함한 **운영 자동화 체계**로 전환하려 합니다.

---

# 1. 도입 배경

- kubeadm 환경은 테스트 환경 또는 클러스터 구성 학습용으로는 유리하지만, 운영 시 다음과 같은 한계가 존재:
    - Master Node 직접 유지 관리 필요 (업데이트, 장애 시 수작업)
    - Control Plane 비용은 없지만 운영 부담이 높음
    - 고가용성 구성 시 복잡도 급상승 (etcd HA 구성, 로드밸런서 수동 설정 등)
- AWS EKS는 Kubernetes의 모든 기능을 그대로 제공하면서도 아래와 같은 이점이 있음:
    - Control Plane 자동 구성 및 관리 (Auto-healing, Auto-upgrade)
    - VPC, IAM, ELB 등 AWS 리소스와의 통합 운영
    - 클러스터 수준의 보안, 네트워크, 모니터링 체계 자동화 가능

---

# 2. EKS 아키텍처 개요

구성 요소 | 설명
-- | --
EKS Control Plane | AWS에서 관리되는 Kubernetes Control Plane
Worker Node 그룹 | EC2 Auto Scaling Group으로 구성 (노드 풀 기반)
GPU Node 그룹 | AI 모델 추론 전용 노드 풀 (EKS Node Group 분리)
Ingress Controller | ALB Ingress Controller 사용
CNI | AWS VPC CNI Plugin 활용
모니터링 | CloudWatch + Prometheus + Grafana

---

# 3. 배포 전략 (CI/CD 자동화)

- **CI/CD 도구**: GitHub Actions → Docker build → ECR push → ArgoCD 배포
- **배포 흐름**:
    1. 코드 푸시 (GitHub)
    2. GitHub Actions에서 Docker 이미지 빌드 및 ECR 업로드
    3. ArgoCD가 Git 변경 감지 후 EKS 클러스터에 자동 배포

---

# 4. 서비스별 구성 및 오토스케일링

서비스 | 배포 대상 노드 | 배포 방식 | 오토스케일링 방식
-- | -- | -- | --
frontend | 일반 NodeGroup | Deployment + HPA | CPU 기반 Pod 오토스케일
backend | 일반 NodeGroup | Deployment + HPA | CPU 기반 Pod 오토스케일
AI 서버 | GPU NodeGroup | Deployment (1 pod) | Node Affinity + Toleration 기반 배치

---

# 5. 보안 및 네트워크

- **IAM Roles for Service Accounts (IRSA)** 적용으로 각 파드별 AWS 리소스 접근 권한 최소화
- **RBAC + Namespace 기반 격리**
- **AWS Security Group + Network Policy 조합**으로 인바운드/아웃바운드 제어

---

# 6. 향후 확장 계획

- Karpenter 도입 → EKS 노드 자동 프로비저닝
- Spot Node 혼합 구성 → GPU 비용 절감
- Argo Rollouts 도입 → Canary 배포 실험
- EKS Blue/Green 배포 체계 검토
- Grafana Dashboard 커스터마이징 및 알림 설정 고도화