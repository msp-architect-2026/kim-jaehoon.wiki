# 보안 정책 (RBAC / NetworkPolicy)

## 개요

본 문서는 클러스터와 애플리케이션 레이어에 적용된 보안 정책 전체를 기록합니다. 보안 정책은 네트워크 격리, 컨테이너 실행 권한 제한, 서비스 계정 격리, 레지스트리 인증, 전송 암호화의 다섯 가지 레이어로 구성됩니다.

| 레이어 | 적용 수단 | 범위 |
|--------|----------|------|
| 네트워크 격리 | NetworkPolicy | 서비스 간 통신 최소 권한 |
| 컨테이너 권한 | Pod / Container SecurityContext | 프로세스 실행 권한 제한 |
| 서비스 계정 | ServiceAccount | 서비스별 ID 격리 |
| 레지스트리 인증 | imagePullSecrets | Self-hosted Registry 접근 제어 |
| 전송 암호화 | TLS (Ingress) | 외부 트래픽 암호화 |

---

## NetworkPolicy

### 설계 원칙

기본적으로 모든 트래픽을 차단하고, 실제 호출 관계가 있는 서비스 쌍에만 명시적으로 통신을 허용합니다. 허용되지 않은 경로로의 접근은 Calico가 패킷 수준에서 차단합니다.
```
Default Deny (전체 차단)
  → 시스템 필수 허용 (DNS, 모니터링)
  → 서비스별 통신 허용 (실제 호출 관계만)
```

### 1. 기본 차단 정책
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

`boutique` namespace의 모든 Pod에 대해 인바운드·아웃바운드를 전면 차단합니다. 이후 정책에서 허용하지 않은 모든 통신은 이 정책에 의해 차단됩니다.

### 2. 시스템 필수 정책

<details>
<summary><b>DNS Egress 허용</b></summary>

기본 차단 상태에서는 Pod이 서비스 이름을 IP로 해석할 수 없습니다. `kube-system` namespace의 CoreDNS에 대한 아웃바운드를 허용합니다.
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: dns-egress-policy
  namespace: boutique
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

</details>

<details>
<summary><b>모니터링 Ingress 허용</b></summary>

`monitoring` namespace의 Grafana Alloy가 각 Pod에서 메트릭을 수집할 수 있도록 인바운드를 허용합니다. 특정 포트를 지정하지 않고 namespace 단위로 허용하여, 서비스별로 다른 메트릭 포트에 유연하게 대응합니다.
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: monitoring-ingress-policy
  namespace: boutique
