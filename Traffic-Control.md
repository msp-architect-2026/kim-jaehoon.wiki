# 트래픽 제어 (Ingress-NGINX)

## 개요

본 문서는 외부 트래픽이 클러스터 내부 서비스까지 도달하는 전체 흐름과, 이를 제어하는 Ingress-NGINX의 설계 구조 및 각 설정의 선택 근거를 기록합니다.

**트래픽 흐름 요약**
```
외부 브라우저
  → MetalLB VIP (192.168.x.x) : 80 / 443
  → Ingress-NGINX Controller Pod
  → TLS 종료 (443 → 80 내부 처리)
  → Ingress 규칙 매핑 (host: boutique.com)
  → frontend Service ClusterIP :80
  → frontend Pod :8080
```

---

## Ingress-NGINX 내부 동작 원리

Ingress-NGINX는 쿠버네티스 Ingress 리소스를 감시하여 NGINX 설정 파일(`nginx.conf`)을 자동으로 생성하고 리로드하는 컨트롤러입니다.
```
Ingress 리소스 생성 / 변경
  → Ingress-NGINX Controller (Watch)
  → nginx.conf 재생성
  → NGINX 프로세스 리로드 (무중단)
  → 이후 트래픽부터 새 설정 적용
```

L4 로드밸런서인 MetalLB가 VIP로 들어온 패킷을 노드까지 전달하면, 그 이후부터는 Ingress-NGINX가 L7 수준에서 Host 헤더와 경로를 기준으로 라우팅을 결정합니다. 이 구조 덕분에 VIP 하나로 여러 서비스를 Host 기반으로 구분하여 노출할 수 있습니다.

| 레이어 | 담당 컴포넌트 | 처리 내용 |
|--------|-------------|----------|
| L2 | MetalLB | ARP 응답, VIP로 패킷 유입 |
| L4 | kube-proxy | 노드 → Controller Pod으로 패킷 전달 |
| L7 | Ingress-NGINX | Host / Path 기반 라우팅, TLS 종료 |

---

## Controller 설치 구성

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

---

## HPA + podAntiAffinity 설계 분석

### HPA 단독으로는 가용성을 보장하지 못한다

HPA는 부하에 따라 Pod 수를 조절하지만, 스케줄링 위치를 제어하지는 않습니다. `minReplicas: 2`로 설정해도 두 Pod이 같은 노드에 배치될 수 있으며, 해당 노드 장애 시 두 Pod이 동시에 종료됩니다. 이 경우 VIP는 살아 있어도 실제로 트래픽을 처리할 수 있는 Controller Pod이 없게 됩니다.

### podAntiAffinity required로 배치를 강제한다

`requiredDuringSchedulingIgnoredDuringExecution`은 조건을 만족하는 노드가 없으면 Pod을 아예 스케줄하지 않습니다. 두 Controller Pod이 반드시 서로 다른 노드에 배치되도록 강제하여, 단일 노드 장애 시에도 나머지 노드의 Controller가 트래픽을 처리할 수 있습니다.

### 2노드 환경에서의 실질적 상한

`required` 조건이 적용된 상태에서 워커 노드가 2대이므로, Controller Pod은 최대 2개까지만 스케줄 가능합니다. `maxReplicas: 5`로 설정되어 있지만 실제 동작 상한은 노드 수인 2입니다. 노드를 추가하지 않는 한 HPA가 2개를 초과하여 스케일 아웃하려 해도 Pending 상태가 됩니다.
```
minReplicas: 2  →  워커 노드 2대에 각 1개 배치 (정상)
maxReplicas: 5  →  실질 상한은 워커 노드 수 (2)
                   초과 요청 시 Pending 발생
```

`replicaCount`를 직접 지정하지 않고 HPA에 위임하며, HPA가 스케일링 기준을 계산하려면 `resources.requests`가 반드시 정의되어 있어야 합니다.

---

## TLS 종료 처리 흐름

TLS 종료는 Ingress-NGINX Controller에서 처리됩니다. Controller가 인증서를 보유하고 클라이언트와의 암호화 세션을 직접 처리하며, 내부 서비스로는 평문 HTTP로 전달합니다.
```
클라이언트 ──HTTPS(443)──▶ Ingress-NGINX (TLS 종료)
                                  │
                           인증서 검증 (boutique-tls-secret)
                                  │
                          ──HTTP(80)──▶ frontend Service
```

