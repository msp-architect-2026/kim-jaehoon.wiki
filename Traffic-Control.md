# 트래픽 제어 (Ingress-NGINX)

## 개요

본 문서는 외부 트래픽이 클러스터 내부 서비스까지 도달하는 전체 흐름과, 이를 제어하는 Ingress-NGINX의 설계 구조를 기록합니다.

**트래픽 흐름 요약**
```
외부 브라우저
  → MetalLB VIP (192.168.x.x)
  → Ingress-NGINX Controller
  → Ingress 규칙 (host: boutique.com)
  → frontend ClusterIP :80
  → frontend Pod :8080
```

---

## Ingress-NGINX Controller

### 설치 구성

Helm을 통해 설치하며, `values.yaml`에서 Controller의 리소스·스케일링·배치 정책을 정의합니다.
```yaml
controller:
  autoscaling:
    enabled: true
    minReplicas: 2
    maxReplicas: 5
    targetCPUUtilizationPercentage: 50
    targetMemoryUtilizationPercentage: 50
  resources:
    requests:
      cpu: 100m
      memory: 90Mi
    limits:
      cpu: 500m
      memory: 256Mi
  service:
    type: LoadBalancer
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchLabels:
              app.kubernetes.io/name: ingress-nginx
          topologyKey: kubernetes.io/hostname
```

**설계 의도**

| 항목 | 설정값 | 이유 |
|------|--------|------|
| `service.type` | LoadBalancer | MetalLB로부터 VIP를 할당받기 위한 조건 |
| HPA `minReplicas` | 2 | 단일 노드 장애 시에도 트래픽 처리 지속 |
| HPA `maxReplicas` | 5 | 부하 증가 시 자동 확장 |
| CPU/Memory target | 50% | 리소스 포화 전 선제 스케일 아웃 |
| `podAntiAffinity` | required | Controller 2개 이상이 반드시 다른 노드에 배치되도록 강제 |

`replicaCount`를 직접 지정하지 않고 HPA에 위임합니다. HPA가 스케일링 기준을 계산하려면 `resources.requests`가 반드시 정의되어 있어야 합니다.

`podAntiAffinity`를 `required`로 설정했기 때문에 워커 노드가 2대인 환경에서 `maxReplicas`는 실질적으로 노드 수에 의해 제한됩니다.

---

## Ingress 리소스

Ingress 리소스는 Helm Chart의 `templates/ingress.yaml`에 정의되어 있으며, `values.yaml`의 `ingress` 섹션으로 제어합니다.
```yaml
ingress:
  enabled: true
  className: nginx
  host: boutique.com
  tls:
    enabled: true
    secretName: boutique-tls-secret
```

**생성되는 Ingress 규칙**
```
host: boutique.com
  → /  →  frontend:80
```

TLS가 활성화된 경우 HTTP 요청은 HTTPS로 리다이렉트됩니다. TLS 인증서는 `boutique-tls-secret` Secret으로 관리합니다.

---

## NetworkPolicy 연동

Ingress-NGINX Controller에서 frontend Pod으로의 트래픽은 NetworkPolicy에서 명시적으로 허용해야 합니다. `default-deny-policy`로 전체 트래픽이 차단된 상태이므로, frontend의 Ingress 정책에 `ingress-nginx` namespace를 허용 소스로 지정합니다.
```yaml
# frontend-policy (Ingress 방향)
ingress:
  - from:
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: ingress-nginx
    ports:
      - protocol: TCP
        port: 8080
```

NetworkPolicy와 Ingress 리소스가 모두 올바르게 구성되어야 외부 트래픽이 frontend Pod까지 정상적으로 도달합니다.

---

## 컴포넌트 의존 관계
```
MetalLB IP Pool
  └─ Ingress-NGINX Controller (LoadBalancer)
       └─ VIP 할당
            └─ Ingress 리소스 (host 기반 라우팅)
                 └─ frontend Service (ClusterIP)
                      └─ frontend Pod

Calico NetworkPolicy
  └─ ingress-nginx namespace → frontend :8080 허용
```

MetalLB → Ingress-NGINX → Ingress → NetworkPolicy → Service → Pod 순으로 각 레이어가 모두 정상 동작해야 최종적으로 트래픽이 전달됩니다. 어느 한 레이어에 문제가 있어도 외부 접근이 차단됩니다.

---

## 설정 검증

| 항목 | 확인 명령어 |
|------|------------|
| Controller VIP 할당 확인 | `kubectl get svc -n ingress-nginx ingress-nginx-controller` |
| Controller Pod 배치 확인 | `kubectl get pods -n ingress-nginx -o wide` |
| Ingress 규칙 확인 | `kubectl get ingress -n boutique` |
| 라우팅 테스트 | `curl -H "Host: boutique.com" http://192.168.x.x/` |