spec:
  podSelector: {}
  policyTypes: [Ingress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: monitoring
```

</details>

### 3. 서비스 간 통신 정책

각 서비스는 실제 호출 관계에 따라 Ingress/Egress를 개별 정의합니다. 호출하는 쪽의 Egress와 호출받는 쪽의 Ingress를 모두 명시해야 통신이 허용됩니다.

**서비스 호출 관계도**
```
ingress-nginx
  └─▶ frontend :8080
        ├─▶ cartservice :7070
        │     └─▶ redis-cart :6379
        ├─▶ checkoutservice :5050
        │     ├─▶ cartservice :7070
        │     ├─▶ currencyservice :7000
        │     ├─▶ paymentservice :50051
        │     ├─▶ productcatalogservice :3550
        │     └─▶ shippingservice :50051
        ├─▶ currencyservice :7000
        ├─▶ productcatalogservice :3550
        └─▶ shippingservice :50051
```

**서비스별 허용 정책 요약**

| 서비스 | 허용 Ingress 소스 | 허용 Egress 대상 |
|--------|-----------------|----------------|
| frontend | ingress-nginx namespace | cartservice, checkoutservice, currencyservice, productcatalogservice, shippingservice |
| checkoutservice | frontend | cartservice, currencyservice, paymentservice, productcatalogservice, shippingservice |
| cartservice | frontend, checkoutservice | redis-cart |
| currencyservice | frontend, checkoutservice | - |
| paymentservice | checkoutservice | - |
| productcatalogservice | frontend, checkoutservice | - |
| shippingservice | frontend, checkoutservice | - |
| redis-cart | cartservice | - |

---

## 컨테이너 보안 컨텍스트

### Pod Security Context

`values.yaml`의 `securityContext` 항목이 없는 서비스에는 Helm helper(`boutique.podSecurityContext`)를 통해 공통 Pod 보안 설정이 적용됩니다. frontend는 값을 직접 정의하여 동일한 설정을 명시적으로 적용합니다.
```yaml
# frontend securityContext (values.yaml)
securityContext:
  fsGroup: 1000
  runAsGroup: 1000
  runAsNonRoot: true
  runAsUser: 1000
```

| 설정 | 값 | 효과 |
|------|-----|------|
| `runAsNonRoot` | true | root 권한으로 컨테이너 실행 차단 |
| `runAsUser` | 1000 | UID 1000으로 프로세스 실행 |
| `runAsGroup` | 1000 | GID 1000으로 프로세스 실행 |
| `fsGroup` | 1000 | 마운트된 볼륨의 그룹 소유권 설정 |

### Container Security Context

모든 컨테이너에 Helm helper(`boutique.containerSecurityContext`)를 통해 공통 컨테이너 보안 설정이 적용됩니다.
```yaml
securityContext:
  allowPrivilegeEscalation: false
  privileged: false
  readOnlyRootFilesystem: true
  capabilities:
    drop:
      - ALL
```

| 설정 | 효과 |
|------|------|
| `allowPrivilegeEscalation: false` | setuid 바이너리 실행, sudo 등을 통한 권한 상승 차단 |
| `privileged: false` | 호스트 커널에 대한 직접 접근 차단 |
| `readOnlyRootFilesystem: true` | 컨테이너 루트 파일시스템 쓰기 차단. 런타임 파일 변조 방지 |
| `capabilities: drop ALL` | 컨테이너에 부여된 모든 Linux Capability 제거 |

`readOnlyRootFilesystem: true`가 적용된 상태에서 쓰기가 필요한 경우 명시적으로 볼륨을 마운트해야 합니다. redis-cart가 `/data` 경로에 `emptyDir` 볼륨을 마운트하는 것이 이 이유입니다.
```yaml
# redis-cart (values.yaml)
volumeMounts:
  - mountPath: /data
    name: redis-data
volumes:
  - name: redis-data
    emptyDir: {}
```

---

## ServiceAccount 격리

각 서비스는 독립적인 ServiceAccount를 가집니다. 서비스가 탈취되더라도 해당 SA의 권한 범위 내로 피해를 제한합니다.
```yaml
# serviceaccount.yaml (Helm template)
{{- range $svcName, $svc := .Values.services }}
{{- if and $svc.enabled (ne (toString (dig "createServiceAccount" "true" $svc)) "false") }}
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: {{ $svcName }}
  namespace: {{ $.Values.global.namespace }}
{{- end }}
{{- end }}
```

`createServiceAccount` 플래그가 명시적으로 `false`인 경우 SA를 생성하지 않습니다. redis-cart는 외부 서비스가 아닌 내부 캐시 역할이므로 SA를 생성하지 않습니다.

| 서비스 | ServiceAccount | 이유 |
|--------|---------------|------|
| 각 애플리케이션 서비스 | 서비스명과 동일한 SA | 서비스별 권한 격리 |
| redis-cart | 미생성 (`createServiceAccount: false`) | 내부 캐시, SA 불필요 |

---

## 레지스트리 인증

Self-hosted GitLab Registry에서 이미지를 pull하려면 인증이 필요합니다. `imagePullSecrets`를 통해 Registry 접근 자격증명을 모든 Pod에 주입합니다.
```yaml
# values.yaml
global:
  imagePullSecrets:
    - name: gitlab-regcred
```

`gitlab-regcred` Secret은 클러스터 구성 시 `boutique` namespace에 미리 생성됩니다. Deployment에서 `global.imagePullSecrets`를 참조하여 모든 서비스에 일괄 적용합니다.

---

## 전송 암호화 (TLS)

외부에서 클러스터로 진입하는 트래픽은 Ingress-NGINX에서 TLS를 종료합니다.
```yaml
# values.yaml
ingress:
  tls:
    enabled: true
    secretName: boutique-tls-secret
```

TLS 인증서는 `boutique-tls-secret` Secret에 저장되며, Ingress-NGINX가 이를 참조하여 클라이언트와의 암호화 세션을 처리합니다. 클러스터 내부 서비스 간 통신은 NetworkPolicy로 접근을 제한한 후 평문으로 처리합니다.

---

## 보안 정책 레이어 요약
```
외부 트래픽
  → TLS 종료 (Ingress-NGINX)
      → NetworkPolicy (ingress-nginx → frontend 허용)
          → Pod SecurityContext (runAsNonRoot, UID 1000)
          → Container SecurityContext (drop ALL caps, readOnly FS)
          → ServiceAccount (서비스별 격리)
          → imagePullSecrets (Registry 인증)
              → 서비스 간 통신
                  → NetworkPolicy (호출 관계만 허용)
                  → DNS Egress (CoreDNS만 허용)
```