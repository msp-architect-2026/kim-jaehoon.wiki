# 시스템 아키텍처 설계

## 개요

본 문서는 온프레미스 베어메탈 환경에서 구축한 GitOps 기반 마이크로서비스 플랫폼의 전체 아키텍처를 기록합니다. 인프라 레이어 구성, 컴포넌트 배치, 트래픽 흐름, GitOps 파이프라인 흐름을 포함합니다.

---

## 전체 구성도

<!-- 전체 아키텍처 다이어그램 이미지 삽입 -->

---

## 인프라 레이어 구조

시스템은 물리적으로 두 개의 영역으로 분리됩니다.

<details>
<summary><b>Management Server</b></summary>

GitLab과 모니터링 스택이 동작하는 서버입니다. 쿠버네티스 클러스터 외부에 위치하며, Docker Compose로 컨테이너를 관리합니다.

| 컴포넌트 | 역할 |
|---------|------|
| GitLab | 소스 코드 저장소, CI/CD 파이프라인, Container Registry |
| GitLab Runner | CI 잡 실행 환경 (docker.sock 방식) |
| Prometheus | 클러스터 메트릭 수신 및 저장 |
| Loki | 클러스터 로그 수신 및 저장 |
| Grafana | 메트릭·로그 통합 대시보드 |

Prometheus와 Loki는 클러스터의 Grafana Alloy로부터 remote write로 데이터를 수신합니다. 모니터링 스택을 클러스터 외부에 분리한 이유는 클러스터 리소스 절약과 모니터링 스택의 독립성 확보입니다. 클러스터에 장애가 발생하더라도 모니터링 데이터는 Management Server에서 독립적으로 유지됩니다.

</details>

<details>
<summary><b>Kubernetes Cluster</b></summary>

kubeadm으로 구성한 1 Control Plane + 2 Worker Node 클러스터입니다.

| 구분 | 역할 | 주요 컴포넌트 |
|------|------|-------------|
| Control Plane | 클러스터 제어 | kube-apiserver, Argo CD, MetalLB Controller, Calico |
| Worker Node 1 | 워크로드 실행 | Boutique Pods, Grafana Alloy |
| Worker Node 2 | 워크로드 실행 | Boutique Pods, Grafana Alloy |

Argo CD와 MetalLB Controller는 Control Plane에 배치되어 애플리케이션 워크로드와 분리됩니다. Ingress-NGINX Controller는 `podAntiAffinity: required` 설정으로 Worker Node 2대에 각 1개씩 강제 배치되어, 단일 노드 장애 시에도 트래픽 처리를 유지합니다.

</details>

---

## 컴포넌트 레이어 구조
```
[ 외부 트래픽 진입 레이어 ]
  MetalLB (L2 모드)  →  Ingress-NGINX Controller

[ GitOps 및 배포 레이어 ]
  GitLab (app-repo / gitops-repo)  →  GitLab CI  →  Argo CD

[ 애플리케이션 레이어 ]
  Online Boutique (10개 마이크로서비스, Helm 배포)

[ 네트워크 보안 레이어 ]
  Calico CNI  +  NetworkPolicy (Default Deny + 서비스별 최소 권한)

[ 관측성 레이어 ]
  Grafana Alloy  →  Prometheus / Loki  →  Grafana
```

---

## GitOps 파이프라인 흐름

<!-- GitOps 파이프라인 흐름 다이어그램 이미지 삽입 -->

코드 변경이 발생하면 개발자가 `app-repo`에 push하는 것만으로 전체 파이프라인이 자동으로 실행됩니다.
```
1. 개발자 → app-repo push
2. GitLab CI 트리거
     → docker build
     → GitLab Registry push (image:SHA)
     → gitops-repo values.yaml image.tag 갱신 (CI_COMMIT_SHORT_SHA)
3. Argo CD → gitops-repo 변경 감지
     → Helm 배포 (auto-sync)
     → 클러스터 Rolling Update
```

