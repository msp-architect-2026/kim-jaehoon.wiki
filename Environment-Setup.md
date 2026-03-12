<html>
<body>
<!--StartFragment--><html><head></head><body><h1>환경 구성 및 서비스 배치</h1>
<h2>개요</h2>
<p>이 페이지는 프로젝트의 물리적 인프라 구성과 Kubernetes 클러스터 위에 서비스가 어떻게 배치되는지를 설명한다.</p>
<p>온프레미스 베어메탈 환경에서 관리형 클라우드 서비스 없이 전체 스택을 직접 구축하는 것이 이 프로젝트의 핵심 전제다.</p>
<hr>
<h2>물리 환경 구성</h2>
<h3>서버 구성</h3>

역할 | OS | CPU | 메모리 | 용도
-- | -- | -- | -- | --
관리 서버 | Rocky Linux 9 | 8코어 | 14GB | GitLab EE, Prometheus, Loki, Grafana, Alertmanager (Docker Compose)
k8s-master | Ubuntu 22.04 LTS | 3코어 | 4GB | Kubernetes Control Plane
k8s-worker1 | Ubuntu 22.04 LTS | 2코어 | 4GB | 애플리케이션 파드
k8s-worker2 | Ubuntu 22.04 LTS | 2코어 | 4GB | 애플리케이션 파드


<p>minReplicas를 2로 설정하는 이유는 초기 배포 시점부터 양 워커 노드에 분산 배치되도록 강제하기 위해서다.
minReplicas가 1이면 스케일아웃 전까지 파드가 한 노드에만 존재하게 된다.</p>
<p>maxReplicas를 5에서 3으로 축소한 이유는 부하 테스트 결과에서 과도한 스케일아웃이 노드 OOM을 유발했기 때문이다.
서비스가 느려지는 것보다 서비스가 죽는 것이 더 나쁘다는 판단으로 안정성을 우선했다.</p>
<h3>PriorityClass — Eviction 우선순위</h3>
<p>메모리 압박 시 파드 Eviction 순서를 비즈니스 중요도에 따라 4계층으로 설계한다.</p>
<pre><code>boutique-critical   (1000) → frontend, cartservice, redis-cart,
                             checkoutservice, paymentservice, ingress-nginx
boutique-standard   (500)  → shippingservice
boutique-infrastructure (100) → Argo CD
boutique-observable (10)   → Alloy, kube-state-metrics
</code></pre>
<p>관측 도구가 가장 먼저 제거되도록 설계한 이유는 <strong>소비자 구매 플로우가 관측보다 우선</strong>이기 때문이다.
Alloy가 죽는 구간은 <code>kubectl logs --previous</code>로 엔지니어가 수동 보완한다.</p>
<hr>
<h2>redis-cart 영속화</h2>
<p>redis-cart는 기본적으로 in-memory 스토리지다.
파드가 재시작되면 장바구니 데이터가 전부 사라진다.</p>
<p>이를 방지하기 위해 워커 노드의 로컬 디스크를 PersistentVolume으로 연결한다.</p>
<pre><code>StorageClass: local-storage (WaitForFirstConsumer)
PersistentVolume: worker 노드 /data/redis-cart (1Gi)
PersistentVolumeClaim: redis-cart-pvc (boutique NS)
</code></pre>
<p><code>WaitForFirstConsumer</code> 바인딩 모드를 사용하는 이유는 파드가 스케줄링될 노드가 확정된 후에 PV를 바인딩해야 파드와 PV가 같은 노드에 위치하기 때문이다.</p>
<blockquote>
<p><strong>트레이드오프:</strong> local PV는 노드 종속성을 가진다. 해당 노드가 다운되면 redis-cart도 함께 중단된다.
프로덕션 환경에서는 Longhorn 또는 NFS 기반 StorageClass로 교체하여 노드 종속성을 제거해야 한다.</p>
</blockquote>
<hr>
<h2>관련 페이지</h2>
<ul>
<li>네트워크 설계 (MetalLB / Calico) → <a href="https://claude.ai/chat/Networking-Design">네트워크 (Calico / MetalLB)</a></li>
<li>트래픽 제어 (Ingress-Nginx) → <a href="https://claude.ai/chat/Traffic-Control">트래픽 제어 (Ingress-NGINX)</a></li>
<li>배포 파이프라인 → <a href="https://claude.ai/chat/CI-CD-Workflow">배포 파이프라인 (CI/CD)</a></li>
<li>부하 테스트 결과 → <a href="https://claude.ai/chat/Test-Results-Analysis">결과 및 분석</a></li>
</ul>
<hr>
<p><em>마지막 업데이트: 2026-03</em></p></body></html><!--EndFragment-->
</body>
</html># 환경 구성 및 서비스 배치

