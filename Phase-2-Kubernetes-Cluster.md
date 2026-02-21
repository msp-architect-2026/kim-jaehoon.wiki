# 🚀 Phase 2 - Kubernetes Cluster (kubeadm)

> **목적:** 로컬 VM 3대를 사용해 **kubeadm 기반 Kubernetes 클러스터(Control Plane 1 + Worker 2)** 를 구성하고,  
> **3노드 Ready + kube-system 정상 상태**까지 검증한 결과를 기록합니다.

---

## 1. Scope

Phase 2에서는 아래 항목을 다룹니다.

- VM 3대 공통 OS/네트워크 준비 확인
- `swap off`, 커널 모듈, `sysctl` 설정
- container runtime 설치 및 설정 (containerd 권장)
- `kubeadm` / `kubelet` / `kubectl` 설치 (버전 고정)
- Control Plane 초기화 (`kubeadm init`)
- CNI 설치 (Calico 또는 Cilium)
- Worker 노드 조인 (`kubeadm join`)
- 클러스터 상태 검증 (`kubectl get nodes`, `kube-system`)

> 💡 **Note:** 이 문서는 “구축/검증 결과” 중심입니다.  
> 네트워크 설계, 보안 정책, CNI 선택 이유 등 상세 설계는 아키텍처 문서에서 관리합니다.

---

## 2. Target Cluster Topology



### Cluster Nodes (Example)
| Role | Hostname | IP (Example) | Notes |
|---|---|---|---|
| Control Plane | k8s-master | 192.168.x.11 | kube-apiserver / scheduler / controller-manager |
| Worker | k8s-worker1 | 192.168.x.12 | app workloads |
| Worker | k8s-worker2 | 192.168.x.13 | app workloads |

### Cluster Goal
- **Control Plane x1**
- **Worker x2**
- **CNI installed**
- **All nodes Ready**

---

## 3. Prerequisites

- [x] Phase 0 완료 (네트워크 / 시간 동기화 / 기본 환경)
- [x] VM 3대 준비 완료 (Ubuntu LTS 권장)
- [x] 각 노드 hostname 설정 완료
- [x] 고정 IP 또는 DHCP 예약 정책 확정
- [x] 노드 간 ping 통신 가능
- [x] sudo 권한 사용 가능

---

## 4. Configuration Decisions

### 4.1 Kubernetes Bootstrap Method
- **방식:** `kubeadm`
- **이유:** 학습/검증/운영 구조 이해에 적합하고 표준적인 구성 흐름 제공

### 4.2 Container Runtime
- **선택:** `containerd`
- **이유:** Kubernetes 기본 권장 방향과 정합성 높음

### 4.3 CNI Plugin
- **선택:** Calico 또는 Cilium (환경에 맞게 1개 선택)
- **현재 문서 기준:** 실제 설치한 플러그인 기준으로 기록
- **비고:** CNI 설치 전까지 CoreDNS가 Pending일 수 있음

### 4.4 Kubernetes Version Pinning
- **정책:** `kubeadm`, `kubelet`, `kubectl` 버전 고정
- **이유:** 노드 간 버전 불일치 및 예기치 않은 업그레이드 방지

---

## 5. Deliverables (Phase Output)

**Phase 2 결과물:**
- [x] VM 3대에 Kubernetes 필수 패키지 설치
- [x] Control Plane 초기화 완료 (`kubeadm init`)
- [x] kubeconfig 설정 완료
- [x] CNI 설치 완료
- [x] Worker 2대 조인 완료
- [x] `kubectl get nodes` 기준 3대 모두 `Ready`
- [x] `kube-system` 주요 파드 정상 상태

---

## 6. Validation Checklist

### 6.1 Node Preparation
- [x] `swapoff -a` 적용
- [x] `br_netfilter` 등 커널 모듈 설정
- [x] `sysctl` 네트워크 설정 적용
- [x] containerd 설치/실행 확인
- [x] kubeadm/kubelet/kubectl 설치 확인

### 6.2 Control Plane Init
- [x] `kubeadm init` 성공
- [x] kubeconfig 설정 완료
- [x] `kubectl get nodes` 실행 가능

### 6.3 CNI / Cluster Network
- [x] CNI 설치 적용 완료
- [x] CoreDNS Running 확인
- [x] 노드 Ready 상태 전환 확인

### 6.4 Worker Join
- [x] `kubeadm join` 성공 (2대)
- [x] 3노드 모두 Ready 확인

---

## 7. Execution Notes (Commands Used)

> 💡 **Note:** 아래 명령은 대표 예시입니다. 실제 값(IP, CIDR, 토큰, 해시)은 문서에 직접 노출하지 않고 마스킹합니다.

### 7.1 공통 준비 (모든 노드)

**Swap 비활성화**
```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab
```

**커널 모듈 설정**
```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter
```

**sysctl 설정**
```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system
```

### 7.2 containerd 설치/설정 (예시)
```bash
sudo apt update
sudo apt install -y containerd

sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml >/dev/null

# 필요 시 SystemdCgroup=true 설정
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

sudo systemctl restart containerd
sudo systemctl enable containerd
sudo systemctl status containerd
```

### 7.3 Kubernetes 패키지 설치 (버전 고정 예시)
```bash
sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```
> 실제 환경에서는 공식 저장소 추가 절차가 포함될 수 있습니다.