`app-repo`는 소스 코드의 진실 공급원(Source of Truth)이며, `gitops-repo`는 클러스터 상태의 진실 공급원입니다. 두 저장소를 분리함으로써 애플리케이션 코드 변경과 인프라 설정 변경의 이력을 독립적으로 관리합니다.

---

## 트래픽 흐름

### 외부 사용자 트래픽

<!-- 트래픽 흐름 다이어그램 이미지 삽입 -->
```
외부 사용자
  → HTTPS (443) → MetalLB VIP (192.168.x.x)
  → Ingress-NGINX (TLS 종료)
  → frontend Service :80
  → frontend Pod :8080
       ├─ cartservice :7070 → redis-cart :6379
       ├─ checkoutservice :5050
       │    ├─ cartservice :7070
       │    ├─ currencyservice :7000
       │    ├─ paymentservice :50051
       │    ├─ productcatalogservice :3550
       │    └─ shippingservice :50051
       ├─ currencyservice :7000
       ├─ productcatalogservice :3550
       └─ shippingservice :50051
```

서비스 간 통신은 모두 gRPC 프로토콜을 사용하며, Calico NetworkPolicy에 의해 실제 호출 관계가 있는 서비스 쌍만 통신이 허용됩니다.

### 관측성 데이터 흐름
```
Boutique Pods
  → Grafana Alloy (Worker Node별 DaemonSet)
       → Prometheus remote write → Prometheus (Management Server)
       → Loki remote write      → Loki (Management Server)
                                      → Grafana 대시보드
```

---

## 저장소 구조

<details>
<summary><b>app-repo</b></summary>

10개 서비스의 소스 코드와 Dockerfile을 관리합니다. GitLab CI 파이프라인이 이 저장소의 push 이벤트를 트리거로 실행됩니다.
```
app-repo/
  ├── adservice/
  ├── cartservice/
  ├── checkoutservice/
  ├── currencyservice/
  ├── frontend/
  ├── paymentservice/
  ├── productcatalogservice/
  ├── recommendationservice/
  ├── shippingservice/
  ├── redis-cart/
  └── .gitlab-ci.yml
```

</details>

<details>
<summary><b>gitops-repo</b></summary>

Helm Chart와 values 파일을 관리합니다. Argo CD가 이 저장소를 바라보며, CI 파이프라인이 `values.yaml`의 `image.tag`를 자동으로 갱신합니다.
```
gitops-repo/
  └── apps/boutique/helm/boutique-chart/
        ├── Chart.yaml
        ├── values.yaml          ← CI가 image.tag 자동 갱신
        ├── values-dev.yaml      ← dev 환경 오버라이드
        └── templates/
              ├── deployment.yaml
              ├── service.yaml
              ├── ingress.yaml
              ├── hpa.yaml
              ├── network-policy.yaml
              └── serviceaccount.yaml
```

</details>

---

## 설계 결정 요약

| 결정 항목 | 선택 | 핵심 근거 |
|----------|------|----------|
| 모니터링 스택 위치 | 클러스터 외부 (Management Server) | 클러스터 리소스 절약, 장애 시 모니터링 독립성 유지 |
| LoadBalancer 구현 | MetalLB L2 모드 | BGP 라우터 없는 일반 이더넷 환경 |
| 단일 VIP 구조 | Ingress-NGINX만 LoadBalancer 타입 | MetalLB IP Pool 고갈 방지 |
| 매니페스트 관리 | Kustomize → Helm 전환 | 환경별 values 분리, 조건부 리소스 제어 |
| 저장소 분리 | app-repo / gitops-repo | 소스 코드와 배포 상태의 이력 독립 관리 |
| CNI | Calico | NetworkPolicy 완전 지원, 온프레미스 안정성 |
| Ingress Controller 배치 | Worker Node별 1개 강제 (podAntiAffinity) | 단일 노드 장애 시 트래픽 처리 지속 |