## 개요

이 페이지는 프로젝트의 물리적 인프라 구성과 Kubernetes 클러스터 위에 서비스가 어떻게 배치되는지를 설명한다.

온프레미스 베어메탈 환경에서 관리형 클라우드 서비스 없이 전체 스택을 직접 구축하는 것이 이 프로젝트의 핵심 전제다.

---

## 물리 환경 구성

### 서버 구성

| 역할 | OS | CPU | 메모리 | 용도 |
|---|---|---|---|---|
| 관리 서버 | Rocky Linux 9 | - | - | GitLab EE, Prometheus, Loki, Grafana, Alertmanager (Docker Compose) |
| k8s-master | Ubuntu 22.04 LTS | 3코어 | 4GB | Kubernetes Control Plane |
| k8s-worker1 | Ubuntu 22.04 LTS | 2코어 | 4GB | 애플리케이션 파드 |
| k8s-worker2 | Ubuntu 22.04 LTS | 2코어 | 4GB | 애플리케이션 파드 |

모든 노드는 VMware 기반 VM으로 구성되며, 브릿지 네트워크 모드로 운영한다.
브릿지 모드를 선택한 이유는 MetalLB L2 ARP 응답이 동일 L2 세그먼트 내에서 동작해야 하기 때문이다.

### 네트워크 구성

```
외부 클라이언트
  │
  ▼
<METALLB_VIP>          ← MetalLB L2 모드, Ingress-Nginx에 할당
  │
  ▼
Ingress-Nginx (ingress-nginx NS)
  │
  ▼
frontend ClusterIP (boutique NS)
  │
  ▼
각 마이크로서비스 (boutique NS)
```

관리 서버는 클러스터와 별도 서버로 분리되어 있다.
클러스터 장애 시에도 관측 데이터(메트릭/로그)가 보존되도록 하기 위한 설계다.

---

## Kubernetes 클러스터 구성

### 구성 도구

| 항목 | 선택 | 이유 |
|---|---|---|
| 클러스터 구성 | kubeadm | 관리형 서비스 없이 직접 제어 가능 |
| 컨테이너 런타임 | containerd | Kubernetes 권장 런타임, Docker 의존성 제거 |
| CNI | Calico (Tigera Operator) | NetworkPolicy 지원, Pod CIDR 유연한 설정 |
| 로드밸런서 | MetalLB v0.14.x (L2 모드) | 온프레미스 환경에서 외부 IP 할당 |
| Ingress | Ingress-Nginx | 단일 VIP로 트래픽 진입점 통일 |
| GitOps | Argo CD | Git 상태 → 클러스터 상태 자동 동기화 |

### 노드 사전 설정 항목

kubeadm으로 클러스터를 구성하기 전에 각 노드에 아래 설정이 완료되어야 한다.