### 7.4 Control Plane 초기화 (Master)
```bash
sudo kubeadm init \
  --apiserver-advertise-address=<master-ip> \
  --pod-network-cidr=<cni-pod-cidr>
```

**kubeconfig 설정 (일반 사용자)**
```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown "$(id -u)":"$(id -g)" $HOME/.kube/config
```
> root로 설정했더라도 이후 일반 사용자 계정으로 다시 설정 가능 (`~/.kube/config` 소유권 재조정).

### 7.5 CNI 설치 (예시)
```bash
# Calico 예시 (실제 사용한 매니페스트 기준으로 기록)
kubectl apply -f <calico-manifest-or-operator-yaml>
```
또는
```bash
# Cilium 예시
kubectl apply -f <cilium-install-manifest>
```

### 7.6 Worker 노드 조인
```bash
sudo kubeadm join <master-ip>:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```
> 조인 명령은 `kubeadm init` 결과에서 생성되며, 만료 시 재발급 필요:
```bash
kubeadm token create --print-join-command
```

### 7.7 상태 확인
```bash
kubectl get nodes -o wide
kubectl get pods -n kube-system
kubectl cluster-info
```

---

## 8. Validation Evidence
실제 결과는 스크린샷/터미널 출력 캡처로 보강합니다.

**Evidence Items:**
- [ ] `kubectl get nodes -o wide` 결과 캡처 (3 nodes Ready)
- [ ] `kubectl get pods -n kube-system` 결과 캡처
- [ ] `kubeadm init` 성공 로그 일부 캡처
- [ ] `kubeadm join` 성공 로그(또는 노드 Ready 전환) 캡처
- [ ] CNI 설치 후 CoreDNS Running 상태 캡처

---

## 9. Known Issues / Troubleshooting Summary
상세 이력은 `Troubleshooting Log`에 누적 기록하며, 여기에는 Phase 2에서 자주 발생하는 대표 이슈만 요약합니다.

### 9.1 kubectl context 오류 (localhost:8080 연결 시도)
* **증상:** `The connection to the server localhost:8080 was refused`
* **원인:** kubeconfig 미설정 / 잘못된 계정(root vs 일반 사용자)에서 실행
* **대응:** `/etc/kubernetes/admin.conf` 기반으로 `~/.kube/config` 설정 및 사용자 계정 기준 소유권 재설정 (`chown`)

### 9.2 CNI 미설치로 노드 NotReady
* **증상:** `kubectl get nodes`에서 NotReady, CoreDNS Pending
* **원인:** Pod 네트워크(CNI) 미설치
* **대응:** Calico/Cilium 설치 적용 및 CNI 파드 정상 기동 확인 후 재검증

### 9.3 kubeadm join 실패 (토큰 만료/해시 불일치)
* **증상:** 워커 조인 명령 실패
* **원인:** 조인 토큰 만료, 잘못된 CA hash, 네트워크 접근 문제
* **대응:** `kubeadm token create --print-join-command` 재발급, Master:6443 접근 가능 여부 확인

### 9.4 swap 설정 누락
* **증상:** kubelet 경고 및 클러스터 구성 불안정
* **원인:** swap 활성화 상태
* **대응:** `swapoff -a` + `/etc/fstab` 영구 비활성화

### 9.5 복제 VM의 네트워크/호스트명 충돌
* **증상:** IP 중복, hostname 혼선, 노드 식별 문제
* **원인:** VM 복제 후 네트워크/호스트명 재설정 누락
* **대응:** 각 VM별 hostname/IP 재확인, 네트워크 인터페이스 및 MAC 정책 점검

---

## 10. Security Notes (Phase 2)
- [ ] kubeconfig(`admin.conf`)는 민감 파일로 취급 (외부 공유 엄격히 금지)
- [ ] 문서/스크린샷 업로드 시 토큰/해시/내부 IP 일부 마스킹
- [ ] 노드 접근 계정/SSH 키 정책은 추후 운영 문서에서 별도 관리
- [ ] Registry HTTPS 전환 시 containerd 노드 신뢰 설정 필요 (Phase 5 연계)

---

## 11. Exit Criteria (Phase Completion)
**Phase 2 완료 기준:**
- [x] Control Plane 초기화 성공
- [x] kubeconfig 설정 완료
- [x] CNI 설치 완료
- [x] Worker 2대 조인 완료
- [x] `kubectl get nodes` 기준 3노드 모두 Ready
- [x] `kube-system` 주요 파드 정상 상태
- [x] Phase 3 진행 가능한 클러스터 기반 확보

---

## 12. Handover to Next Phase
**다음 단계:** [Phase 3 - Gateway & Argo CD](Phase-3-Gateway-ArgoCD)

Phase 3에서는 아래를 진행합니다:
1. Ingress-NGINX 설치 및 외부 접근 방식 확정 (NodePort / MetalLB)
2. Argo CD 설치 및 UI 접근
3. GitOps 저장소 접근 인증(repo credentials) 구성

---

## 13. Related Documents
* [Build & Deploy Index](Build-Deploy-Index)
* [Infrastructure Architecture](Infrastructure-Architecture)
* [Operations Runbook](Operations-Runbook)
* [Troubleshooting Log](Troubleshooting-Log)

> **Status:** Verified  
> **Last Updated:** 2026-02-21  
> **Owner:** MSP Architect 2026