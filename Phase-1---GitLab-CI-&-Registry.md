# 🚀 Phase 2: Kubernetes Cluster (kubeadm)

![Ubuntu](https://img.shields.io/badge/Ubuntu_22.04%2B-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes_v1.29-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Containerd](https://img.shields.io/badge/Containerd-575757?style=for-the-badge&logo=containerd&logoColor=white)
![Calico](https://img.shields.io/badge/Calico_CNI-000000?style=for-the-badge&logo=kubernetes&logoColor=white)

> [!NOTE]
> **목표 (Objective):** `kubeadm`을 활용하여 1개의 Master Node와 2개의 Worker Node로 구성된 클러스터를 구축하고, CNI로 **Calico**를 연동합니다. 모든 과정은 보안 베이스라인을 준수합니다.

---

## 🗺️ Cluster Architecture

![Node Roles](https://raw.githubusercontent.com/msp-architect-2026/kim-jaehoon/main/docs/images/k8s-node-roles.png)
*(그림 1: kubeadm 기반의 1-Master, 2-Worker 클러스터 구조)*

---

## 1. Node Provisioning Summary
클러스터 구성을 위한 노드별 인바운드 보안 및 역할 요약입니다.

| Hostname | Role | OS | 핵심 인바운드 포트 | 비고 |
| :--- | :--- | :--- | :--- | :--- |
| **k8s-master** | Control Plane | Ubuntu 22.04 | `6443`, `2379-2380` | API Server, Calico Operator 배포 |
| **k8s-worker1** | Worker Node | Ubuntu 22.04 | `10250`, `30000-32767` | Ingress 및 앱 워크로드 전담 |
| **k8s-worker2** | Worker Node | Ubuntu 22.04 | `10250`, `30000-32767` | 모니터링(Observability) 전담 |

---

## 2. Implementation Guide (Step-by-Step)
모든 명령어는 관리자 권한(`sudo`)으로 실행합니다.

### 🛠️ Step 2.1: 공통 시스템 구성 (All Nodes)
| 구분 | 실행 내용 및 명령어 | 목적 |
| :--- | :--- | :--- |
| **Swap** | `swapoff -a` 실행 및 `/etc/fstab` 내 swap 라인 주석 처리 | Kubelet 리소스 관리 최적화 |
| **Modules** | `modprobe overlay`, `modprobe br_netfilter` 로드 | 컨테이너 네트워킹 활성화 |
| **Network** | `sysctl -w net.ipv4.ip_forward=1` 실행 및 설정 영구 저장 | 노드 간 패킷 포워딩 보장 |
| **Runtime** | `containerd` 설치 후 `SystemdCgroup = true` 설정 적용 | 시스템 안정성 확보 |
| **K8s PKG** | `kubeadm`, `kubelet`, `kubectl` v1.29 설치 및 버전 고정 | 클러스터 버전 일관성 유지 |

### 👑 Step 2.2: Master Node 초기화 (Master Only)
| 단계 | 주요 작업 내용 및 핵심 명령어 |
| :---: | :--- |
| **1** | **Kubeadm 초기화:** `kubeadm init --pod-network-cidr=10.244.0.0/16` 실행 |
| **2** | **관리 권한 획득:** `/etc/kubernetes/admin.conf` 파일을 `$HOME/.kube/config`로 복사 |
| **3** | **Calico 설치:** Tigera Operator 배포 및 사용자 지정 CIDR(`10.244.0.0/16`) 적용 |
| **4** | **조인 토큰 생성:** `kubeadm token create --print-join-command` 실행하여 워커용 명령어 추출 |

### 👷 Step 2.3: Worker Node 연결 (Worker Only)
| 단계 | 주요 작업 내용 및 핵심 명령어 |
| :---: | :--- |
| **1** | **클러스터 편입:** 마스터에서 발급된 `kubeadm join <Master-IP>:6443 ...` 명령어 실행 |
| **2** | **상태 확인:** 마스터 노드에서 `kubectl get nodes` 명령으로 워커의 `Ready` 상태 확인 |

---

## 3. Engineering Design Decisions

* **🤔 Q1. 왜 Docker가 아닌 Containerd를 선택했나요?**
  * 쿠버네티스 v1.24 이후 표준이 된 CRI(Container Runtime Interface)를 준수하고, 불필요한 레이어를 제거하여 성능과 안정성을 극대화하기 위해서입니다.
* **🛡️ Q2. 온프레미스 노드 보안은 어떻게 관리했나요?**
  * 방화벽을 완전히 끄는 대신 API Server, Kubelet 통신에 필요한 필수 포트만 개방하는 화이트리스트 정책을 적용하여 공격 표면을 최소화했습니다.

---

## ✅ 4. Validation (검증 포인트)
- [ ] **Node Status:** 모든 노드가 `Ready` 상태인지 확인 (`kubectl get nodes`)
- [ ] **Pods Status:** `kube-system` 내 모든 파드가 `Running` 상태인지 확인 (`kubectl get pods -A`)

---

## 🔗 Related Documents
* ⏭️ **Next Phase:** [Phase 3 - Argo CD & Ingress 배포 가이드](Phase-3---Argo-CD-&-Ingress)
* 🏠 **Home:** [Build & Deploy 허브](Build-&-Deploy)