| 항목 | 설정 값 | 이유 |
|---|---|---|
| Swap | 비활성화 | kubelet이 Swap 활성화 상태에서 동작 거부 |
| 방화벽 (UFW) | 비활성화 | 포트 제어를 iptables/Calico에 위임 |
| 커널 모듈 | overlay, br_netfilter | 컨테이너 네트워크 스택 필수 |
| sysctl | `net.ipv4.ip_forward=1`, `bridge-nf-call-iptables=1` | 브릿지 트래픽 iptables 처리 |
| 컨테이너 런타임 | containerd (SystemdCgroup=true) | Kubernetes cgroup 드라이버 일치 |
| Timezone | Asia/Seoul | 로그 타임스탬프 일관성 |

<details>
<summary>노드 설정 핵심 명령어</summary>

```bash
# Swap 비활성화 (영구)
swapoff -a
sed -i '/\sswap\s/s/^#\?/#/' /etc/fstab

# 커널 모듈
cat > /etc/modules-load.d/k8s.conf <<EOF
overlay
br_netfilter
EOF
modprobe overlay && modprobe br_netfilter

# sysctl
cat > /etc/sysctl.d/k8s.conf <<EOF
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sysctl --system

# containerd SystemdCgroup 활성화
containerd config default > /etc/containerd/config.toml
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
systemctl restart containerd
```

</details>

### 클러스터 초기화

마스터 노드에서 kubeadm init으로 클러스터를 초기화한다.
Pod CIDR은 Calico Tigera Operator의 IPPool CIDR과 반드시 일치해야 한다.

```bash
kubeadm init \
  --apiserver-advertise-address=<K8S_MASTER_IP> \
  --pod-network-cidr=10.244.0.0/16
```

초기화 완료 후 출력되는 `kubeadm join` 명령어를 각 워커 노드에서 실행하여 클러스터에 합류시킨다.

---

## 네임스페이스 구성

서비스의 역할과 보안 경계를 기준으로 네임스페이스를 분리한다.

| 네임스페이스 | 용도 | 주요 리소스 |
|---|---|---|
| `boutique` | 애플리케이션 서비스 | 10개 마이크로서비스, redis-cart, NetworkPolicy |
| `argocd` | GitOps 컨트롤러 | Argo CD, repo secret, Application CR |
| `ingress-nginx` | 트래픽 진입점 | Ingress-Nginx Controller, MetalLB VIP |
| `metallb-system` | L2 로드밸런서 | MetalLB Controller, Speaker DaemonSet |
| `monitoring` | 관측성 에이전트 | Alloy DaemonSet, kube-state-metrics, node-exporter |
| `kube-system` | 클러스터 시스템 | CoreDNS, metrics-server, Calico |

---

## 서비스 배치 구조

### 배포 대상 서비스

Google Online Boutique 10개 서비스 중 로드제너레이터(loadgenerator)를 제외한 10개를 배포한다.
부하 테스트 환경에서 리소스 압박 완화를 위해 adservice, emailservice, recommendationservice를 비활성화하고 7개 서비스를 운영했다.

| 서비스 | 언어 | 역할 | 비고 |
|---|---|---|---|
| frontend | Go | 웹 UI, API 게이트웨이 | 외부 트래픽 진입점 |
| productcatalogservice | Go | 상품 목록/상세 조회 | |
| currencyservice | Node.js | 통화 환산 | 싱글 스레드 이벤트 루프, CPU 민감 |
| cartservice | C# | 장바구니 관리 | Redis 세션 스토어 의존 |
| checkoutservice | Go | 결제 처리 (6개 서비스 직렬 호출) | 타임아웃 병목 주의 |
| paymentservice | Node.js | 결제 승인 | |
| shippingservice | Go | 배송비 계산 | |
| redis-cart | Redis | 장바구니 세션 스토리지 | PVC 영속화 적용 |
| recommendationservice | Python | 상품 추천 | 부하 테스트 시 비활성화 |
| adservice | Java | 광고 배너 | 부하 테스트 시 비활성화 |

### 파드 분산 전략

워커 노드 2대에 파드가 고르게 분산되도록 `topologySpreadConstraints`를 적용한다.

```yaml
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels:
        app: <service-name>
```

