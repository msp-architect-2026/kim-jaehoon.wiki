# 🏗️ Architecture Hub

> [!TIP]
> **GitOps Pipeline:** GitLab(CI) ➔ Argo CD(CD) ➔ K8s Cluster(Run)

---

## 🗺️ Integrated Architecture

[![Integrated Architecture](https://raw.githubusercontent.com/msp-architect-2026/kim-jaehoon/main/docs/images/mainarchitecture.png)](https://raw.githubusercontent.com/msp-architect-2026/kim-jaehoon/main/docs/images/mainarchitecture.png)

 * End-to-End GitOps 파이프라인 통합 구조도*

CI/CD를 담당하는 플랫폼 서버와 실제 워크로드가 실행되는 Kubernetes 클러스터를 의도적으로 분리했습니다. 플랫폼 장애가 런타임에 영향을 주지 않으며, Observability 워크로드는 애플리케이션 워크로드와 격리된 별도 노드에서 동작합니다.

---

## 📂 Architecture Docs

| 도메인 | 상세 설계 문서 | 핵심 스택 / 키워드 |
| :--- | :--- | :--- |
| 🖥️ **Infra** | [Infrastructure Architecture](Infrastructure-Architecture) | On-Prem Bare-Metal, Ubuntu 22.04, kubeadm |
| 📦 **App** | [Application Architecture](Application-Architecture) | Microservices, Helm Chart, gRPC |
| 🔄 **GitOps** | [GitOps Repository Strategy](GitOps-Repository-Strategy) | Repo Split(App/Config), Branch Strategy |
| 🌐 **Network** | [Ingress & Traffic Flow](Ingress-Traffic-Flow) | MetalLB, Nginx Ingress, Cert-manager |
| 🔒 **Security** | [Security Notes](Security-Notes) | RBAC, Network Policy, Sealed Secrets |
