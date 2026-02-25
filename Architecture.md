# 🏗️ Architecture

온프레미스 GitOps 플랫폼의 설계 문서 허브입니다.  
인프라 구성, 애플리케이션 흐름, GitOps 저장소 구조를 이 섹션에서 관리합니다.

---

## 📌 Overview

- **Platform:** On-Prem (Mini PC + Local VM Cluster)
- **Kubernetes:** kubeadm 기반 3노드 클러스터
- **Delivery:** GitLab CI + Argo CD (GitOps)
- **Observability:** Prometheus / Grafana / Loki / Alertmanager

---

## 🧭 Architecture Docs

- [Infrastructure Architecture](Infrastructure-Architecture)
- [Application Architecture](Application-Architecture)
- [GitOps Repository Strategy](GitOps-Repository-Strategy)

> 필요하면 아래 페이지 추가
- [Ingress & Traffic Flow](Ingress-Traffic-Flow)
- [Security Notes](Security-Notes)

---

## ✅ 이 섹션에서 설명할 것

- 왜 이 구조로 설계했는지
- Mini PC / K8s Cluster 역할 분리 이유
- GitLab / Argo CD / Ingress / Observability 연결 구조
- 운영 관점에서의 장점 (재현성, 롤백, 관찰 가능성)


