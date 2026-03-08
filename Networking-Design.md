# 네트워크 (Calico / MetalLB)

## 개요

본 문서는 온프레미스 클러스터의 네트워크 레이어를 구성하는 두 핵심 컴포넌트인 Calico와 MetalLB의 설계 의도, 설정 구조, 그리고 운영 중 발생한 트러블슈팅을 기록합니다.

| 컴포넌트 | 역할 | 버전 |
|---------|------|------|
| Calico | CNI, Pod 간 네트워크, NetworkPolicy 집행 | v3.27.0 |
| MetalLB | 온프레미스 LoadBalancer IP 할당 | v0.14.3 |

---

## Calico

### 선택 이유

쿠버네티스 CNI 플러그인은 기본적으로 Pod 간 라우팅만 제공합니다. NetworkPolicy를 실제로 집행하려면 이를 지원하는 CNI가 필요합니다. Calico는 NetworkPolicy를 완전히 지원하며 온프레미스 베어메탈 환경에서 안정성이 검증된 프로젝트입니다.

### 설치 방식

Calico는 Tigera Operator 방식으로 설치합니다. Operator가 Calico 컴포넌트의 라이프사이클을 관리하며, Custom Resources를 통해 IPPool 등 세부 설정을 선언적으로 관리합니다.
```
설치 순서:
1. Tigera Operator 배포
2. Operator Pod Ready 대기 (최대 120초)
3. Custom Resources 적용 (IPPool CIDR 설정)
```

Operator가 Ready 상태가 되기 전에 Custom Resources를 적용하면 CRD가 아직 등록되지 않아 오류가 발생합니다. 스크립트에서 `kubectl wait` 조건을 통해 이 순서를 보장합니다.

### CIDR 설정
```
Pod Network CIDR : 10.244.0.0/16
```

`kubeadm init` 시 지정한 `--pod-network-cidr` 값과 Calico Custom Resources의 IPPool CIDR이 반드시 일치해야 합니다. 불일치 시 Pod 간 통신 오류가 발생합니다.

---

### NetworkPolicy 설계

Calico가 제공하는 NetworkPolicy 집행 기능을 활용하여 서비스 간 통신을 최소 권한 원칙으로 제한합니다. NetworkPolicy는 Helm Chart의 `templates/network-policy.yaml`에 정의되어 있으며, `values.yaml`의 `networkPolicy.enabled` 플래그로 활성화합니다.

**기본 정책 구조**

<details>
<summary><b>1. 기본 차단 정책 (Default Deny)</b></summary>

모든 Pod의 인바운드·아웃바운드를 전면 차단하는 정책을 먼저 적용합니다. 이후 서비스별 정책에서 필요한 통신만 명시적으로 허용합니다.
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-policy
  namespace: boutique
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
```

</details>

<details>
<summary><b>2. 시스템 필수 정책</b></summary>

기본 차단 이후 클러스터 운영에 반드시 필요한 통신을 허용합니다.

| 정책 | 허용 대상 | 이유 |
|------|----------|------|
| `dns-egress-policy` | kube-system의 CoreDNS (UDP/TCP 53) | 서비스 이름 해석 |
| `monitoring-ingress-policy` | monitoring namespace의 Alloy | 메트릭 수집 |

</details>

<details>
<summary><b>3. 서비스별 통신 정책</b></summary>

각 서비스는 실제 호출 관계에 따라 Ingress/Egress를 개별 정의합니다. 호출하는 쪽과 호출받는 쪽 양방향을 모두 명시합니다.

| 서비스 | Ingress (받는 트래픽) | Egress (보내는 트래픽) |
|--------|---------------------|----------------------|
| frontend | ingress-nginx namespace | cartservice, checkoutservice, currencyservice, productcatalogservice, recommendationservice, shippingservice, adservice |
| checkoutservice | frontend | cartservice, currencyservice, emailservice, paymentservice, productcatalogservice, shippingservice |
| cartservice | frontend, checkoutservice | redis-cart |
| productcatalogservice | frontend, checkoutservice, recommendationservice | - |
| currencyservice | frontend, checkoutservice | - |
| paymentservice | checkoutservice | - |
| shippingservice | frontend, checkoutservice | - |
| redis-cart | cartservice | - |

</details>

---

## MetalLB

### 선택 이유

온프레미스 환경에서 `LoadBalancer` 타입 서비스를 생성하면 External IP가 `<pending>` 상태로 유지됩니다. 일반 이더넷 환경에서는 BGP 라우터 없이 L2 모드만으로 동작하는 MetalLB가 가장 적합합니다.

### 동작 방식 (L2 모드)

MetalLB는 ARP를 통해 지정된 IP 주소의 존재를 네트워크에 알립니다. 외부에서 해당 IP로 들어오는 트래픽은 MetalLB speaker가 실행 중인 노드로 유입되고, 이후 kube-proxy 규칙을 통해 서비스로 전달됩니다.
```
외부 클라이언트
  → ARP 응답 (MetalLB speaker)
  → MetalLB VIP (192.168.x.x)
  → Ingress-Nginx Controller
  → 서비스 ClusterIP
  → Pod
