# MSP Architect 2026: DevOps Lab Wiki

GitLab CI, Argo CD, Prometheus 기반 온프레미스 GitOps 플랫폼 구축 및 운영 문서입니다.

> **Role:** Infra / Platform 구축 (GitLab CI, kubeadm, Argo CD, Observability)  
> **Status:** Core 구축 완료, CI/CD 자동화 및 운영 증빙 고도화 중

---

## ✅ Proof of Work (증빙)

* [✅ Pipeline Flow: Code Push ➔ Registry ➔ Argo Sync](링크)
* [✅ Alerting: Alertmanager ➔ Slack 수신 내역](링크)
* [✅ Argo CD Sync / Rollback Evidence](링크)
* [✅ Grafana / Loki Observability Evidence](링크)

---

## 🧭 Start Here

* [🏗️ Architecture](링크)
* [🚀 Build & Deploy](링크)
* [🛠️ Troubleshooting](링크)
* [✅ Validation Evidence](링크)

---

## Core Principles

* **Immutable Delivery:** 이미지 태그는 `commit SHA`만 사용 (`latest` 배제)
* **CI/CD Separation:** CI(GitLab)는 빌드/푸시, CD(Argo CD)는 배포(Sync)로 권한 완벽 분리
* **Evidence-Driven:** 모든 파이프라인 흐름 및 장애 해결은 스크린샷과 로그로 증빙

---

## Documentation Index

### 1. Architecture
* [Infrastructure & Network Architecture](링크)
* [GitOps Repository Strategy & Kustomize Design](링크)

### 2. Build & Deploy
* [Phase 1: GitLab CI & Container Registry Setup](링크)
* [Phase 2: Kubernetes (kubeadm) Cluster Provisioning](링크)
* [Phase 3: Argo CD & Ingress Configuration](링크)

### 3. Operations & Observability
* [🔥 Troubleshooting Log (장애 진단 및 해결 기록)](링크)
* [Operations Runbook (장애 대응 및 롤백 절차)](링크)

### 4. Validation Evidence
* [✅ Pipeline Flow: Code Push ➔ Registry ➔ Argo Sync](링크)
* [✅ Alerting: Alertmanager ➔ Slack 수신 내역](링크)

---

## Meta

* **Last Updated:** 2026-02-25
* **Status:** In Progress