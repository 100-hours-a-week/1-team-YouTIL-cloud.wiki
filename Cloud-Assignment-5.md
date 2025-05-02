## 1. 도입 배경 및 필요성

### 1.1 도입의 필요성: **왜 4단계 Docker 단일 배포에서 확장해야 하는가?**

YouTIL 프로젝트는 GitHub 커밋 기반의 TIL 자동 생성과 AI 기반의 면접 질문 추천 기능을 포함한 복합 구조의 개발자 중심 커뮤니티 플랫폼입니다. 프로젝트가 고도화되고 사용자 수가 증가함에 따라 기존의 Docker 단일 배포 방식에서는 다음과 같은 기술적·운영적 한계가 발생하게 되었습니다.

**4단계(Docker 단일 배포)의 한계**

- **수평 확장이 어려움**: 모든 컨테이너가 단일 인스턴스에서 실행 → 트래픽 증가 시 대응 불가
- **서비스 간 장애 전파 위험**: 백엔드 장애 발생 시 전체 서버에 영향, 격리 불가능
- **운영 복잡성 증가**: 각 컴포넌트를 개별 Docker로 관리하며, 수동으로 배포·롤백 → 실수 가능성 높음
- **AI 서버의 GPU 자원 분리 불가**: GPU 자원이 필요한 AI 추론 서버가 다른 컴포넌트와 섞여 비효율적

이를 해결하기 위해 다중 노드 기반의 오케스트레이션 시스템으로의 전환이 필수적이었으며, Kubeadm을 통한 Kubernetes 클러스터 구성은 다음 단계로의 전환을 위한 현실적인 선택지였습니다.

---

### 1.2 4단계 → 5단계 전환의 필요성 요약

항목 | 4단계: Docker 단일 배포 | 5단계: Kubeadm 오케스트레이션
-- | -- | --
배포 구조 | 단일 서버 / 수동 Docker 컨테이너 | 멀티 노드 클러스터 / 자동화된 오케스트레이션
장애 대응 | 장애 발생 시 전체 서버 재기동 필요 | Pod 단위 복구, Node 장애 시 재스케줄링(Self-healing)
확장성 | 수동 스케일링, 서버 증설 어려움 | HPA 적용 가능, 수평 확장 용이
GPU 운영 | AI 서버 격리 불가, 리소스 낭비 | GPU 워커 노드 분리 배치, Node Affinity 적용
배포 전략 | 이미지 교체 후 재기동, 다운타임 발생 | Rolling Update, 무중단 배포
보안 및 격리 | OS 단위 권한 제어 | RBAC, 네임스페이스, CNI 정책 적용 가능
운영 자동화 | 수동 스크립트 관리 | ArgoCD, Helm 연계로 GitOps 가능

---

### 1.3 Kubeadm 도입의 이유: **왜 Kubeadm인가?**

YouTIL은 단순 테스트 환경이 아니라, 실제 운영 환경에서 **다양한 자원 제어와 서비스 격리**가 필요한 구조입니다.

이에 따라 Minikube, K3s, GKE/EKS 같은 다른 대안들과 비교했을 때, Kubeadm은 다음과 같은 이유로 **가장 현실적인 선택지**였습니다:

**<Kubeadm 선택 이유 요약>**

항목 | Kubeadm | K3s / Minikube | GKE / EKS 등 매니지드
-- | -- | -- | --
제어권 | 매우 높음 (클러스터 설정 직접 제어) | 제한적 (테스트 중심) | 제한적 (플랫폼 종속)
운영 학습/확장성 | 실서비스 구성과 유사, 이후 GKE/EKS로 이관 쉬움 | 개발/테스트 전용 | 운영 최적화는 가능하지만 유연성 낮음
비용 제어 | GCP 인스턴스 기반 비용 최적화 가능 | 저사양 테스트 한정 | 클러스터 관리 비용 발생
학습 및 기술 내재화 | 직접 구성으로 Kubernetes 이해도 상승 | 초보자 테스트용 | 플랫폼에 의존, 학습 곡선 낮음

