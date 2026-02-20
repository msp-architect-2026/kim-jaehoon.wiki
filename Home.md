# 🏗️ MSP Architect 2026: DevOps Lab 인프라 구축

![Status](https://img.shields.io/badge/Status-In%20Progress-orange)
![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.28-blue?logo=kubernetes)
![GitOps](https://img.shields.io/badge/GitOps-ArgoCD-ef7b4d?logo=argo)
![GitLab](https://img.shields.io/badge/CI%2FCD-GitLab-fc6d26?logo=gitlab)

## 📖 프로젝트 개요 (Project Overview)
본 위키는 **Google Online Boutique** 마이크로서비스 애플리케이션을 기반으로, 온프레미스(On-Premise) 환경에서 **Kubernetes + GitLab + Argo CD 기반 GitOps 배포 체계**를 구축하는 프로젝트의 공식 기술 문서입니다.

---

## 📂 핵심 설계 문서 (Architecture & Design)

실무 운영 환경을 고려한 인프라 및 애플리케이션 설계 문서를 제공합니다. 상세 내용을 확인하려면 아래 링크를 클릭하세요.

| 분류 | 문서 명칭 | 핵심 내용 요약 |
|:---:|---|---|
| 🖥️ | [**User Interface (UI)**](User-Interface) | 프론트엔드 메인 화면 및 주요 마이크로서비스 연동 UI 흐름도 |
| 🔌 | [**API Specification**](API-Specification) | MSA 서비스 간 gRPC / REST 통신 규격 및 주요 엔드포인트 |
| 💾 | [**Data Architecture (ERD)**](Data-Architecture) | Redis, JSON 등 마이크로서비스별 독립 데이터 저장소 구조 |
| ☁️ | [**Infrastructure Architecture**](Infrastructure-Architecture) | Kubeadm 클러스터 구성, MetalLB 네트워크 및 노드 아키텍처 |
| 🚀 | [**Application Architecture**](Application-Architecture) | GitLab CI와 Argo CD를 연동한 불변성(Immutable) GitOps 파이프라인 |

---

## 🛠️ 주요 기술 스택 (Tech Stack)
* **Platform & CI:** `GitLab`, `GitLab Container Registry`, `GitLab Runner`
* **Orchestration & CD:** `Kubernetes (kubeadm)`, `Argo CD`, `Kustomize`
* **Network:** `MetalLB (L2)`, `Ingress-NGINX`
* **Observability:** `Prometheus`, `Grafana`, `Loki`