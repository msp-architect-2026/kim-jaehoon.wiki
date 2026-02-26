# 🖥️ Infrastructure Architecture

![GitLab](https://img.shields.io/badge/GitLab_CI-330F63?style=for-the-badge&logo=gitlab&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46D22?style=for-the-badge&logo=grafana&logoColor=white)

> [!IMPORTANT]
> 본 플랫폼은 **Platform Server**와 **K8s Cluster**를 물리/논리적으로 분리하여, 리소스 간섭을 최소화하고 운영 가시성을 극대화한 온프레미스 GitOps 인프라입니다.

---

## 1. System Architecture Summary

전체 노드 구성과 핵심 역할에 대한 요약입니다.

| 구분 | 노드 명칭 | OS / Runtime | 주요 역할 | 핵심 컴포넌트 |
| :--- | :--- | :--- | :--- | :--- |
| **Platform** | `Platform Server` | Rocky Linux 9 | CI/CD Hub & Monitoring UI | ![GitLab](https://img.shields.io/badge/GitLab-330F63?style=for-the-badge&logo=gitlab&logoColor=white)<br>![Grafana](https://img.shields.io/badge/Grafana-F46D22?style=for-the-badge&logo=grafana&logoColor=white) |
| **K8s CP** | `Control Plane` | Ubuntu 22.04 / K8s (kubeadm) | Cluster Control & GitOps | ![K8s_API](https://img.shields.io/badge/K8s_API-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)<br>![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white) |
| **K8s W1** | `Worker Node 1` | Ubuntu 22.04 / K8s (kubeadm) | Traffic Entry & Services | ![Ingress](https://img.shields.io/badge/Ingress_NGINX-009639?style=for-the-badge&logo=nginx&logoColor=white)<br>![Microservices](https://img.shields.io/badge/Microservices-2496ED?style=for-the-badge&logo=docker&logoColor=white) |
| **K8s W2** | `Worker Node 2` | Ubuntu 22.04 / K8s (kubeadm) | Observability Data Plane | ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)<br>![Loki](https://img.shields.io/badge/Loki-F46D22?style=for-the-badge&logo=grafana&logoColor=white) |

---

## 2. Infrastructure Data Flow (Integrated)

인프라 간의 제어권과 데이터 수집 흐름을 시각화합니다.

[![Integrated Architecture](https://raw.githubusercontent.com/msp-architect-2026/kim-jaehoon/main/docs/images/mainarchitecture.png)](https://raw.githubusercontent.com/msp-architect-2026/kim-jaehoon/main/docs/images/mainarchitecture.png)

> 그림 1: Platform Server와 K8s Cluster 간 전체 데이터 흐름도 *(클릭하면 원본 크기로 확인할 수 있습니다)*

---

## 3. Deployment Strategy (Node Placement)

### 🏢 Platform vs Cluster Isolation

* **빌드/실행 환경 분리:** 무거운 빌드 작업(Runner)이 서비스 가용성에 영향을 주지 않도록 물리적으로 분리된 플랫폼 서버에서 수행합니다.
* **독립적 모니터링:** 클러스터 전면 장애 시에도 플랫폼 서버의 Grafana는 가동되어 장애 원인을 실시간으로 분석할 수 있습니다.

### ☸️ Kubernetes Node Role

* **Control Plane (The Brain):** 리소스 효율을 위해 `Taint`를 조정하여 Argo CD(GitOps Controller)를 배치했습니다.
* **Worker 1 (The Face):** MetalLB와 Ingress-NGINX를 배치하여 외부 요청에 대한 응답 경로를 최단거리로 유지합니다.
* **Worker 2 (The Eye):** Prometheus, Loki 등 리소스 소모가 큰 관측성 워크로드를 앱 워크로드와 격리하여 상호 간섭을 방지했습니다.

---

## 4. Engineering Design Decisions

<details>
<summary><b>Q1. 왜 Argo CD를 Control Plane에 배치했나요?</b></summary>

제한된 워커 노드 자원을 애플리케이션 실행에 집중시키기 위함입니다. 관리 평면인 Argo CD를 Control Plane에 배치하여 GitOps 운영 축과 애플리케이션 실행 축을 명확히 분리했습니다.
</details>

<details>
<summary><b>Q2. 왜 Grafana를 클러스터 외부에 두었나요?</b></summary>

클러스터 전면 장애 상황에서도 대시보드는 렌더링되어야 하며, 이를 통해 실시간으로 데이터를 조회하여 장애 원인을 파악하기 위해서입니다. Grafana가 클러스터 내부에 있다면 클러스터 장애 시 모니터링 수단 자체가 사라지는 단일 장애점(SPOF)이 됩니다.
</details>

<details>
<summary><b>Q3. 알림 전송에 AlertManager를 선택한 이유는 무엇인가요?</b></summary>

AlertManager는 단순 알림 전송을 넘어 실무에서 필수적인 알림 운영 기능을 제공하기 때문입니다.

* **Grouping:** 동일 원인으로 발생한 다수의 알림을 묶어 Slack 알림 폭탄을 방지합니다.
* **Inhibition:** 노드 다운 시 해당 노드 위의 파드 알림을 자동으로 억제하여 근본 원인에 집중할 수 있습니다.
* **Silencing:** 정기 점검 시간에 알림을 일시 차단하여 불필요한 노이즈를 제거합니다.
* **Routing:** 심각도(Critical/Warning)에 따라 서로 다른 채널로 알림을 분기할 수 있습니다.

Grafana Alerting은 메트릭과 로그를 함께 보며 조건을 설정하기에 편리하지만, 위 기능들의 운영 성숙도는 AlertManager가 더 높다고 판단했습니다.
</details>

<details>
<summary><b>Q4. 왜 Platform Server와 K8s 노드의 OS를 다르게 선택했나요?</b></summary>

역할에 맞는 OS를 의도적으로 분리했습니다. Platform Server는 GitLab과 같은 장기 운영 서비스를 안정적으로 구동해야 하므로 RHEL 계열의 Rocky Linux 9를 선택했습니다. K8s 노드는 Kubernetes 공식 문서와 대부분의 클라우드 네이티브 도구가 Ubuntu를 기준으로 작성되어 있어 운영 편의성과 호환성을 고려해 Ubuntu 22.04를 선택했습니다.
</details>

---

## 🔗 Related Resources

* [🗺️ Architecture Hub](Architecture)
* [🌐 Ingress & Traffic Flow](Ingress-Traffic-Flow)
* [🔄 GitOps Strategy](GitOps-Repository-Strategy)
