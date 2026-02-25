# 🏗️ Architecture Hub

> [!TIP]
> **GitOps Pipeline:** GitLab(CI) ➔ Argo CD(CD) ➔ K8s Cluster(Run)

---

## 🗺️ Integrated Architecture

[![Integrated Architecture](https://raw.githubusercontent.com/msp-architect-2026/kim-jaehoon/devops-lab-infra/docs/images/mainarchitecture.png)](https://raw.githubusercontent.com/msp-architect-2026/kim-jaehoon/devops-lab-infra/docs/images/mainarchitecture.png)
*그림 1: End-to-End GitOps 파이프라인 통합 구조도*

---

## 📂 Architecture Docs

| 도메인 | 상세 설계 문서 | 핵심 스택 / 키워드 |
| :--- | :--- | :--- |
| 🖥️ **Infra** | [Infrastructure Architecture](Infrastructure-Architecture) | Mini PC Cluster, Ubuntu 22.04, kubeadm |
| 📦 **App** | [Application Architecture](Application-Architecture) | Microservices, Helm Chart, gRPC |
| 🔄 **GitOps** | [GitOps Repository Strategy](GitOps-Repository-Strategy) | Repo Split(App/Config), Branch Strategy |
| 🌐 **Network** | [Ingress & Traffic Flow](Ingress-Traffic-Flow) | MetalLB, Nginx Ingress, Cert-manager |
| 🔒 **Security** | [Security Notes](Security-Notes) | RBAC, Network Policy, Sealed Secrets |