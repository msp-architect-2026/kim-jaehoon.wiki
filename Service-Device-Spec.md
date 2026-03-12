# 서비스 및 장치 명세서

## 물리 장치 구성

| 호스트명 | 역할 | OS | CPU | 메모리 | 디스크 | 비고 |
|---|---|---|---|---|---|---|
| management | 관리 서버 | Rocky Linux 9 | 4코어 | 8GB | 100GB | GitLab EE, 모니터링 스택 |
| k8s-master | Control Plane | Ubuntu 22.04 LTS | 3코어 | 4GB | 35GB | kubeadm, etcd, kube-apiserver |
| k8s-worker1 | Worker Node | Ubuntu 22.04 LTS | 2코어 | 4GB | 35GB | 앱 파드, redis-cart PV |
| k8s-worker2 | Worker Node | Ubuntu 22.04 LTS | 2코어 | 4GB | 35GB | 앱 파드 |

모든 VM은 VMware 기반이며 브릿지 네트워크 모드로 운영된다.

---

## 소프트웨어 구성

### 관리 서버 (Docker Compose)

| 서비스 | 버전 | 포트 | 용도 |
|---|---|---|---|
| GitLab EE | 18.9.0-ee.0 | 443, 8022, 5050 | 소스 저장소, CI/CD, Container Registry |
| GitLab Runner | alpine-v18.9.0 | — | CI 파이프라인 실행 |
| Prometheus | latest | 9090 | 메트릭 수집 및 저장 |
| Loki | latest | 3100 | 로그 수집 및 저장 |
| Grafana | latest | 3000 | 통합 시각화 대시보드 |
| Alertmanager | latest | 9093 | 알람 라우팅 → Slack |

### Kubernetes 클러스터

| 컴포넌트 | 버전 | 용도 |
|---|---|---|
| kubeadm / kubelet / kubectl | 1.29 | 클러스터 구성 및 관리 |
| containerd | — | 컨테이너 런타임 |
| Calico (Tigera Operator) | v3.27.0 | CNI, NetworkPolicy |
| MetalLB | v0.14.3 | L2 모드 로드밸런서 |
| Ingress-Nginx | — | 클러스터 진입점 |
| Argo CD | stable | GitOps 자동 동기화 |
| Helm | 3 | 애플리케이션 패키징 |
| metrics-server | 3.12.1 | HPA용 리소스 메트릭 |

### 클러스터 내 관측성 스택

| 컴포넌트 | 네임스페이스 | 용도 |
|---|---|---|
| Grafana Alloy | monitoring | 메트릭/로그 수집 에이전트 (DaemonSet) |
| kube-state-metrics | monitoring | K8s 오브젝트 상태 메트릭 |
| node-exporter | monitoring | 노드 리소스 메트릭 |

---

## 애플리케이션 서비스 명세

Google Online Boutique 기반 10개 마이크로서비스 (loadgenerator 제외)

| 서비스 | 언어 | 컨테이너 포트 | PriorityClass | HPA |
|---|---|---|---|---|
| frontend | Go | 8080 | boutique-critical | ✅ min 2 / max 3 |
| productcatalogservice | Go | 3550 | boutique-critical | ✅ min 2 / max 3 |
| currencyservice | Node.js | 7000 | boutique-critical | ✅ min 2 / max 3 |
| cartservice | C# | 7070 | boutique-critical | ✅ min 1 / max 3 |
| checkoutservice | Go | 5050 | boutique-critical | ✅ min 1 / max 3 |
| paymentservice | Node.js | 50051 | boutique-critical | ✅ min 1 / max 3 |
| shippingservice | Go | 50051 | boutique-standard | ✅ min 1 / max 3 |
| redis-cart | Redis | 6379 | boutique-critical | ❌ 단일 인스턴스 |
| recommendationservice | Python | 8080 | boutique-standard | ✅ min 1 / max 3 |
| emailservice | Go | 8080 | boutique-standard | ✅ min 1 / max 3 |
| adservice | Java | 9555 | boutique-standard | ✅ min 1 / max 3 |

> 부하 테스트 시 recommendationservice, emailservice, adservice는 리소스 압박 완화를 위해 비활성화했다.

---

## 네트워크 구성

| 항목 | 값 |
|---|---|
| VM 네트워크 모드 | 브릿지 (Bridge) |
| Pod CIDR | 10.244.0.0/16 |
| MetalLB IP Pool | 학교 환경: 192.168.10.x 대역 / 가정 환경: 192.168.123.x 대역 |
| MetalLB 모드 | L2 Advertisement |
| Ingress 진입 VIP | `<METALLB_VIP>` |

---

*마지막 업데이트: 2026-03*
