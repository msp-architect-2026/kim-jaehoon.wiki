# 🖥️ Infrastructure Architecture

> [!IMPORTANT]
> 본 플랫폼은 **Platform Server(Mini PC)**와 **K8s Cluster(VM)**를 물리/논리적으로 분리하여, 리소스 간섭을 최소화하고 운영 가시성을 극대화한 **Hybrid GitOps 인프라**입니다.

---

## 1. System Architecture Summary
전체 노드 구성과 핵심 역할에 대한 요약입니다.

| 구분 | 노드 명칭 | OS / Runtime | 주요 역할 | 핵심 컴포넌트 |
| :--- | :--- | :--- | :--- | :--- |
| **Platform** | `Mini PC` | Ubuntu 22.04 | CI/CD Hub & Monitoring UI | GitLab, Runner, **Grafana** |
| **K8s CP** | `Control Plane` | K8s (kubeadm) | Cluster Control & GitOps | etcd, **Argo CD** |
| **K8s W1** | `Worker Node 1` | K8s (kubeadm) | Traffic Entry & Services | **Ingress-NGINX**, App Service |
| **K8s W2** | `Worker Node 2` | K8s (kubeadm) | Observability Data Plane | **Prometheus**, **Loki** |

---

## 2. (Architecture Diagram)
> [!NOTE]
> *상세 아키텍처 다이어그램 섹션입니다. (작성 중)*

---

## 3. Deployment Strategy (Node Placement)

### 🏢 Platform vs Cluster Isolation
* **핵심 전략:** 빌드(CI)와 실행(CD/Runtime) 환경의 완전 분리.
* **설계 의도:** 무거운 빌드 작업(Runner)이 서비스 가용성에 영향을 주지 않도록 하며, 클러스터 전체 장애 시에도 모니터링(Grafana)과 코드 저장소(GitLab)는 접근 가능하도록 설계했습니다.

### ☸️ Kubernetes Node Role
* **Control Plane (The Brain):** 리소스 효율을 위해 `Taint`를 조정하여 **Argo CD**를 배치했습니다. 클러스터 관리와 GitOps 제어권을 집중시킨 통합 관리 평면입니다.
* **Worker 1 (The Face):** 외부 트래픽 인입(MetalLB + Ingress)과 비즈니스 서비스를 배치하여 외부 요청에 대한 응답 경로를 최단거리로 유지합니다.
* **Worker 2 (The Eye):** 메트릭(Prometheus)과 로그(Loki) 수집 전용 노드입니다. 리소스 소모가 큰 관측성 워크로드를 앱 워크로드와 격리했습니다.

---

## 4. Engineering Design Decisions
핵심 설계 근거를 간결하게 설명합니다.

<details>
<summary><b>Q1. 왜 Argo CD를 Control Plane에 배치했나요?</b></summary>

홈랩의 제한된 워커 노드 자원을 애플리케이션에 집중시키기 위함입니다. 관리형 컴포넌트인 Argo CD를 마스터 노드에 배치함으로써 인프라 운영 축을 명확히 분리했습니다.
</details>

<details>
<summary><b>Q2. 왜 Grafana를 클러스터 외부에 두었나요?</b></summary>

클러스터가 다운되는 장애 상황에서도 장애 원인을 파악하기 위해 대시보드는 독립된 플랫폼 서버(Mini PC)에서 가동되어야 합니다.
</details>

<details>
<summary><b>Q3. 왜 Alertmanager 대신 Grafana Alerting을 쓰나요?</b></summary>

메트릭과 로그를 통합한 복합 조건 알림을 단일 UI에서 직관적으로 관리하여 운영 편의성을 높이기 위한 선택입니다.
</details>

---

## 🔗 Related Resources
* [🗺️ Architecture Hub](Architecture) : 전체 아키텍처 개요
* [🌐 Ingress & Traffic Flow](Ingress-Traffic-Flow) : L4/L7 로드밸런싱 상세
* [🔄 GitOps Strategy](GitOps-Repository-Strategy) : 코드-설정 분리 정책