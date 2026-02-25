# 🏗️ Architecture Hub

온프레미스 GitOps 플랫폼의 전체 설계도와 상세 도메인별 아키텍처를 관리하는 허브입니다.  
이 문서는 시스템의 확장성, 가용성, 그리고 자동화된 운영 체계를 정의합니다.

---

## 🗺️ Integrated Architecture

> [!TIP]
> **핵심 흐름:** GitLab(Code) → GitLab Runner(Build) → Argo CD(Deploy) → K8s Cluster(Run)
> 이미지를 클릭하면 원본 크기로 볼 수 있습니다.

[![Integrated Architecture](./docs/images/mainarchitecture.png)](./docs/images/mainarchitecture.png)

*그림 1: 온프레미스 환경의 End-to-End GitOps 파이프라인 통합 구조도*

---

## 📂 Architecture Docs

단순한 문서 연결을 넘어, 각 영역의 핵심 기술적 의사결정을 포함합니다.

| 분류 | 상세 설계 문서 | 핵심 키워드 및 기술 스택 |
| :--- | :--- | :--- |
| 🖥️ **Infra** | [Infrastructure Architecture](Infrastructure-Architecture) | Mini PC Cluster, Ubuntu 22.04, K3s/K8s, CNI, CSI |
| 📦 **App** | [Application Architecture](Application-Architecture) | Microservices, Docker, Helm Chart, Resource Quota |
| 🔄 **GitOps** | [GitOps Repository Strategy](GitOps-Repository-Strategy) | App/Config Repo Split, Branching Strategy, OIDC |
| 🌐 **Network** | [Ingress & Traffic Flow](Ingress-Traffic-Flow) | MetalLB, Nginx Ingress Controller, TLS(Cert-manager) |
| 🔒 **Security** | [Security Notes](Security-Notes) | RBAC, Network Policy, HashiCorp Vault/Sealed Secrets |

---

## 📈 Design Principles
* **Automation:** 모든 인프라와 앱 설정은 코드로 관리(IaC)됩니다.
* **Visibility:** 프로메테우스와 그라파나를 통한 전 계층 모니터링을 지향합니다.
* **Resilience:** 노드 장애 시에도 서비스 연속성을 보장하는 고가용성 설계를 원칙으로 합니다.