# OS 및 런타임 설정

## 개요

본 문서는 쿠버네티스 클러스터를 구성하는 전 노드(Control Plane, Worker Node 1, Worker Node 2)에 공통으로 적용되는 OS 초기화 및 런타임 설치 과정을 기록합니다. 이 단계는 `kubeadm init` 실행 전 반드시 완료되어야 하며, 설정 누락 시 preflight 오류로 클러스터 초기화가 중단됩니다.

**적용 대상:** Ubuntu 22.04 LTS  
**스크립트:** `phase0-preparation/setup-k8s-node.sh`

---

## 설정 항목 요약

| 순서 | 항목 | 이유 |
|:----:|------|------|
| 1 | 호스트네임 및 `/etc/hosts` 구성 | 노드 간 이름 기반 통신 |
| 2 | 필수 패키지 설치 | 네트워크 도구, 인증서 관리 |
| 3 | Swap 비활성화 | kubelet 요구사항 |
| 4 | UFW 비활성화 | 방화벽 간섭 제거 |
| 5 | 커널 모듈 로드 | 컨테이너 네트워크 동작 조건 |
| 6 | sysctl 파라미터 설정 | 브릿지 트래픽 iptables 처리 |
| 7 | Timezone 설정 | 로그 시간 기준 통일 |
| 8 | Containerd 설치 및 설정 | CRI (Container Runtime Interface) |
| 9 | kubeadm / kubelet / kubectl 설치 | 쿠버네티스 바이너리 |

---

## 상세 설명

<details>
<summary><b>1. 호스트네임 및 /etc/hosts 구성</b></summary>

쿠버네티스는 노드 식별에 호스트네임을 사용합니다. 각 노드에 고유한 호스트네임을 부여하고, 클러스터 전 노드의 IP-호스트네임 매핑을 `/etc/hosts`에 등록합니다.

DNS 서버 없이 노드 간 이름 해석이 가능하도록 구성하며, 중복 엔트리 방지를 위해 기존 항목을 제거한 후 재등록합니다.
```
# /etc/hosts 구성 예시
192.168.x.x   k8s-master
192.168.x.x   k8s-worker1
192.168.x.x   k8s-worker2
```

</details>

<details>
<summary><b>2. Swap 비활성화</b></summary>

kubelet은 메모리 관리의 예측 가능성을 위해 Swap이 비활성화된 환경을 요구합니다. Swap이 활성화된 상태에서는 `kubeadm init` preflight 단계에서 오류가 발생합니다.

런타임 비활성화와 함께 `/etc/fstab`에서 swap 항목을 주석 처리하여 재부팅 후에도 유지되도록 합니다.
```bash
swapoff -a
sed -i '/\sswap\s/s/^#\?/#/' /etc/fstab
```

</details>

<details>
<summary><b>3. 커널 모듈 로드</b></summary>

컨테이너 런타임과 CNI 플러그인이 정상 동작하려면 두 가지 커널 모듈이 필요합니다.

| 모듈 | 역할 |
|------|------|
| `overlay` | 컨테이너 레이어드 파일시스템 (OverlayFS) |
| `br_netfilter` | 브릿지 네트워크 트래픽의 netfilter 처리 허용 |

부팅 시 자동 로드되도록 `/etc/modules-load.d/k8s.conf`에 등록합니다.
```
overlay
br_netfilter
```

</details>

<details>
<summary><b>4. sysctl 파라미터 설정</b></summary>

브릿지를 통과하는 트래픽이 iptables 규칙의 적용을 받도록 커널 파라미터를 설정합니다. 이 설정이 없으면 Pod 간 통신이 iptables를 우회하여 NetworkPolicy가 정상적으로 동작하지 않습니다.
```
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
```

`/etc/sysctl.d/k8s.conf`에 저장하여 재부팅 후에도 유지합니다.

</details>

<details>
<summary><b>5. Containerd 설치 및 설정</b></summary>