> 특히 YouTIL은 GCP Compute Engine 기반의 VM 환경에서 운영 중이며,
> 
> 
> **GPU 노드를 직접 제어**하고 **컨테이너별 스케줄링 전략을 세밀하게 설계**해야 하기 때문에, 
>  Kubeadm이 **유일하게 적합한 선택지**였습니다.
>

---

## 2. kubeadm 선택 이유

- **클라우드 벤더에 종속되지 않는 독립적 클러스터 구성 가능**
    
    → GKE, EKS 등의 매니지드 서비스와 달리 kubeadm은 모든 클러스터 설정을 직접 제어할 수 있어, 향후 멀티 클라우드나 베어메탈 확장도 유연하게 대응 가능함.
    
- **Kubernetes 공식 표준 도구로, 아키텍처 호환성이 높음**
    
    → kubeadm은 Kubernetes 프로젝트가 공식적으로 제공하는 설치 도구이며, 향후 GKE나 EKS로 이전하더라도 동일한 리소스 매니페스트(deployment, service 등)를 그대로 재사용 가능함.
    
- **서비스 맞춤형 네트워크, 보안, 스케줄링 정책을 구성할 수 있음**
    
    → Calico CNI를 통한 네트워크 분리, Node Affinity를 통한 GPU 워크로드 배치, RBAC을 통한 권한 제어 등 고급 제어가 가능하여 실 서비스 운영에 적합함.
    
- **GCP VM 환경에서의 비용 최적화와 리소스 직접 제어 가능**
    
    → GKE 사용 시 발생하는 Control Plane 비용 없이, Compute Engine을 직접 제어하면서도 쿠버네티스 클러스터를 구성할 수 있어 운영비용 절감이 가능함.
    
- **GPU 노드와 일반 노드를 분리 운영할 수 있어 자원 효율이 높음**
    
    → AI 추론 서버는 GPU 노드에서만 실행되도록 배치하고, 백엔드/프론트는 CPU 노드에서 분산 운영함으로써, 고가의 GPU 자원이 낭비되지 않도록 설계할 수 있음.
    
- **kubeadm을 통한 구성 경험 자체가 Kubernetes 운영 능력 향상으로 이어짐**
    
    → 설정 파일 작성, 클러스터 초기화, Join, CNI 설정 등을 직접 수행하며 Kubernetes 내부 동작 원리를 깊이 이해할 수 있어 팀의 인프라 역량을 강화할 수 있음.
    
- **향후 Helm, ArgoCD와 연동하여 GitOps 기반 자동화도 쉽게 확장 가능함**
    
    → kubeadm 클러스터 위에 배포 자동화를 위한 GitHub Actions, Helm Chart, ArgoCD 등을 추가함으로써, CI/CD 체계와도 자연스럽게 연동 가능함.

---

## 3. kubeadm 클러스터 설계

### 3.1 아키텍처 다이어그램

