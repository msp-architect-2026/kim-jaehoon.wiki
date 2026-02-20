# 🏗️ MSP Architect 2026: DevOps Lab (On-Prem GitOps Platform)

![Status](https://img.shields.io/badge/Status-In%20Progress-orange)
![Kubernetes](https://img.shields.io/badge/Kubernetes-kubeadm%20v1.28-blue?logo=kubernetes)
![GitOps](https://img.shields.io/badge/GitOps-Argo%20CD-ef7b4d?logo=argo)
![GitLab](https://img.shields.io/badge/CI%2FCD-GitLab-fc6d26?logo=gitlab)
![Observability](https://img.shields.io/badge/Observability-Prometheus%20%2B%20Loki-5c6ac4)

> **목적:** 온프레미스 환경에서 **GitLab CI + Container Registry + Argo CD 기반 GitOps 배포 체계**를 구축하고,  
> **관찰 가능성(Observability) + 운영 증빙(Evidence)**까지 포함한 실무형 DevOps 플랫폼을 문서화합니다.

---

## 📌 Executive Summary

이 위키는 **Google Online Boutique** 마이크로서비스 애플리케이션을 기준으로, 아래 목표를 검증하는 공식 기술 문서입니다.

- **On-Prem Kubernetes 자력 구축** (kubeadm 기반)
- **CI(빌드/푸시)와 CD(동기화/배포)의 역할 분리**
- **GitOps 기반 선언적 배포 + 롤백 가능성 확보**
- **Prometheus / Loki / Alertmanager 기반 운영 가시성 확보**

---

## 🧭 Quick Navigation

| 영역 | 설명 | 링크 |
|---|---|---|
| 🏗️ Architecture | 인프라/앱/네트워크/보안 설계 문서 | [Architecture Index](https://github.com/msp-architect-2026/kim-jaehoon/wiki/ArchitectureIndex) |
| 🚀 Build & Deploy | Phase 0~5 구축 절차 및 배포 흐름 | 준비중 |
| 🛠️ Operations | 운영 절차, 롤백, 장애 대응 Runbook | [Operations Runbook](https://github.com/msp-architect-2026/kim-jaehoon/wiki/OperationsRunbook) |
| 📊 Observability | 모니터링/로그/알림 설계 및 설정 | 준비중 |
| ✅ Validation & Evidence | 배포 성공/장애복구/테스트 증빙 모음 | 준비중 |
| 📄 Engineering Records | ADR, Troubleshooting, Postmortem | [Troubleshooting Log](https://github.com/msp-architect-2026/kim-jaehoon/wiki/TroubleshootingLog) |

---

## 🧱 System Overview

### Platform Components
- **Mini PC (Platform Node)**
  - GitLab (SCM + CI)
  - GitLab Container Registry
  - GitLab Runner
- **Local VM Cluster (kubeadm)**
  - Control Plane x1
  - Worker x2
  - Ingress-NGINX / Argo CD / App Workloads
- **GitOps**
  - `app-repo`: application source + CI pipeline
  - `gitops-repo`: kustomize manifests (Argo CD watches)
- **Observability**
  - Prometheus, Alertmanager, Loki
  - Grafana (dashboard & log query)
  - Slack (alert delivery)

---

## 🎯 Engineering Objectives

### 1) Immutable Delivery
- 이미지 태그는 **`commit SHA` 기반**으로 관리
- `latest` 태그 사용 금지 (재현성/롤백성 확보)

### 2) CI/CD Responsibility Separation
- **GitLab CI**: Build / Test / Push / GitOps repo update
- **Argo CD**: 선언 상태(sync) 기반 배포
- 배포 권한과 빌드 권한을 분리하여 운영 안정성 확보

### 3) Evidence-Driven Operations
- “구축 완료”가 아니라 **검증 가능한 증빙** 중심
- 배포 흐름, 장애 복구, 알람 수신, 대시보드 스크린샷 기록

---

## 🗂️ Documentation Map

### Architecture
- [Infrastructure Architecture](Infrastructure-Architecture)
- [Application Architecture](Application-Architecture)
- [Network Architecture](Network-Architecture)
- [Security Architecture](Security-Architecture)
- [Data Architecture (ERD)](Data-Architecture)
- [API Specification](API-Specification)
- [UI / User Flows](User-Interface)

### Build & Deploy
- [Phase 0 - Environment Foundation](Phase-0-Foundation)
- [Phase 1 - GitLab / Registry / Runner](Phase-1-Platform)
- [Phase 2 - Kubernetes Cluster (kubeadm)](Phase-2-Kubernetes-Cluster)
- [Phase 3 - Ingress + Argo CD](Phase-3-Gateway-ArgoCD)
- [Phase 4 - GitOps Repo Design (Kustomize)](Phase-4-GitOps-Structure)
- [Phase 5 - CI/CD Pipeline Integration](Phase-5-CI-CD-Integration)

### Operations & Reliability
- [Operations Runbook](Operations-Runbook)
- [Release Procedure](Release-Procedure)
- [Rollback Procedure](Rollback-Procedure)
- [Incident Response](Incident-Response)
- [Troubleshooting Log](Troubleshooting-Log)

### Observability
- [Monitoring Architecture](Monitoring-Architecture)
- [Dashboards](Dashboards)
- [Alerts & Routing (Alertmanager → Slack)](Alerts-Routing)
- [Logging (Loki / Promtail)](Logging-Architecture)

### Validation & Evidence
- [Deployment Flow Evidence](Deployment-Flow-Evidence)
- [Load Test & HPA Validation](LoadTest-HPA-Validation)
- [Recovery / Rollback Evidence](Recovery-Evidence)
- [Screenshots Index](Screenshots-Index)

### Engineering Records
- [ADR Index](ADR-Index)
- [Decision Log](Decision-Log)
- [Postmortems](Postmortems)

---

## 📈 Program Status (Roadmap Dashboard)

| Phase | Name | Status | Exit Criteria |
|---|---|---:|---|
| Phase 0 | Foundation | ✅ Done | 네트워크/시간 동기화/기본 환경 준비 완료 |
| Phase 1 | Platform (GitLab/Registry/Runner) | ✅ Done / 🔄 In Progress | Registry push/pull + Runner pipeline 실행 |
| Phase 2 | Kubernetes Cluster (kubeadm) | ✅ Done | 3 nodes Ready + kube-system 정상 |
| Phase 3 | Gateway & Argo CD | ✅ Done | Ingress 외부접속 + Argo UI + repo 연결 |
| Phase 4 | GitOps Repo Design | ✅ Done | Kustomize overlay 구조 + Argo App 연결 |
| Phase 5 | CI/CD Integration | 🔄 In Progress | push → CI → gitops update → Argo sync 자동 |
| Phase 6 | Observability & Alerts | ⏳ Planned | 대시보드 + 알람 3개 + Slack 수신 |
| Phase 7 | Advanced Validation | ⏳ Planned | 부하테스트 / HPA / 장애복구 검증 |

---

## 🗃️ Repository Strategy

### `app-repo` (Source of Build)
애플리케이션 소스코드 및 CI 파이프라인을 관리합니다.

**Contains**
- Application source
- Dockerfile(s)
- `.gitlab-ci.yml`
- Tests / build scripts

### `gitops-repo` (Source of Deployment Truth)
Kubernetes 배포 선언 상태를 관리하며, Argo CD의 감시 대상입니다.

**Contains**
- `base/`
- `overlays/dev`
- Kustomize image tag updates
- Namespace / ingress / deployment manifests

---

## 🔐 Security & Secret Management (Summary)

- 토큰/비밀번호/인증서/내부 IP는 **문서에 값 그대로 기록하지 않음**
- `.env`, kubeconfig, PAT, deploy token은 **Git commit 금지**
- Registry / GitOps 인증은 Kubernetes Secret 및 GitLab Token 정책으로 관리
- 상세 정책은 [Security Notes](Security-Notes) 참조

---

## ✅ Evidence-First Completion Criteria

이 프로젝트는 “설치 완료”보다 아래 증빙을 기준으로 완료를 판단합니다.

- [ ] `code push → CI success → registry push → gitops commit → Argo sync → pod restart` 전체 흐름 캡처
- [ ] Argo CD diff / sync history / rollback 화면 캡처
- [ ] Grafana dashboard 1개 이상 + Loki 로그 조회 캡처
- [ ] Alertmanager firing & resolve + Slack 수신 캡처
- [ ] Troubleshooting 문서에 실제 이슈/원인/해결 기록

---

## 👤 Document Ownership

- **Owner:** MSP Architect 2026 (DevOps Lab)
- **Audience:** Infra / DevOps / Platform Engineering learners & reviewers
- **Last Updated:** YYYY-MM-DD
- **Status:** In Progress