# 네트워크 토폴로지

## 전체 네트워크 구성도

```
인터넷 / 외부 클라이언트
        │
        │ 192.168.x.0/24 (학교 L2 네트워크)
        │
┌───────┼─────────────────────────────────────────────────────┐
│  L2 스위치 (학교 네트워크)                                    │
│       │                                                      │
│  ┌────┴──────────┐    ┌──────────────────────────────────┐  │
│  │  관리 서버     │    │       Kubernetes Cluster          │  │
│  │  Rocky Linux 9│    │                                  │  │
│  │               │    │  <K8S_MASTER_IP>  (k8s-master)   │  │
│  │  GitLab  :443 │    │  <K8S_WORKER1_IP> (k8s-worker1)  │  │
│  │  Prometheus   │◄───│  <K8S_WORKER2_IP> (k8s-worker2)  │  │
│  │  Loki         │    │                                  │  │
│  │  Grafana      │    │  <METALLB_VIP> (ingress-nginx)   │  │
│  │  Alertmanager │    │  ← MetalLB L2 ARP 응답           │  │
│  └───────────────┘    └──────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

모든 VM은 브릿지 네트워크 모드로 동일한 L2 세그먼트에 위치한다.
MetalLB L2 모드는 동일 L2 세그먼트 내에서 ARP 응답으로 VIP를 광고하기 때문에
브릿지 모드가 필수 조건이다. NAT 모드에서는 ARP 광고가 외부에 전달되지 않아
VIP 할당이 동작하지 않는다.

---

## 트래픽 흐름 (외부 → 파드)

```
외부 클라이언트 (브라우저)
  │
  │ HTTP/HTTPS 요청
  ▼
<METALLB_VIP>
  │ MetalLB Speaker가 ARP 응답으로 VIP 보유
  │ 실제 패킷은 VIP를 보유한 워커 노드로 전달
  ▼
Ingress-Nginx Controller (ingress-nginx NS)
  │ Host 헤더 / Path 기반 라우팅
  │ TLS Termination (HTTPS → HTTP)
  ▼
frontend Service (ClusterIP, boutique NS)
  │ kube-proxy iptables 규칙으로 파드 선택
  ▼
frontend Pod (Go, 8080)
  │ 내부 gRPC / HTTP 호출
  ▼
productcatalog / cartservice / currency / ... (ClusterIP)
```

### frontend-external 처리

upstream Google Online Boutique 매니페스트는 `frontend-external`을 `LoadBalancer` 타입으로 정의한다.
이 프로젝트에서는 단일 VIP(MetalLB)를 Ingress-Nginx에만 할당하는 구조이므로
`frontend-external`을 `ClusterIP`로 패치하여 MetalLB IP 고갈을 방지한다.

```
[변경 전] frontend-external: LoadBalancer → MetalLB VIP 추가 요구
[변경 후] frontend-external: ClusterIP    → VIP 사용 안 함, Ingress로 통일
```

---

## IP 주소 체계

| 대역 | 용도 |
|---|---|
| 192.168.x.0/24 | 학교 물리 네트워크 (노드 호스트 IP) |
| 10.244.0.0/16 | Pod Network (Calico IPPool) |
| 10.96.0.0/12 | Service Network (ClusterIP, kube-proxy) |
| `<METALLB_VIP>` | MetalLB L2 VIP (ingress-nginx-controller) |

Pod CIDR과 Calico IPPool CIDR은 반드시 일치해야 한다.
`kubeadm init --pod-network-cidr=10.244.0.0/16`과
Calico `custom-resources.yaml`의 `cidr` 값을 동일하게 설정하지 않으면
파드 간 통신이 차단된다.

---

## 컴포넌트별 네트워크 역할

### MetalLB (L2 모드)

MetalLB는 온프레미스 환경에서 `LoadBalancer` 타입 Service에 외부 IP를 할당한다.
L2 모드에서는 Speaker DaemonSet이 각 노드에서 실행되며,
VIP를 보유한 노드가 ARP 요청에 응답한다.

```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: pool-l2
  namespace: metallb-system
spec:
  addresses:
    - <METALLB_VIP>/32
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: l2adv
  namespace: metallb-system
spec:
  ipAddressPools:
    - pool-l2
```

L2 모드의 한계는 VIP 리더 노드 장애 시 ARP 캐시 갱신 지연이 발생한다는 점이다.
새 노드가 ARP 갱신 패킷을 전송하더라도 클라이언트 캐시가 남아있으면
일정 시간 동안 트래픽이 죽은 노드로 향한다. (→ [TS-03 참고](Troubleshooting-Archive#ts-03))

### Calico CNI

Calico는 Pod 간 네트워크를 구성하고 NetworkPolicy를 강제한다.
Tigera Operator 방식으로 설치하며, IPPool CIDR은 Pod CIDR과 동일하게 설정한다.

Calico가 없으면 파드에 IP가 할당되지 않아 클러스터가 동작하지 않는다.
NetworkPolicy 없이는 모든 네임스페이스 간 트래픽이 허용되어
`boutique` 네임스페이스 내 서비스가 `argocd`, `monitoring` 등에 직접 접근 가능해진다.

### Ingress-Nginx

단일 VIP로 모든 외부 트래픽을 수신하는 진입점이다.
`boutique-ingress` Ingress 리소스가 `/` 경로를 `frontend` Service로 라우팅한다.

```yaml
spec:
  rules:
    - host: boutique.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80
```

### 관리 서버 ↔ 클러스터 통신

Alloy DaemonSet이 클러스터 내부에서 메트릭과 로그를 수집하여
관리 서버의 Prometheus / Loki로 push한다.

```
클러스터 내부 (Alloy)
  │ prometheus.remote_write → http://<MANAGEMENT_SERVER>:9090/api/v1/write
  │ loki.write              → http://<MANAGEMENT_SERVER>:3100/loki/api/v1/push
  ▼
관리 서버 (Prometheus, Loki)
```

이 방향은 **클러스터 → 관리 서버 단방향 push**다.
관리 서버가 클러스터 내부를 scrape하는 pull 방식이 아니기 때문에
방화벽이나 NetworkPolicy 설정 없이도 동작한다.

---

## NetworkPolicy 구조

`boutique` 네임스페이스는 기본 전체 차단 후 필요한 트래픽만 허용하는 방식으로 운영한다.

```
[기본 정책] default-deny → 모든 Ingress/Egress 차단

[허용 규칙]
  dns-egress-policy       → CoreDNS(kube-system:53) UDP/TCP 허용
  monitoring-ingress-policy → monitoring NS에서의 Ingress 허용 (Alloy scrape)
  frontend-policy         → ingress-nginx NS에서 Ingress, 각 서비스로 Egress
  각 서비스 정책           → 호출 관계에 따라 Ingress/Egress 개별 허용
```

NetworkPolicy 상세 설계는 [보안 정책](Security-Policies) 페이지에서 확인할 수 있다.

---

## 관련 페이지

- MetalLB Stale ARP 장애 → [트러블슈팅 아카이브 TS-03](Troubleshooting-Archive#ts-03)
- NetworkPolicy 상세 → [보안 정책](Security-Policies)
- Ingress TLS 설정 → [트래픽 제어 (Ingress-NGINX)](Traffic-Control)

---

*마지막 업데이트: 2026-03*