### 3.1.1 메인
![mainac](https://github.com/user-attachments/assets/b5afcf37-f41f-4586-9ac7-1889baa5bbd7)

#### 3.1.2 CI/CD
![cicdac](https://github.com/user-attachments/assets/cb24653c-87cc-4517-8250-433c8c30e3db)

#### 3.1.3 모니터링
![moniac](https://github.com/user-attachments/assets/052c4585-30ff-45db-83f2-0ef6f453768f)

### 3.2 클러스터 구성

역할 | 노드 수 | 설명 | 사양
-- | -- | -- | --
Master | 1대 | 클러스터 제어 및 스케줄링 담당 (API 서버, etcd, 컨트롤러) | e2-medium (2vCPU, 4GB)
Worker | 1대 | 백엔드(서비스 API) 컨테이너 실행 | e2-medium (2vCPU, 4GB)
GPU 워커 | 1대 | AI 서버 (GPU 모델 추론 전용) | g2-standard-8 (8vCPU, 32GB, 1GPU)

### 3.3 네트워크 및 통신

- Pod 네트워크 플러그인(CNI): **Calico** (네트워크 정책 적용 가능)
- 외부 트래픽 진입: **Nginx Ingress Controller로 외부 트래픽 라우팅**
개발/테스트 환경에서는 **NodePort** 방식, 실제 운영(prod) 환경에서는 **LoadBalancer** 적용
- 서비스 간 통신: Kubernetes Service ClusterIP 이용

---

### 3.4 서비스 배포 및 스케일 전략

서비스 | 배포 단위 | 복제본 수 | 업데이트 방식 | 자가 복구
-- | -- | -- | -- | --
frontend | Deployment + Service | 2 replica | Rolling Update | ✅
backend | Deployment + HPA | 2~4 replica | Rolling Update | ✅
ai | Deployment + Service | 1 replica | Recreate | ✅

> Horizontal Pod Autoscaler (HPA)를 적용하여, CPU 사용량이 70% 이상일 경우 백엔드의 replica 수를 자동으로 증가시켜 확장성을 확보 (메트릭 서버 기반)
각 Deployment에서는 `requests.cpu` 및 `limits.memory`를 명시해 자원 효율성을 높임
>

---

## 4. 운영 전략

### 4.1 스케일링 전략

- **Horizontal Pod Autoscaler (HPA)** 적용
    
    → CPU 사용량이 70%를 초과할 경우, 파드 수가 자동으로 증가하여 트래픽 변동에 탄력적으로 대응
    
- 백엔드 서비스에 우선 적용하며, 추후 프론트엔드 및 AI 서버에도 필요에 따라 확장 예정

---

### 4.2 배포 전략

- **Rolling Update** 전략 적용
    
    → 파드를 하나씩 교체하여 무중단 배포 가능
    
- **Deployment 설정 값 튜닝**
    
    → `maxSurge`, `maxUnavailable` 값을 조정하여 배포 시 서비스 중단 최소화
    
---

### 4.3 장애 복구(Self-healing)

- **Pod 장애 발생 시 자동 재시작**
    
    → Liveness Probe, Readiness Probe 기반으로 상태 확인 후 자동 복구
    
- **노드 장애 발생 시 다른 노드로 Pod 자동 스케줄링**
    
    → 클러스터 전체의 가용성을 유지하고 서비스 중단을 방지

---

### 4.4 운영 자동화

- **ArgoCD 사용 (GitOps 방식)**
    
    → GitHub 저장소의 Kubernetes 리소스(YAML)를 실시간으로 감지하고 클러스터에 자동 적용
    
    → 개발자가 Git에 커밋하는 순간, 클러스터에 반영되어 일관된 배포 환경 유지
    
- **Helm Chart 도입**
    
    → 서비스별 배포 패턴을 Helm Chart로 구성하여 버전 관리 및 파라미터 커스터마이징을 용이하게 함
    
    → 개발, 스테이징, 운영 환경 간 설정 값 분리 가능
    
- **Secret 및 ConfigMap 분리 관리**
    
    → 민감 정보(토큰, 인증 정보)는 `Secret`, 일반 설정은 `ConfigMap`으로 분리
    
    → 보안성과 관리 효율성을 동시에 확보
    
    → CI/CD 파이프라인에서도 해당 설정을 동적으로 주입 가능

---

## 5. 구축 절차 (기술 명세 포함)

### 5.1 Kubeadm 클러스터 구성 개요

```bash
[ GCP VM - Master Node ]
└── kube-apiserver
└── controller-manager
└── scheduler
└── etcd (내장)

[ GCP VM - Worker Node 1 ]
└── frontend pod (2개)
└── backend pod (2개)

[ GCP VM - Worker Node 2 ]
└── backend pod (1개)
└── ai pod (1개)

[ 공통 구성 ]
└── kube-proxy
└── Calico CNI
└── ArgoCD Controller
└── Ingress-Nginx Controller
```

---

### 5.2 주요 kubeadm 명령

```bash
# Master 초기화
sudo kubeadm init --pod-network-cidr=192.168.0.0/16

# 워커 노드 조인
sudo kubeadm join <MASTER_IP>:6443 --token <TOKEN> --discovery-token-ca-cert-hash sha256:<HASH>
```

---

### 5.3 기술 요소 요약

구성 요소 | 설정 내용
-- | --
CNI | Calico (v3.26 기준)
Ingress Controller | Nginx
GitOps 도구 | ArgoCD
CI/CD 연동 | GitHub Actions + Helm + ArgoCD
클러스터 노드 | GCP VM (e2-medium / g2-standard-8)
Pod 네트워크 CIDR | 192.168.0.0/16

---

## 6. kubeadm 설치 절차

해당 절차는 kubeadm 기반 Kubernetes 클러스터의 **실습 가능한 설치 시퀀스**로, 실제 환경에 따라 단계를 순서대로 따라 실행

### 6.1 설치 및 구성 절차 (모든 노드 공통)

```bash
# 1) 시스템 패키지 업데이트
sudo apt update && sudo apt upgrade -y

# 2) Docker 설치 (컨테이너 런타임)
sudo apt install -y docker.io
sudo systemctl enable docker
sudo systemctl start docker

# 3) Kubernetes 패키지 저장소 설정
sudo apt install -y apt-transport-https ca-certificates curl
curl -fsSL https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list

# 4) kubeadm, kubelet, kubectl 설치
sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl

# 5) swap 비활성화 (쿠버네티스는 swap 비활성화 필수)
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab

# 6) 방화벽 포트 오픈 (Master 노드에만 적용)
sudo ufw allow 6443/tcp       # API Server
sudo ufw allow 2379:2380/tcp  # etcd
sudo ufw allow 10250:10252/tcp # kubelet, controller
```

---

### 6.2 Master 노드 초기화

```bash
sudo kubeadm init --pod-network-cidr=192.168.0.0/16
```

> --pod-network-cidr는 Calico 네트워크 플러그인을 사용할 때 필요한 설정
> 

초기화가 완료되면 출력되는 `kubeadm join` 명령어를 복사해둠
이 명령어는 Worker 노드를 클러스터에 추가할 때 사용됨

---

### 6.3 kubectl 환경 설정 (Master 노드)

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

---

### 6.4 Calico 네트워크 플러그인 설치 (Master 노드)

```bash
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml
```

> 설치 후 상태 확인:
> 

```bash
kubectl get pods -n kube-system
```

CoreDNS, Calico 등의 Pod가 모두 `Running` 상태여야함

---

### 6.5 Worker 노드 클러스터 조인

Worker 노드에서 Master에서 출력된 `kubeadm join` 명령어 실행

```bash
sudo kubeadm join <MASTER_IP>:6443 --token <TOKEN> --discovery-token-ca-cert-hash sha256:<HASH>
```

> Master 노드에서 조인 결과 확인:
> 

```bash
kubectl get nodes
```

---

모든 노드의 `STATUS`가 `Ready`로 표시되면 클러스터 구성 성공

---
### 7. 비용 계산

구성 요소 | 단가 | 수량 예시 | 월간 비용(예상)
-- | -- | -- | --
EC2 Master Node (t3.medium) | 약 0.05 USD/hr | 1대 | 약 54,000원
EC2 Worker Node (t3.medium) | 약 0.05 USD/hr × 2 | 2대 | 약 108,000원
ALB (Application Load Balancer) | 기본 + LCU | 1개 | 약 50,000 ~ 80,000원
NAT Gateway | 약 0.065 USD/hr + 트래픽 | 1개 | 약 130,000원 이상
RDS (db.t3.medium) | 약 0.067 USD/hr | 1개 | 약 175,000원
S3 + GitHub Actions 사용 아티팩트 | 약 10,000원 | 소량 |  
CloudWatch / Prometheus + Grafana + Loki | 약 20,000 ~ 50,000원 | 로그/메트릭/모니터링 |  
Route 53 | 약 1,200 ~ 2,000원 | 도메인 1개 + 호스팅 존 |  

**총 예상 월 비용** : 약 **550,000 ~ 650,000원 / 월**

---

## 8. 향후 확장 계획

- ArgoCD 도입 → GitOps 방식 자동 배포
- Helm 차트 도입 → 반복 배포 간소화
- GKE(EKS) 마이그레이션 시 대비하여 표준 Kubernetes 설정 유지
- GPU 노드 오토스케일링 적용 검토 (AI 트래픽 변동 대응)
- 클러스터 상태 백업 도입 (`etcdctl snapshot save`)
- Prometheus / Grafana → 모니터링 고도화
- GPU 노드에 Toleration 설정 → 워커 노드 격리 구성
- Cluster Autoscaler 적용 고려 (Node 수준 오토스케일링)