Ingress 리소스에서 TLS 섹션을 정의하면 Ingress-NGINX가 해당 Secret에서 인증서를 읽어 NGINX 설정에 자동으로 반영합니다.
```yaml
ingress:
  enabled: true
  className: nginx
  host: boutique.com
  tls:
    enabled: true
    secretName: boutique-tls-secret
```

TLS가 활성화되면 HTTP(80)으로 들어오는 요청은 자동으로 HTTPS(443)로 리다이렉트됩니다. 내부 서비스 간 통신은 클러스터 내부 네트워크를 사용하므로 별도의 TLS 설정 없이 평문으로 처리합니다.

---

## MetalLB L2 모드의 단일 진입점 구조와 한계

### 구조

MetalLB L2 모드에서 VIP는 특정 노드 하나의 NIC에 바인딩됩니다. 외부에서 VIP로 들어오는 트래픽은 해당 노드를 통해서만 진입하며, 이후 kube-proxy 규칙에 따라 실제 Controller Pod으로 전달됩니다.
```
외부 트래픽
  → ARP 응답 노드 (MetalLB speaker가 선출한 노드)
  → kube-proxy DNAT
  → Controller Pod (어느 노드에든 있을 수 있음)
```

### 한계: 단일 진입 노드

VIP를 점유한 노드가 장애가 나면 MetalLB는 다른 노드의 speaker가 ARP를 재응답하도록 페일오버를 수행합니다. 이 과정에서 수 초의 트래픽 단절이 발생할 수 있습니다. BGP 모드와 달리 L2 모드는 모든 트래픽이 단일 노드를 통해 유입되는 구조이므로, 해당 노드의 대역폭이 실질적인 처리량 상한이 됩니다.

| 항목 | L2 모드 | BGP 모드 |
|------|---------|---------|
| 라우터 요구 | 없음 | BGP 라우터 필요 |
| 트래픽 분산 | 단일 노드 유입 | 다중 노드 직접 유입 |
| 페일오버 | ARP 재응답 (수 초 소요) | 라우팅 테이블 업데이트 |
| 온프레미스 일반 환경 적합성 | 높음 | 낮음 |

본 프로젝트 환경은 BGP 라우터가 없는 일반 이더넷 환경이므로 L2 모드를 선택했습니다. 단일 진입점 한계는 인지하고 있으나, 소규모 랩 환경에서는 허용 가능한 트레이드오프로 판단했습니다.

---

## NetworkPolicy 연동

`default-deny-policy`로 전체 트래픽이 기본 차단된 상태이므로, Ingress-NGINX에서 frontend로의 트래픽을 명시적으로 허용해야 합니다.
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

Ingress 리소스 설정만으로는 충분하지 않습니다. NetworkPolicy에서 `ingress-nginx` namespace를 허용 소스로 지정하지 않으면, Ingress-NGINX가 라우팅을 결정해도 실제 패킷이 frontend Pod에 도달하지 못합니다.

---

## 컴포넌트 의존 관계
```
MetalLB IP Pool
  └─ Ingress-NGINX Controller (LoadBalancer → VIP 할당)
       └─ HPA (minReplicas: 2 / maxReplicas: 실질 2)
       └─ podAntiAffinity (노드별 1개 강제)
            └─ Ingress 리소스 (host: boutique.com → frontend:80)
                 └─ TLS 종료 (boutique-tls-secret)
                      └─ NetworkPolicy (ingress-nginx ns 허용)
                           └─ frontend Pod :8080
```

---

## 설정 검증

| 항목 | 확인 명령어 |
|------|------------|
| Controller VIP 할당 확인 | `kubectl get svc -n ingress-nginx ingress-nginx-controller` |
| Controller Pod 노드 배치 확인 | `kubectl get pods -n ingress-nginx -o wide` |
| HPA 상태 확인 | `kubectl get hpa -n ingress-nginx` |
| Ingress 규칙 확인 | `kubectl get ingress -n boutique` |
| TLS Secret 확인 | `kubectl get secret boutique-tls-secret -n boutique` |
| HTTP → HTTPS 리다이렉트 | `curl -v http://192.168.x.x/ -H "Host: boutique.com"` |
| HTTPS 접근 테스트 | `curl -vk https://192.168.x.x/ -H "Host: boutique.com"` |