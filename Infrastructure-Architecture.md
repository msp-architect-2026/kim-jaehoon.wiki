<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🖥️ Infrastructure Architecture</h1>
<p><img src="https://img.shields.io/badge/GitLab_CI-330F63?style=for-the-badge&amp;logo=gitlab&amp;logoColor=white" alt="GitLab">
<img src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&amp;logo=argo&amp;logoColor=white" alt="ArgoCD">
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&amp;logo=kubernetes&amp;logoColor=white" alt="Kubernetes">
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&amp;logo=prometheus&amp;logoColor=white" alt="Prometheus">
<img src="https://img.shields.io/badge/Grafana-F46D22?style=for-the-badge&amp;logo=grafana&amp;logoColor=white" alt="Grafana"></p>
<blockquote>
<p>[!IMPORTANT]
본 플랫폼은 <strong>Platform Server</strong>와 <strong>K8s Cluster</strong>를 물리/논리적으로 분리하여, 리소스 간섭을 최소화하고 운영 가시성을 극대화한 온프레미스 GitOps 인프라입니다.</p>
</blockquote>
<hr>
<h2>1. System Architecture Summary</h2>
<p>전체 노드 구성과 핵심 역할에 대한 요약입니다.</p>

구분 | 노드 명칭 | OS / Runtime | 주요 역할 | 핵심 컴포넌트
-- | -- | -- | -- | --
Platform | Platform Server | Ubuntu 22.04 | CI/CD Hub & Monitoring UI | <br>
K8s CP | Control Plane | K8s (kubeadm) | Cluster Control & GitOps | <br>
K8s W1 | Worker Node 1 | K8s (kubeadm) | Traffic Entry & Services | <br>
K8s W2 | Worker Node 2 | K8s (kubeadm) | Observability Data Plane | <br>