`DoNotSchedule`을 선택한 이유는 `ScheduleAnyway`를 사용했을 때 HPA 스케일아웃 파드가 한 노드에 집중 배정되어 노드 OOM이 발생했기 때문이다 (1차 부하 테스트 참고).

단, 이 설정은 노드 1대 장애 시 나머지 노드로의 failover를 막는 트레이드오프가 있다.
워커 노드 2대 환경에서는 OOM 방지와 장애 failover를 동시에 만족할 수 없다. 근본 해결은 워커 노드 증설이다.

### HPA 설정

트래픽 집중 서비스에 HPA(Horizontal Pod Autoscaler)를 적용한다.

| 서비스 | minReplicas | maxReplicas | CPU 임계치 |
|---|---|---|---|
| frontend | 2 | 3 | 60% |
| currencyservice | 2 | 3 | 60% |
| productcatalogservice | 2 | 3 | 60% |
| cartservice | 1 | 3 | 60% |
| shippingservice | 1 | 3 | 60% |

minReplicas를 2로 설정하는 이유는 초기 배포 시점부터 양 워커 노드에 분산 배치되도록 강제하기 위해서다.
minReplicas가 1이면 스케일아웃 전까지 파드가 한 노드에만 존재하게 된다.

maxReplicas를 5에서 3으로 축소한 이유는 부하 테스트 결과에서 과도한 스케일아웃이 노드 OOM을 유발했기 때문이다.
서비스가 느려지는 것보다 서비스가 죽는 것이 더 나쁘다는 판단으로 안정성을 우선했다.

### PriorityClass — Eviction 우선순위

메모리 압박 시 파드 Eviction 순서를 비즈니스 중요도에 따라 4계층으로 설계한다.

```
boutique-critical   (1000) → frontend, cartservice, redis-cart,
                             checkoutservice, paymentservice, ingress-nginx
boutique-standard   (500)  → shippingservice
boutique-infrastructure (100) → Argo CD
boutique-observable (10)   → Alloy, kube-state-metrics
```

관측 도구가 가장 먼저 제거되도록 설계한 이유는 **소비자 구매 플로우가 관측보다 우선**이기 때문이다.
Alloy가 죽는 구간은 `kubectl logs --previous`로 엔지니어가 수동 보완한다.

---

## redis-cart 영속화

redis-cart는 기본적으로 in-memory 스토리지다.
파드가 재시작되면 장바구니 데이터가 전부 사라진다.

이를 방지하기 위해 워커 노드의 로컬 디스크를 PersistentVolume으로 연결한다.

```
StorageClass: local-storage (WaitForFirstConsumer)
PersistentVolume: worker 노드 /data/redis-cart (1Gi)
PersistentVolumeClaim: redis-cart-pvc (boutique NS)
```

`WaitForFirstConsumer` 바인딩 모드를 사용하는 이유는 파드가 스케줄링될 노드가 확정된 후에 PV를 바인딩해야 파드와 PV가 같은 노드에 위치하기 때문이다.

> **트레이드오프:** local PV는 노드 종속성을 가진다. 해당 노드가 다운되면 redis-cart도 함께 중단된다.
> 프로덕션 환경에서는 Longhorn 또는 NFS 기반 StorageClass로 교체하여 노드 종속성을 제거해야 한다.

---

## 관련 페이지

- 네트워크 설계 (MetalLB / Calico) → [[네트워크 (Calico / MetalLB)](https://claude.ai/chat/Networking-Design)](Networking-Design)
- 트래픽 제어 (Ingress-Nginx) → [[트래픽 제어 (Ingress-NGINX)](https://claude.ai/chat/Traffic-Control)](Traffic-Control)
- 배포 파이프라인 → [[배포 파이프라인 (CI/CD)](https://claude.ai/chat/CI-CD-Workflow)](CI-CD-Workflow)
- 부하 테스트 결과 → [[결과 및 분석](https://claude.ai/chat/Test-Results-Analysis)](Test-Results-Analysis)

---

*마지막 업데이트: 2026-03*