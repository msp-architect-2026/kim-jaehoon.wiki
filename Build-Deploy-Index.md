# 🚀 Build & Deploy Index

> **목적:** Phase 0 ~ Phase 5까지의 구축/배포 실행 절차, 검증 기준, 증빙(Evidence) 문서를 탐색하는 인덱스 페이지입니다.

---

## Scope

이 섹션은 아래 내용을 다룹니다.

- 환경 준비 (네트워크 / 시간 동기화 / 기본 설정)
- Mini PC 플랫폼 구축 (GitLab / Registry / Runner)
- kubeadm 기반 Kubernetes 클러스터 구축
- Ingress + Argo CD 구성
- GitOps 저장소 구조 설계 (Kustomize)
- GitLab CI ↔ Argo CD 연동 (자동 배포 흐름)

---

## Phase Navigation

### Foundation
- [Phase 0 - Environment Foundation](Phase-0-Foundation)

### Platform
- [Phase 1 - GitLab / Registry / Runner](Phase-1-Platform)

### Kubernetes Cluster
- [Phase 2 - Kubernetes Cluster (kubeadm)](Phase-2-Kubernetes-Cluster)

### Gateway & CD
- [Phase 3 - Ingress + Argo CD](Phase-3-Gateway-ArgoCD)

### GitOps Design
- [Phase 4 - GitOps Repo Design (Kustomize)](Phase-4-GitOps-Structure)

### CI/CD Integration
- [Phase 5 - CI/CD Pipeline Integration](Phase-5-CI-CD-Integration)

---

## Delivery Flow Summary

```text
Developer Push (app-repo)
  → GitLab CI (build/test)
  → Container Registry push (commit SHA tag)
  → gitops-repo image tag update commit
  → Argo CD detects change
  → Sync to Kubernetes
  → Pod rollout / self-heal
```

---

## Status Snapshot

| Phase | Title | Status | Exit Criteria |
| :---: | --- | :---: | --- |
| **0** | Foundation | ✅ Done | 네트워크/시간 동기화/기본 환경 준비 완료 |
| **1** | Platform | ✅ Done | Registry push/pull + Runner pipeline 실행 |
| **2** | Kubernetes Cluster | ✅ Done | 3 nodes Ready + kube-system 정상 |
| **3** | Gateway & Argo CD | ✅ Done | Ingress 외부접속 + Argo UI + repo 연결 |
| **4** | GitOps Repo Design | ✅ Done | Kustomize overlay 구조 + Argo App 연결 |
| **5** | CI/CD Integration | 🔄 In Progress | push → CI → gitops update → Argo sync 자동 |

---

## Evidence Policy

각 Phase 문서는 아래 기준으로 작성합니다.

- **What was done** (실행한 작업)
- **How it was validated** (검증 방법)
- **Evidence** (스크린샷 / 명령 결과)
- **Issues encountered** (문제점)
- **Links to troubleshooting** (트러블슈팅 문서 연결)

---

## Related Documents
* [Architecture Index](ArchitectureIndex)
* [Operations Runbook](Operations-Runbook)
* [Troubleshooting Log](Troubleshooting-Log)

> **Status:** Active  
> **Last Updated:** 2026-02-21  
> **Owner:** MSP Architect 2026