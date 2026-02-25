# 🏗️ Architecture

온프레미스 GitOps 플랫폼의 아키텍처 문서 허브입니다.  
(인프라 구성, 애플리케이션 흐름, GitOps 저장소 구조 등)

---

## 📌 Overview

- **Platform:** On-Prem (Mini PC + Local VM Cluster)
- **Orchestration:** Kubernetes (kubeadm)
- **Delivery:** GitLab CI + Argo CD (GitOps)
- **Observability:** Prometheus / Grafana / Loki / Alertmanager

---

## 🧭 Architecture Docs

- [Infrastructure Architecture](Infrastructure-Architecture)
- [Application Architecture](Application-Architecture)
- [GitOps Repository Strategy](GitOps-Repository-Strategy)
- [Ingress / Traffic Flow](Ingress-Traffic-Flow) <!-- 선택 -->
- [Security Notes](Security-Notes) <!-- 선택 -->

---

## ✅ What to Explain in This Section

- 왜 이 구조로 설계했는지
- 노드 역할 분리 이유 (Control Plane / Worker)
- GitLab, Argo CD, Ingress, Observability 배치 이유
- 트래픽/배포 흐름의 전체 연결 구조

---

## 🔗 Related

- [🚀 Build & Deploy](Build-Deploy)
- [🛠️ Troubleshooting](Troubleshooting)
- [✅ Validation Evidence](Validation-Evidence)
- [🏠 Home](Home)