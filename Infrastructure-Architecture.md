# 🖥️ Infrastructure Architecture

![Rocky Linux](https://img.shields.io/badge/Rocky_Linux-10B981?style=for-the-badge&logo=rocky-linux&logoColor=white)
![GitLab](https://img.shields.io/badge/GitLab_CI-330F63?style=for-the-badge&logo=gitlab&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46D22?style=for-the-badge&logo=grafana&logoColor=white)

> [!IMPORTANT]
> 본 플랫폼은 **Platform Server**와 **K8s Cluster(VM)**를 물리/논리적으로 분리하여, 리소스 간섭을 최소화하고 운영 가시성을 극대화한 **Hybrid GitOps 인프라**입니다.

---

## 1. System Architecture Summary
전체 노드 구성과 OS, 핵심 역할에 대한 요약입니다.

| 구분 | 노드 명칭 | OS / Runtime | 주요 역할 | 핵심 컴포넌트 |
| :--- | :--- | :--- | :--- | :--- |
| **Platform** | `Platform Server` | **Rocky Linux 9** | CI/CD Hub & Monitoring UI | 🦊 GitLab, 🏃 Runner, 📊 Grafana |
| **K8s CP** | `Control Plane` | **Rocky Linux 9** | Cluster Control & GitOps | ☸️ K8s API, 🐙 Argo CD |
| **K8s W1** | `Worker Node 1` | **Rocky Linux 9** | Traffic Entry & Services | 🌐 Ingress, 📦 App Service |
| **K8s W2** | `Worker Node 2` | **Rocky Linux 9** | Observability Data Plane | 🔥 Prometheus, 🪄 Loki |

---

## 2. Infrastructure Data Flow (Integrated)
인프라 간의 제어권과 데이터 수집 흐름을 시각화합니다.

> [!TIP]
> **Tech Stack Overview:**
> - **OS:** `Rocky Linux` (엔터프라이즈급 안정성 확보)
> - **CI/CD:** `GitLab CI` ➔ `Argo CD` (선언적 배포 자동화)
> - **Monitoring:** `Prometheus` & `Loki` ➔ `Grafana` (통합 관측성)

[![Integrated Architecture](./docs/images/image_224e60.png)](./docs/images/image_224e60.png)
*(이미지를 클릭하면 원본 크기로 확인할 수 있습니다.)*

---

## 3. Deployment Strategy (Node Placement)

### 🏢 Platform vs Cluster Isolation
* **빌드/실행 환경 분리:** 무거운 빌드 작업(Runner)이 서비스 가용성에 영향을 주지 않도록 물리적으로 분리된 플랫폼 서버에서 수행합니다.
* **독립적 모니터링:** 클러스터 장애 시에도 플랫폼 서버의 Grafana는 가동되어 장애 원인을 실시간으로 분석할 수 있습니다.
* **OS 일관성:** 모든 서버에 Rocky Linux를 적용하여 패키지 관리 및 보안 정책의 일관성을 유지합니다.

### ☸️ Kubernetes Node Role
* **Control Plane (The Brain):** 리소스 효율을 위해 `Taint`를 조정하여 Argo CD(GitOps Controller)를 배치했습니다.
* **Worker 1 (The Face):** MetalLB와 Ingress-NGINX를 배치하여 외부 요청에 대한 응답 경로를 최단거리로 유지합니다.
* **Worker 2 (The Eye):** Prometheus, Loki 등 리소스 소모가 큰 관측성 워크로드를 앱 워크로드와 격리하여 상호 간섭을 방지했습니다.

---

## 4. Engineering Design Decisions

<details>
<summary><b>Q1. 왜 록키 리눅스(Rocky Linux)를 사용했나요?</b></summary>

안정적인 패키지 관리와 엔터프라이즈 환경에서의 높은 신뢰성 때문입니다. RHEL과 100% 호환되므로 실제 운영 환경과 유사한 인프라 경험을 제공합니다.
</details>

<details>
<summary><b>Q2. 왜 Argo CD를 Control Plane에 배치했나요?</b></summary>

홈랩의 제한된 워커 노드 자원을 애플리케이션 실행에 집중시키기 위함입니다. 관리 평면인 Argo CD를 마스터 노드에 배치하여 운영 축을 명확히 했습니다.
</details>

---

## 🔗 Related Resources
* [🗺️ Architecture Hub](Architecture)
* [🌐 Ingress & Traffic Flow](Ingress-Traffic-Flow)
* [🔄 GitOps Strategy](GitOps-Repository-Strategy)