# 트러블슈팅 기록

> 포트폴리오 목적으로 구조적 이해가 필요했던 이슈만 기록합니다.  
> 단순 설정 실수(오타, 권한 누락 등)는 제외했습니다.

### 환경 변수 범례

문서 내 실제 IP/주소는 아래 플레이스홀더로 표기합니다.

| 플레이스홀더 | 설명 |
|---|---|
| `<METALLB_VIP>` | MetalLB가 Ingress-Nginx에 할당한 외부 VIP |
| `<GITLAB_REGISTRY>` | GitLab Container Registry 주소 (`<HOST>:<PORT>/group/project`) |
| `<GITLAB_HOST>` | GitLab 서버 호스트 주소 |
| `<CI_COMMIT_SHORT_SHA>` | GitLab CI 빌드 시 생성되는 커밋 SHA 태그 |
| `<POD_IP>` | 클러스터 내부 Pod IP (CNI 할당) |

---

## 목차

| # | 이슈 | Phase | 상태 |
|---|------|-------|------|
| [TS-01](#ts-01) | MetalLB IP 고갈 — `frontend-external` VIP 선점 | Phase 3→4 | ✅ 해결 |
| [TS-02](#ts-02) | ImagePullBackOff — Kustomize `images[].name` 슬래시 오염 | Phase 4→5 | ✅ 해결 |
| [TS-03](#ts-03) | MetalLB L2 VIP 외부 접속 불가 — Stale ARP Cache | Phase 4 운영 중 | ✅ 해결 |
| [TS-04](#ts-04) | Argo CD `copyutil` CrashLoopBackOff — 비멱등성 InitContainer | Phase 3 운영 중 | ✅ 해결 |
| [TS-05](#ts-05) | Alloy metrics 수집 거부 — HTTP→HTTPS TLS handshake 에러 | Phase 6 | ✅ 해결 |

---

## TS-01

## MetalLB IP 고갈 — `frontend-external` LoadBalancer VIP 선점

| 항목 | 내용 |
|------|------|
| **발생 시점** | Phase 4 — GitOps 배포 후 브라우저 접속 시도 |
| **증상** | `frontend-external` 서비스의 `EXTERNAL-IP`가 계속 `<pending>` |
| **관련 컴포넌트** | MetalLB, Ingress-Nginx, Kustomize overlay |

### 1. 문제 현상

Online Boutique 파드 10개가 전부 `Running` 상태임에도 외부 브라우저에서 접속 불가.

```bash
kubectl get svc -n boutique frontend-external
# NAME                TYPE           CLUSTER-IP   EXTERNAL-IP   PORT(S)
# frontend-external   LoadBalancer   10.96.x.x    <pending>     80:3xxxx/TCP
```

### 2. 원인 분석

MetalLB IP Pool이 단 1개의 IP로 구성되어 있었고, `ingress-nginx-controller`가 이미 해당 IP를 선점한 상태였다.

```
MetalLB IPAddressPool: <METALLB_VIP> (1개)
        ↓
ingress-nginx-controller (LoadBalancer) → <METALLB_VIP> 선점 ✅
frontend-external        (LoadBalancer) → IP 소진   → <pending> ❌
```

**근본 원인: 설계 불일치**

upstream `kubernetes-manifests`의 `frontend-external`은 클라우드 환경을 전제로 `Type: LoadBalancer`로 정의되어 있다.
온프레미스 환경에서는 Ingress-Nginx가 단일 진입점 역할을 담당하므로, `frontend-external`은 LoadBalancer가 불필요하다.
`setup_gitops_repo.sh`가 overlay의 `kustomization.yaml`을 생성할 때 이 타입 변환 patch를 포함하지 않은 것이 스크립트 레벨 원인이다.

```
[설계 의도]
브라우저 → MetalLB VIP(1개) → Ingress-Nginx → frontend(ClusterIP) → Pod

[실제 구성 — upstream 그대로]
frontend-external이 독립 LoadBalancer VIP를 요구
→ Ingress-Nginx 방식과 충돌 → IP 고갈
```

### 3. 해결 조치

**즉시 조치 (수동 패치)**

```bash
# frontend-external 타입을 ClusterIP로 변경
kubectl patch svc frontend-external -n boutique \
  -p '{"spec": {"type": "ClusterIP"}}'

# Ingress 리소스 생성 (MetalLB VIP → Ingress-Nginx → frontend 라우팅)
kubectl apply -f - <<EOF
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: boutique-ingress
  namespace: boutique
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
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
EOF
```

**재발 방지 — 스크립트 수정**

`setup_gitops_repo.sh`의 `kustomization.yaml` 생성 로직에 patch 블록 추가:

```yaml
# frontend-external LoadBalancer → ClusterIP 강제 변환
patches:
- patch: |-
    apiVersion: v1
    kind: Service
    metadata:
      name: frontend-external
    spec:
      type: ClusterIP
  target:
    kind: Service
    name: frontend-external
```

`metallb-ippool.sh`에 IP 수 부족 사전 경고 로직 추가:

```bash
# LoadBalancer 서비스 수 vs 할당 가능 IP 수 비교 후 부족 시 경고 + 재입력 유도
AVAILABLE_IPS=$(( end_int - start_int + 1 ))
LB_COUNT=$(kubectl get svc --all-namespaces \
  --field-selector spec.type=LoadBalancer \
  -o jsonpath='{.items[*].metadata.name}' | wc -w)

if (( AVAILABLE_IPS < LB_COUNT )); then
  warn "⚠️ IP 수 부족: 가용 ${AVAILABLE_IPS}개 / LoadBalancer 서비스 ${LB_COUNT}개"
fi
```

### 4. 최종 트래픽 흐름

```
사용자 브라우저
  → http://boutique.local
  → <METALLB_VIP> (MetalLB VIP — ingress-nginx 전용)
  → ingress-nginx-controller
  → Ingress 리소스 (Host: boutique.local → frontend:80)
  → frontend Service (ClusterIP)
  → frontend Pod
```

### 5. 핵심 교훈

> upstream 오픈소스 매니페스트를 그대로 사용할 때는 **환경에 맞지 않는 리소스 타입이 포함**될 수 있다.
> Kustomize overlay의 역할은 단순 이미지 교체뿐 아니라 **환경 특성에 맞게 원본을 재정의하는 것**이다.
> 특히 `LoadBalancer` 타입 서비스는 클라우드 vs 온프레미스 환경에 따라 반드시 재검토가 필요하다.

---

## TS-02

## ImagePullBackOff — Kustomize `images[].name` 슬래시 오염

| 항목 | 내용 |
|------|------|
| **발생 시점** | Phase 5 — CI 파이프라인 구성 후 Argo CD Sync |
| **증상** | boutique 네임스페이스 내 10개 서비스 파드 전부 `ImagePullBackOff` |
| **관련 컴포넌트** | Kustomize overlay, GitLab CI, Argo CD |

### 1. 문제 현상

```bash
kubectl get pods -n boutique
# 모든 파드 ImagePullBackOff

kubectl describe pod adservice-xxx -n boutique | grep -A5 Events
# Failed to pull image ".../adservice:latest": not found
# 또는
# Failed to pull image "/adservice:<CI_COMMIT_SHORT_SHA>": not found  ← 슬래시 포함
```

### 2. 원인 분석 (2단계 복합 원인)

**원인 1 — `latest` 태그 부재**

초기 스크립트가 overlay의 `newTag`를 `latest`로 고정 생성했으나, GitLab Registry에는 SHA 다이제스트 태그(`<CI_COMMIT_SHORT_SHA>` 등)만 존재했다.

```yaml
# 잘못된 상태
images:
- name: adservice
  newTag: latest        # ← Registry에 존재하지 않는 태그
```

**원인 2 — `images[].name` 슬래시 오염 (결정적)**

`UPSTREAM_REGISTRY` 변수가 빈 문자열이 아닌 경우 이미지 이름이 `/adservice`처럼 슬래시가 앞에 붙었다.
Kustomize는 base yaml의 `adservice`와 overlay의 `/adservice`를 **서로 다른 객체**로 인식하여 이미지 교체 로직이 동작하지 않았다.

```yaml
# 잘못된 overlay (이미지 치환 안 됨)
images:
- name: /adservice          # ← 슬래시 오염, base의 'adservice'와 매칭 실패
  newName: <GITLAB_REGISTRY>/adservice
  newTag: <CI_COMMIT_SHORT_SHA>
```

```yaml
# 올바른 overlay
images:
- name: adservice            # ← base yaml의 이미지 이름과 정확히 일치
  newName: <GITLAB_REGISTRY>/adservice
  newTag: <CI_COMMIT_SHORT_SHA>
```

### 3. 해결 조치

**`setup_gitops_repo.sh` 수정**

```bash
# 수정 전
UPSTREAM_REGISTRY="us-central1-docker.pkg.dev/google-samples/microservices-demo"

# 수정 후 (line 71)
UPSTREAM_REGISTRY=""   # 빈 문자열로 설정 → 슬래시 생성 방지
```

overlay `images` 블록 생성 로직에서 name 필드를 짧은 서비스명만 사용하도록 수정:

```bash
# name 필드에 레지스트리 경로 없이 서비스명만 사용
for svc in $BOUTIQUE_SERVICES; do
  cat >> kustomization.yaml <<EOF
- name: ${svc}              # ← 짧은 이름만 (base yaml과 동일하게)
  newName: ${REGISTRY}/${svc}
  newTag: ${INITIAL_TAG}
EOF
done
```

**Argo CD 강제 재동기화**

```bash
argocd app refresh boutique-dev --hard
argocd app sync boutique-dev
```

### 4. 핵심 교훈

> Kustomize `images[].name` 필드는 **base yaml에 정의된 이미지 이름과 문자 하나까지 정확히 일치**해야 한다.
> upstream Google microservices-demo의 base yaml은 짧은 서비스명(예: `adservice`)을 사용하므로
> overlay도 동일한 짧은 이름을 사용해야 이미지 치환이 정상 동작한다.

---

## TS-03

## MetalLB L2 VIP 외부 접속 불가 — Stale ARP Cache

| 항목 | 내용 |
|------|------|
| **발생 시점** | Phase 4 — NetworkPolicy 적용 후 노드 장애 복구 직후 |
| **증상** | 외부 브라우저 `ERR_CONNECTION_REFUSED`, 마스터 노드 내부 `curl` 은 200 OK |
| **관련 컴포넌트** | MetalLB L2 모드, ARP, NetworkPolicy |

### 1. 문제 현상

- NetworkPolicy 적용 중 워커 노드 1대 다운
- 노드 복구 후 클러스터 내부에서는 서비스 정상 응답
- 외부 PC 브라우저에서만 `ERR_CONNECTION_REFUSED` 지속

```bash
# 마스터 노드 내부 — 정상
curl -I http://<METALLB_VIP>
# HTTP/1.1 200 OK ✅

# 외부 PC 브라우저 — 접속 불가
# ERR_CONNECTION_REFUSED ❌
```

### 2. 원인 분석

이번 장애는 **L2 계층의 ARP 테이블 동기화 실패**였다.

**2-1. VIP 리더 유실**

MetalLB는 L2 모드에서 특정 노드가 VIP의 "리더"를 담당한다.
워커 노드 장애로 해당 노드에 할당되어 있던 MetalLB VIP 리더 권한이 유실되었다.

**2-2. 클라이언트 Stale ARP Cache (결정적 원인)**

MetalLB speaker가 재시작되면서 새로운 노드가 VIP를 담당하게 되었으나,
외부 PC는 여전히 **장애가 난 노드의 MAC 주소**를 `<METALLB_VIP>`에 매핑한 채로 캐싱하고 있었다.
결과적으로 브라우저 패킷이 존재하지 않는 물리 주소로 전송되어 연결이 거부되었다.

```
클러스터 내부 curl
  → loopback or 직접 접근 → ARP 캐시 영향 없음 → 정상 ✅

외부 PC 브라우저
  → ARP 캐시: <METALLB_VIP> = 장애노드 MAC  ← 갱신 안 됨
  → 존재하지 않는 MAC으로 패킷 전송 → ERR_CONNECTION_REFUSED ❌
```

### 3. 해결 조치

**서버 측 복구**

```bash
# 모든 워커 노드 Ready 상태 확인
kubectl get nodes

# MetalLB speaker & ingress-nginx 재시작으로 VIP 리더 재선출 강제
kubectl rollout restart daemonset/speaker -n metallb-system
kubectl rollout restart deployment/ingress-nginx-controller -n ingress-nginx

# 마스터 노드에서 내부 접속 검증
curl -I http://<METALLB_VIP>
```

**클라이언트 측 ARP 캐시 초기화**

```bash
# Windows (관리자 권한)
arp -d <METALLB_VIP>

# macOS / Linux
sudo arp -d <METALLB_VIP>
```

이후 브라우저 강력 새로고침(Ctrl+F5)으로 정상 접속 확인.

### 4. 핵심 교훈

> Kubernetes 내부(NetworkPolicy, Service) 계층이 정상이라도  
> **하위 물리 계층(ARP, MAC)에서 장애가 발생**할 수 있다.  
> 온프레미스 MetalLB L2 모드 운영 시 외부 접속 불가 현상은  
> 클러스터 내부 → 외부 PC 순서로 계층을 분리하여 진단해야 한다.

---

## TS-04

## Argo CD `copyutil` CrashLoopBackOff — 비멱등성 InitContainer

| 항목 | 내용 |
|------|------|
| **발생 시점** | Phase 3 운영 중 — 워커 노드 장애 후 Argo CD 파드 재시작 |
| **증상** | `argocd-repo-server` 파드가 `CrashLoopBackOff`, Argo CD 완전 동작 불가 |
| **관련 컴포넌트** | Argo CD, argocd-repo-server, InitContainer |

### 1. 문제 현상

```bash
kubectl get pods -n argocd
# argocd-repo-server-xxx   0/1   CrashLoopBackOff

kubectl logs argocd-repo-server-xxx -c copyutil
# cp: cannot create regular file '/var/run/argocd/argocd-cmp-server': File exists
```

### 2. 원인 분석

Argo CD `repo-server`는 시작 시 `copyutil` InitContainer를 통해 바이너리를 특정 경로에 복사한다.
워커 노드 장애로 파드가 강제 축출 후 **동일 노드에서 재시작**되는 과정에서,
이전 실행 때 복사된 파일이 그대로 남아있어 `cp` 명령이 실패했다.

```
워커 노드 네트워크 단절
  → argocd-repo-server 파드 강제 축출 (Evict)
  → 동일 노드에서 파드 재스케줄링
  → copyutil InitContainer 실행
  → cp /usr/local/bin/argocd /var/run/argocd/argocd-cmp-server
  → File exists 에러 → InitContainer 실패 → CrashLoopBackOff
```

**핵심: 비멱등성 문제**
`cp` 명령은 대상 파일이 이미 존재하면 에러를 낸다.
Kubernetes 환경에서는 파드가 언제든 죽고 다시 살아날 수 있으므로
모든 InitContainer 스크립트는 **멱등성(Idempotency)**을 보장해야 한다.

### 3. 해결 조치

**즉시 조치**

```bash
# repo-server 파드 강제 재시작 (노드가 다른 곳에 스케줄링되면 파일 없어서 정상 동작)
kubectl rollout restart deployment/argocd-repo-server -n argocd

# 또는 노드의 해당 경로 파일 직접 삭제 후 재시작
```

**재발 방지 원칙**

Kubernetes InitContainer 및 Job 스크립트 작성 시 멱등성 보장:

```bash
# ❌ 비멱등 (재실행 시 에러)
cp /src/binary /dst/binary

# ✅ 멱등 (이미 존재해도 덮어쓰기)
cp -f /src/binary /dst/binary

# ❌ 비멱등
mkdir /some/dir

# ✅ 멱등
mkdir -p /some/dir

# ❌ 비멱등
ln -s /src /dst

# ✅ 멱등
ln -sf /src /dst
```

### 4. 핵심 교훈

> Kubernetes는 파드가 **언제든 죽고 살아날 수 있는 환경**이다.  
> InitContainer, Job, CronJob 내의 모든 스크립트는  
> "이미 수행된 상태"를 전제하고 작성해야 한다 — 이것이 **멱등성(Idempotency)**이다.  
> `cp` 대신 `cp -f`, `mkdir` 대신 `mkdir -p`, `ln -s` 대신 `ln -sf`.

---

## TS-05

## Alloy metrics 수집 거부 — HTTP→HTTPS TLS handshake 에러

| 항목 | 내용 |
|------|------|
| **발생 시점** | Phase 6 — Ingress HTTPS 적용 후 관측성 스택 연동 |
| **증상** | Alloy가 Ingress-Nginx metrics 엔드포인트 수집 실패 |
| **관련 컴포넌트** | Grafana Alloy, Ingress-Nginx, TLS |

### 1. 문제 현상

```
# Ingress-Nginx 로그
2026/03/06 06:48:32 http: TLS handshake error from <POD_IP>:60432:
client sent an HTTP request to an HTTPS server

# Alloy metrics 수집 결과
HTTP/1.1 400 Bad Request
```

### 2. 원인 분석

Ingress에 HTTPS(TLS)를 적용한 이후 Alloy의 scrape 설정은 여전히 `http://`로 metrics 엔드포인트에 접근하고 있었다.
Ingress-Nginx는 HTTPS 서버로 동작 중인데 Alloy가 HTTP 요청을 보내면서 TLS handshake 에러가 발생했다.

```
Alloy scrape 설정: http://ingress-nginx.../metrics  ← HTTP
Ingress-Nginx: HTTPS only로 설정됨
  → "client sent HTTP request to HTTPS server"
  → 400 Bad Request → metrics 수집 실패
```

### 3. 해결 조치

**Alloy `alloy-values.yaml` 수정**

```yaml
# 수정 전
- targets: ["ingress-nginx-controller.ingress-nginx.svc:10254"]
  labels:
    job: ingress-nginx
  scheme: http       # ← HTTP

# 수정 후
- targets: ["ingress-nginx-controller.ingress-nginx.svc:10254"]
  labels:
    job: ingress-nginx
  scheme: https      # ← HTTPS로 변경
  tls_config:
    insecure_skip_verify: true   # 내부 self-signed 인증서 허용
```

**Alloy 재배포**

```bash
helm upgrade alloy grafana/alloy -f alloy-values.yaml -n monitoring
```

### 4. 핵심 교훈

> 관측성 스택(Alloy, Prometheus 등)은 **수집 대상 서비스의 프로토콜 변경에 연동**하여 함께 수정해야 한다.  
> Ingress에 TLS를 적용하면 scrape 설정의 `scheme`도 `https`로 변경하고,  
> 내부 self-signed 인증서를 사용하는 환경에서는 `insecure_skip_verify: true` 설정이 필요하다.

---

*마지막 업데이트: 2026-03*
