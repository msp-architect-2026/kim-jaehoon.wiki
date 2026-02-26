# 🚀 Phase 2: Kubernetes Cluster (kubeadm)

![Ubuntu](https://img.shields.io/badge/Ubuntu_22.04%2B-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes_v1.29-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Containerd](https://img.shields.io/badge/Containerd-575757?style=for-the-badge&logo=containerd&logoColor=white)
![Calico](https://img.shields.io/badge/Calico_CNI-000000?style=for-the-badge&logo=kubernetes&logoColor=white)

> [!NOTE]
> **목표 (Objective):** `kubeadm`을 활용하여 1개의 Master Node와 2개의 Worker Node로 구성된 쿠버네티스 클러스터를 구축하고, CNI로 **Calico**를 연동합니다. 모든 노드 구성은 **보안 베이스라인(Security Baseline)**을 준수하여 프로비저닝됩니다.

---

## 1. Node Provisioning Summary
클러스터 구성을 위한 노드별 통신 규격 및 역할 명세입니다.

| Hostname | Role | OS | 핵심 인바운드 포트 (보안) | 비고 |
| :--- | :--- | :--- | :--- | :--- |
| `k8s-master` | Control Plane | Ubuntu 24.04/22.04 | `6443`(API), `2379-2380`(etcd) | API Server, Calico Operator 배포 |
| `k8s-worker1` | Worker Node | Ubuntu 24.04/22.04 | `10250`(Kubelet), `30000-32767`(NodePort) | Ingress 및 앱 워크로드 전담 |
| `k8s-worker2` | Worker Node | Ubuntu 24.04/22.04 | `10250`(Kubelet), `30000-32767`(NodePort) | 모니터링(Observability) 워크로드 전담 |

---

## 2. Cluster Bootstrap (Automation Configuration)
본 프로젝트는 클러스터 초기 구성의 멱등성(Idempotency)과 안정성을 보장하기 위해, 자동화 쉘 스크립트를 기반으로 노드를 프로비저닝합니다.

### 🛠️ Step 2.1: 공통 노드 설정 (All Nodes)
마스터 및 워커 노드에서 공통으로 구성되는 시스템 인프라 및 보안 설정입니다.

**Host Security & Network:** 동적 IP 감지 기반의 호스트네임 할당 및 DNS 맵핑을 수행합니다. K8s 컴포넌트 간 통신을 위한 필수 방화벽(UFW) 룰만 명시적으로 허용(Allow)합니다.

**Resource Management:** Kubelet의 원활한 메모리 관리를 위해 Swap 메모리를 영구적으로 비활성화합니다.

**Kernel Modules:** K8s 네트워킹을 위한 필수 커널 모듈을 로드하고 IPv4 포워딩을 활성화합니다.

**Container Runtime:** `containerd`를 설치하고 쿠버네티스 권장 사항인 `SystemdCgroup = true` 파라미터를 적용합니다.

**K8s Packages:** 버전 호환성 유지를 위해 `kubeadm`, `kubelet`, `kubectl` (v1.29) 설치 후 버전을 고정(hold)합니다.

### 👑 Step 2.2: Control Plane 초기화 (Master Only)
마스터 노드에서만 실행되는 API 서버 초기화 및 CNI 설정 단계입니다.

**Kubeadm Init:** 감지된 API 서버 IP와 사전 정의된 Pod CIDR(10.244.0.0/16) 옵션을 부여하여 컨트롤 플레인을 초기화합니다.

**Kubeconfig Setting:** 생성된 관리자 설정 파일을 사용자의 `.kube` 디렉토리로 복사하여 안전하게 클러스터 제어 권한을 획득합니다.

**Calico CNI Installation:** Tigera Operator 방식의 Calico 배포 매니페스트를 다운로드하고, 내부 CIDR 블록을 초기화 시 지정한 Pod CIDR과 동기화한 뒤 클러스터에 배포합니다.

**Join Command Export:** 워커 노드 연결을 위한 단기(Short-lived) 토큰과 인증서 해시가 포함된 조인 명령어를 안전하게 추출하여 파일로 저장합니다.

### 👷 Step 2.3: Worker Node 연결 (Worker Only)
마스터 노드에서 생성된 조인 명령어를 워커 노드에서 실행하여 클러스터에 편입시킵니다.

---

## 3. Engineering Design Decisions

### Q1. 왜 Docker가 아닌 Containerd를 런타임으로 선택했으며, SystemdCgroup 설정이 중요한가요?
쿠버네티스 v1.24 이후 Dockershim이 제거됨에 따라 CRI(Container Runtime Interface) 표준을 완벽히 지원하는 `containerd`를 채택했습니다. 또한, Ubuntu의 기본 init 시스템인 `systemd`와 Kubelet의 cgroup 관리자가 다르면 리소스 충돌(OOM 등)이 발생할 수 있으므로, 시스템 안정성을 위해 `SystemdCgroup = true`로 일치시켰습니다.

### Q2. 온프레미스 노드 구성 시 호스트 보안 관점에서 가장 신경 쓴 부분은 무엇인가요?
편의를 위해 방화벽을 완전히 해제하는 Anti-Pattern을 지양하고, 호스트 레벨의 방화벽(UFW) 정책을 **화이트리스트 기반**으로 설계했습니다. API Server, Kubelet, Calico BGP 통신 등 K8s 클러스터 운영에 필수적인 포트만을 명시적으로 개방하여 호스트의 공격 표면(Attack Surface)을 최소화했습니다.

---

## ✅ 4. Validation (검증 포인트)
클러스터 구축이 정상적으로 완료되었는지 확인합니다.

- [ ] **Node Status:** 마스터 노드에서 노드 조회 명령 실행 시 모든 노드가 `Ready` 상태인지 확인.
- [ ] **System Pods:** `kube-system` 네임스페이스의 Calico 및 CoreDNS 파드가 모두 `Running` 상태인지 확인.

---

## 🔗 Next Step
* ⏭️ **진행 단계:** [Phase 3 - Argo CD & Ingress 배포 가이드](Phase-3---Argo-CD-&-Ingress)
* 🏠 **돌아가기:** [Build & Deploy 허브](Build-&-Deploy)