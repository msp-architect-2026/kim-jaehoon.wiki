# 🏗️ MSP Architect 2026: DevOps Lab 인프라 구축

![Status](https://img.shields.io/badge/Status-In%20Progress-orange)
![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.28-blue?logo=kubernetes)
![GitOps](https://img.shields.io/badge/GitOps-ArgoCD-ef7b4d?logo=argo)
![GitLab](https://img.shields.io/badge/CI%2FCD-GitLab-fc6d26?logo=gitlab)

## 📖 프로젝트 개요 (Overview)
본 위키는 **Google Online Boutique** 마이크로서비스 데모 애플리케이션을 기반으로, 온프레미스(On-Premise) 환경에서 **Kubernetes + GitLab + Argo CD 기반 GitOps 배포 체계**를 구축하는 프로젝트의 공식 기술 문서입니다. 

단순한 컨테이너 배포를 넘어, 실무 수준의 CI/CD 분리 및 관찰 가능성(Observability) 확보를 목표로 합니다.

---

## 🎯 핵심 목표 (Core Objectives)
1. **온프레미스 K8s 자력 구축:** 클라우드 의존성 없이 Kubeadm, MetalLB, Ingress-NGINX를 활용한 베어메탈/VM 기반 클러스터링.
2. **완전한 GitOps 파이프라인:** GitLab CI(이미지 빌드/Push)와 Argo CD(K8s 동기화)의 역할을 완벽히 분리한 불변성(Immutable) 배포 구현.
3. **관찰 가능성 및 SRE 확보:** Prometheus, Loki, Grafana를 통합하여 메트릭과 로그 모니터링 체계 구축 및 부하 테스트(HPA) 검증.

---

## 📂 핵심 설계 문서 (Architecture & Design)
실무 운영 환경을 고려한 인프라 및 애플리케이션 설계 문서를 제공합니다. 상세 내용을 확인하려면 아래 링크를 클릭하세요.

| 분류 | 문서 명칭 | 핵심 내용 요약 |
|:---:|---|---|
| 🖥️ | [**User Interface (UI)**](User-Interface) | 프론트엔드 메인 화면 및 주요 마이크로서비스 연동 UI 흐름도 |
| 🔌 | [**API Specification**](API-Specification) | MSA 서비스 간 gRPC / REST 통신 규격 및 엔드포인트 |
| 💾 | [**Data Architecture (ERD)**](Data-Architecture) | Redis, JSON 등 서비스별 독립 데이터 저장소 구조 |
| ☁️ | [**Infrastructure Architecture**](Infrastructure-Architecture) | Kubeadm 클러스터 구성, 네트워크 및 노드 아키텍처 |
| 🚀 | [**Application Architecture**](Application-Architecture) | GitLab CI와 Argo CD를 연동한 파이프라인 흐름도 |

---

## 🗺️ 진행 로드맵 (Roadmap & Milestones)
현재 프로젝트의 구축 단계입니다. 상세 일정과 작업 내역은 칸반 보드에서 관리됩니다.

- [x] **Phase 0.** Foundation (네트워크 및 기본 환경 구성)
- [ ] **Phase 1.** Platform (사설 GitLab + Registry 구축)
- [ ] **Phase 2.** Kubernetes Cluster (Kubeadm + CNI + Storage)
- [ ] **Phase 3.** Gateway & Argo CD (MetalLB, Ingress, ArgoCD)
- [ ] **Phase 4.** GitOps 설계 (Kustomize 배포 구조화)
- [ ] **Phase 5.** CI/CD 파이프라인 자동 연동
- [ ] **Phase 6.** Observability (모니터링 및 알림 스택)
- [ ] **Phase 7.** Advanced (Terraform, HPA, 부하테스트)

---

## 🗃️ 저장소 분리 전략 (Repository Strategy)
안전한 GitOps 운영을 위해 소스코드와 배포 매니페스트 저장소를 엄격히 분리합니다.
* 📦 **`app-repo`**: 애플리케이션 소스 코드 및 GitLab CI 파이프라인 (`.gitlab-ci.yml`) 보관
* ⚙️ **`gitops-repo`**: Kustomize 기반의 Kubernetes 배포 선언 상태(Manifests) 보관 (Argo CD 감시 대상)

---

## 🛠️ 주요 기술 스택 (Tech Stack)
* **Platform & CI:** `GitLab`, `GitLab Container Registry`, `GitLab Runner`
* **Orchestration & CD:** `Kubernetes (kubeadm)`, `Argo CD`, `Kustomize`
* **Network:** `MetalLB (L2)`, `Ingress-NGINX`
* **Observability:** `Prometheus`, `Grafana`, `Loki`, `Alertmanager`