```

### IP Pool 구성

MetalLB는 `IPAddressPool`과 `L2Advertisement` 두 가지 CRD로 구성됩니다.
```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: pool-l2
  namespace: metallb-system
spec:
  addresses:
    - 192.168.x.x - 192.168.x.x  # 할당 가능 대역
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

IP Pool 설정 전 `setup-metallb-pool.sh`에서 Ping을 통해 대역 내 IP 충돌 여부를 검사합니다. 충돌이 감지되면 다른 대역을 입력하도록 중단합니다.

### IP 할당 설계

MetalLB IP Pool은 크기가 제한적이므로 `LoadBalancer` 타입 서비스를 최소화합니다. Ingress-Nginx Controller 하나만 VIP를 점유하고, 모든 애플리케이션 트래픽은 Ingress 규칙을 통해 라우팅합니다.

| 서비스 | 타입 | VIP 할당 |
|--------|------|---------|
| ingress-nginx-controller | LoadBalancer | 1개 점유 |
| frontend | ClusterIP | Ingress를 통해 노출 |
| 그 외 서비스 | ClusterIP | 클러스터 내부 전용 |

---

## 트러블슈팅

<details>
<summary><b>MetalLB IP 고갈 — frontend-external IP pending 문제</b></summary>

**현상**

`frontend-external` 서비스가 `LoadBalancer` 타입으로 생성되어, Ingress-Nginx Controller와 함께 2개의 VIP를 요구했습니다. MetalLB IP Pool에 IP가 1개만 남은 상황에서 한 서비스가 `<pending>` 상태로 유지되었습니다.

**원인**

Google Online Boutique 원본 매니페스트에는 `frontend-external`이 `LoadBalancer` 타입으로 정의되어 있습니다. Ingress-Nginx 기반 구조에서는 이 서비스가 불필요하게 VIP를 소비합니다.

**해결**

`frontend-external` 서비스를 `ClusterIP`로 변경했습니다. 외부 트래픽 진입은 Ingress-Nginx Controller의 VIP 하나로 통일합니다.

**최종 트래픽 흐름**
```
외부 브라우저
  → MetalLB VIP (192.168.x.x)
  → Ingress-Nginx Controller
  → Ingress 규칙 (host: boutique.com)
  → frontend ClusterIP
  → frontend Pod
```

</details>

---

## 설정 검증

| 항목 | 확인 명령어 |
|------|------------|
| Calico Pod 상태 | `kubectl get pods -n calico-system` |
| Node 상태 | `kubectl get nodes` |
| MetalLB Pod 상태 | `kubectl get pods -n metallb-system` |
| VIP 할당 확인 | `kubectl get svc -n ingress-nginx ingress-nginx-controller` |
| NetworkPolicy 목록 | `kubectl get networkpolicy -n boutique` |