<hr>
<h2>2. Infrastructure Data Flow (Integrated)</h2>
<p>인프라 간의 제어권과 데이터 수집 흐름을 시각화합니다.</p>
<p><a href="https://claude.ai/chat/docs/images/image_224e60.png"><img src="https://claude.ai/chat/docs/images/image_224e60.png" alt="Integrated Architecture"></a></p>
<blockquote>
<p>그림 1: Platform Server와 K8s Cluster 간 전체 데이터 흐름도 <em>(클릭하면 원본 크기로 확인할 수 있습니다)</em></p>
</blockquote>
<hr>
<h2>3. Deployment Strategy (Node Placement)</h2>
<h3>🏢 Platform vs Cluster Isolation</h3>
<ul>
<li><strong>빌드/실행 환경 분리:</strong> 무거운 빌드 작업(Runner)이 서비스 가용성에 영향을 주지 않도록 물리적으로 분리된 플랫폼 서버에서 수행합니다.</li>
<li><strong>독립적 모니터링:</strong> 클러스터 전면 장애 시에도 플랫폼 서버의 Grafana는 가동되어 장애 원인을 실시간으로 분석할 수 있습니다.</li>
</ul>
<h3>☸️ Kubernetes Node Role</h3>
<ul>
<li><strong>Control Plane (The Brain):</strong> 리소스 효율을 위해 <code>Taint</code>를 조정하여 Argo CD(GitOps Controller)를 배치했습니다.</li>
<li><strong>Worker 1 (The Face):</strong> MetalLB와 Ingress-NGINX를 배치하여 외부 요청에 대한 응답 경로를 최단거리로 유지합니다.</li>
<li><strong>Worker 2 (The Eye):</strong> Prometheus, Loki 등 리소스 소모가 큰 관측성 워크로드를 앱 워크로드와 격리하여 상호 간섭을 방지했습니다.</li>
</ul>
<hr>
<h2>4. Engineering Design Decisions</h2>
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;Q1. 왜 Argo CD를 Control Plane에 배치했나요?&lt;/b&gt;&lt;/summary&gt;
<p>제한된 워커 노드 자원을 애플리케이션 실행에 집중시키기 위함입니다. 관리 평면인 Argo CD를 Control Plane에 배치하여 GitOps 운영 축과 애플리케이션 실행 축을 명확히 분리했습니다.</p>
&lt;/details&gt;
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;Q2. 왜 Grafana를 클러스터 외부에 두었나요?&lt;/b&gt;&lt;/summary&gt;
<p>클러스터 전면 장애 상황에서도 대시보드는 렌더링되어야 하며, 이를 통해 실시간으로 데이터를 조회하여 장애 원인을 파악하기 위해서입니다. Grafana가 클러스터 내부에 있다면 클러스터 장애 시 모니터링 수단 자체가 사라지는 단일 장애점(SPOF)이 됩니다.</p>
&lt;/details&gt;
&lt;details&gt;
&lt;summary&gt;&lt;b&gt;Q3. 알림 전송에 AlertManager를 선택한 이유는 무엇인가요?&lt;/b&gt;&lt;/summary&gt;
<p>AlertManager는 단순 알림 전송을 넘어 실무에서 필수적인 알림 운영 기능을 제공하기 때문입니다.</p>
<ul>
<li><strong>Grouping:</strong> 동일 원인으로 발생한 다수의 알림을 묶어 Slack 알림 폭탄을 방지합니다.</li>
<li><strong>Inhibition:</strong> 노드 다운 시 해당 노드 위의 파드 알림을 자동으로 억제하여 근본 원인에 집중할 수 있습니다.</li>
<li><strong>Silencing:</strong> 정기 점검 시간에 알림을 일시 차단하여 불필요한 노이즈를 제거합니다.</li>
<li><strong>Routing:</strong> 심각도(Critical/Warning)에 따라 서로 다른 채널로 알림을 분기할 수 있습니다.</li>
</ul>
<p>Grafana Alerting은 메트릭과 로그를 함께 보며 조건을 설정하기에 편리하지만, 위 기능들의 운영 성숙도는 AlertManager가 더 높다고 판단했습니다.</p>
&lt;/details&gt;
<hr>
<h2>🔗 Related Resources</h2>
<ul>
<li><a href="https://claude.ai/chat/Architecture">🗺️ Architecture Hub</a></li>
<li><a href="https://claude.ai/chat/Ingress-Traffic-Flow">🌐 Ingress &amp; Traffic Flow</a></li>
<li><a href="https://claude.ai/chat/GitOps-Repository-Strategy">🔄 GitOps Strategy</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># 🖥️ Infrastructure Architecture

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
| **Platform** | `Platform Server` | Ubuntu 22.04 | CI/CD Hub & Monitoring UI | ![GitLab](https://img.shields.io/badge/GitLab-330F63?style=for-the-badge&logo=gitlab&logoColor=white)<br>![Grafana](https://img.shields.io/badge/Grafana-F46D22?style=for-the-badge&logo=grafana&logoColor=white) |
| **K8s CP** | `Control Plane` | K8s (kubeadm) | Cluster Control & GitOps | ![K8s_API](https://img.shields.io/badge/K8s_API-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)<br>![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white) |
| **K8s W1** | `Worker Node 1` | K8s (kubeadm) | Traffic Entry & Services | ![Ingress](https://img.shields.io/badge/Ingress_NGINX-009639?style=for-the-badge&logo=nginx&logoColor=white)<br>![Microservices](https://img.shields.io/badge/Microservices-2496ED?style=for-the-badge&logo=docker&logoColor=white) |
| **K8s W2** | `Worker Node 2` | K8s (kubeadm) | Observability Data Plane | ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)<br>![Loki](https://img.shields.io/badge/Loki-F46D22?style=for-the-badge&logo=grafana&logoColor=white) |

---

## 2. Infrastructure Data Flow (Integrated)

인프라 간의 제어권과 데이터 수집 흐름을 시각화합니다.

[![Integrated Architecture](./docs/images/image_224e60.png)](./docs/images/image_224e60.png)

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

---

## 🔗 Related Resources

* [[🗺️ Architecture Hub](https://claude.ai/chat/Architecture)](Architecture)
* [[🌐 Ingress & Traffic Flow](https://claude.ai/chat/Ingress-Traffic-Flow)](Ingress-Traffic-Flow)
* [[🔄 GitOps Strategy](https://claude.ai/chat/GitOps-Repository-Strategy)](GitOps-Repository-Strategy)