쿠버네티스 1.24 이후 Docker는 기본 CRI에서 제거되었습니다. 본 프로젝트는 Containerd를 CRI로 사용합니다.

설치 후 기본 설정 파일을 생성하고, `SystemdCgroup` 값을 `true`로 변경합니다. 이 설정이 `false`인 경우 kubelet과 Containerd가 서로 다른 cgroup 드라이버를 사용하게 되어 노드 불안정이 발생합니다.
```bash
containerd config default > /etc/containerd/config.toml
sed -i -E 's/^(\s*SystemdCgroup\s*=\s*)false/\1true/' /etc/containerd/config.toml
systemctl restart containerd
systemctl enable containerd
```

**GitLab Registry 신뢰 등록**

Self-hosted GitLab Registry는 자체 서명 CA 인증서를 사용합니다. Containerd가 해당 레지스트리에서 이미지를 pull하려면 CA 인증서를 명시적으로 신뢰 등록해야 합니다.
```
/etc/containerd/certs.d/
  192.168.x.x:5050/
    ca.crt
    hosts.toml
```

`hosts.toml` 설정을 통해 특정 레지스트리 호스트에 대한 CA 인증서를 지정합니다. 설정 적용 후 Containerd를 재시작합니다.

</details>

<details>
<summary><b>6. kubeadm / kubelet / kubectl 설치</b></summary>

Kubernetes v1.29 바이너리를 공식 패키지 저장소(`pkgs.k8s.io`)에서 설치합니다.

| 바이너리 | 역할 |
|---------|------|
| `kubeadm` | 클러스터 초기화 및 노드 조인 도구 |
| `kubelet` | 각 노드에서 Pod를 실행·관리하는 에이전트 |
| `kubectl` | 클러스터 제어 CLI |

설치 후 `apt-mark hold`를 적용하여 시스템 업데이트 시 버전이 자동으로 변경되지 않도록 고정합니다. 클러스터를 구성하는 모든 노드의 버전이 일치해야 합니다.
```bash
apt-get install -y kubelet kubeadm kubectl
apt-mark hold kubelet kubeadm kubectl
```

</details>

---

## Control Plane 초기화

노드 공통 설정이 완료된 후, Control Plane에서 아래 스크립트로 클러스터를 초기화합니다.

**스크립트:** `phase0-preparation/setup-k8s-master.sh`
```
kubeadm init
  --apiserver-advertise-address=<MASTER_IP>
  --pod-network-cidr=10.244.0.0/16
```

초기화 완료 후 출력되는 `kubeadm join` 명령어를 각 Worker Node에서 실행하여 클러스터에 조인합니다. 스크립트는 join 명령어를 `join_command.sh` 파일로 저장합니다.

**Calico CNI 설치 순서**

Calico는 Tigera Operator 방식으로 설치합니다. Operator가 완전히 준비된 후에 Custom Resources를 적용해야 합니다. Operator Ready 상태 이전에 Custom Resources를 적용하면 CRD가 등록되지 않아 오류가 발생합니다.
```
1. Tigera Operator 배포
2. Operator Pod Ready 대기 (최대 120초)
3. Custom Resources 적용 (Pod CIDR 설정 포함)
```

Pod CIDR은 `kubeadm init` 시 지정한 값과 반드시 일치해야 합니다. 불일치 시 Pod 간 통신 오류가 발생합니다.

---

## 설정 검증

노드 구성 완료 후 아래 항목으로 상태를 확인합니다.

| 항목 | 확인 명령어 |
|------|------------|
| Swap 상태 | `swapon --show` |
| Containerd 상태 | `systemctl is-active containerd` |
| 커널 모듈 로드 | `lsmod \| grep -E 'overlay\|br_netfilter'` |
| 노드 상태 | `kubectl get nodes` |
| CNI 동작 | `kubectl get pods -n calico-system` |