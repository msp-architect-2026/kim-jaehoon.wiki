# 🏗️ MSP Architect 2026: DevOps Lab (On-Prem GitOps Platform)

![Status](https://img.shields.io/badge/Status-In%20Progress-orange)
![Kubernetes](https://img.shields.io/badge/Kubernetes-kubeadm%20v1.28-blue)
![GitOps](https://img.shields.io/badge/GitOps-Argo%20CD-ef7b4d)
![GitLab](https://img.shields.io/badge/CI%2FCD-GitLab-fc6d26)

이 위키는 온프레미스 환경에서 **GitLab CI + Argo CD 기반 GitOps 배포 체계**를 구축하고, 그 과정의 기술적 의사결정과 트러블슈팅을 기록한 기술 문서입니다.

---

## 🎯 Engineering Objectives (핵심 원칙)
단순한 툴 설치를 넘어, 아래 3가지 실무적 원칙을 지키며 설계했습니다.

1. **Immutable Delivery:** 이미지 태그는 `commit SHA`로 관리하며 `latest` 태그 사용을 철저히 배제하여 롤백 안정성을 확보합니다.
2. **CI/CD Separation:** GitLab CI는 '빌드/푸시'만 담당하고, K8s 배포 권한은 오직 Argo CD만 가지도록 역할을 분리했습니다.
3. **Evidence-Driven:** "돌아간다"가 아닌 "눈에 보인다"를 목표로, 모니터링 대시보드와 알림 수신 증빙을 필수 완료 기준으로 삼았습니다.

---

## 🧱 Platform Architecture

* **Infra Node (Mini PC):** GitLab (SCM/CI), Container Registry, GitLab Runner
* **Target Cluster (kubeadm):** Control Plane x1, Worker x2 (Ingress, Argo CD, App)
* **Repository Strategy:**
  * 📦 `app-repo`: 애플리케이션 소스 및 GitLab CI 파이프라인 (`.gitlab-ci.yml`)
  * ⚙️ `gitops-repo`: Kustomize 매니페스트 (Argo CD 감시 대상, 선언적 상태 유지)

---

## 📚 Documentation Index

*(💡 면접관 팁: 현재 작성이 완료된, 자신 있게 보여줄 수 있는 문서만 링크를 걸어두세요. 빈 문서는 치우세요.)*

### 1. Architecture & Design
* [Infrastructure & Network Architecture](링크)
* [GitOps Repository Strategy & Kustomize Design](링크)

### 2. Build & Deploy Procedures
* [Phase 1: CI Pipeline & Registry Configuration](링크)
* [Phase 2: On-Premise Kubernetes(kubeadm) Cluster Provisioning](링크)
* [Phase 3: CD Pipeline (Argo CD & Ingress) Setup](링크)

### 3. Operations & Observability
* [🔥 Troubleshooting Log (장애 진단 및 해결 기록)](링크)
* [Operations Runbook (장애 대응 및 롤백 절차)](링크)

---

## ✅ Deployment Flow Evidence (작동 증빙)
이 플랫폼의 파이프라인이 정상 작동함을 보여주는 핵심 증빙 자료입니다.

* [ ] 1. Code Push ➔ CI 빌드 ➔ Registry Push 성공 캡처
* [ ] 2. Argo CD Sync 및 Pod 재시작(Rolling Update) 캡처
* [ ] 3. Grafana 대시보드 리소스 모니터링 캡처
* [ ] 4. Alertmanager 장애 감지 및 Slack 알림 수신 캡처