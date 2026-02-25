# 🚀 Build & Deploy

구축 및 배포 절차(Phase) 문서 허브입니다.  
실제 작업 순서와 검증 포인트를 단계별로 정리합니다.

---

## 📌 Build & Deploy Flow

1. GitLab / Registry / Runner 구성
2. Kubernetes(kubeadm) 클러스터 구성
3. Ingress + Argo CD 구성
4. GitOps Repo 구조 정리 (Kustomize)
5. CI/CD 연동 (push → build → gitops update → sync)

---

## 🧭 Phase Docs

- [Phase 1 - GitLab CI & Registry](Phase-1-GitLab-Registry)
- [Phase 2 - Kubernetes Cluster (kubeadm)](Phase-2-Kubernetes-Cluster)
- [Phase 3 - Argo CD & Ingress](Phase-3-ArgoCD-Ingress)
- [Phase 4 - GitOps Repo Strategy & Kustomize](Phase-4-GitOps-Kustomize)
- [Phase 5 - CI/CD Integration](Phase-5-CICD-Integration)

---

## ✅ Validation Points (요약)

- [ ] Registry push/pull 동작 확인
- [ ] kubeadm 클러스터 노드 Ready 확인
- [ ] Ingress 외부 진입 확인
- [ ] Argo CD repo 연결 및 Sync 확인
- [ ] Git push → CI → GitOps update → Argo Sync 흐름 확인

---

## 🔗 Related

- [🏗️ Architecture](Architecture)
- [🛠️ Troubleshooting](Troubleshooting)
- [✅ Validation Evidence](Validation-Evidence)
- [🏠 Home](Home)