# 🚀 Build & Deploy (Implementation Guide)

> [!TIP]
> 본 문서는 베어메탈(Bare-metal) 환경에서 완전한 GitOps 파이프라인을 갖춘 Kubernetes 클러스터를 단계적으로 구축하기 위한 구현 가이드 허브입니다. 각 Phase는 `scripts/` 디렉토리의 자동화 스크립트로 실행 가능합니다.

---

## 🗺️ Build & Deploy Phases

시스템 구축은 의존성을 고려하여 총 5단계(Phase)로 진행됩니다. 단계별 상세 구축 명령어 및 과정은 해당 링크에서 확인할 수 있습니다.

| Phase | 단계 (상세 가이드 링크) | 핵심 컴포넌트 | 자동화 스크립트 | 주요 검증 포인트 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | [**Phase 1 - GitLab CI & Registry**](Phase-1---GitLab-CI-&-Registry) | ![GitLab](https://img.shields.io/badge/GitLab-330F63?style=flat-square&logo=gitlab&logoColor=white) ![Docker](https://img.shields.io/badge/Registry-2496ED?style=flat-square&logo=docker&logoColor=white) | `gitlab-https-bootstrap.sh` | Registry Push/Pull 정상 동작 확인 |
| **2** | [**Phase 2 - K8s Cluster (kubeadm)**](Phase-2---Kubernetes-Cluster-(kubeadm)) | ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) | `node-setup.sh` · `k8s-master-init.sh` | Control Plane 및 Worker 노드 `Ready` 상태 |
| **3** | [**Phase 3 - Argo CD & Ingress**](Phase-3---Argo-CD-&-Ingress) | ![Ingress](https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white) ![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white) | `k8s-bootstrap-phase3.sh` · `metallb-ippool.sh` | Ingress 외부 트래픽 진입 및 대시보드 접속 |
| **4** | [**Phase 4 - GitOps Repo Strategy**](Phase-4---GitOps-Repo-Strategy-&-Kustomize) | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) | `repo-auto.sh` | App/Config Repo 분리 및 매니페스트 구조화 |
| **5** | [**Phase 5 - CI/CD Integration**](Phase-5---CI/CD-Integration) | ![GitLab CI](https://img.shields.io/badge/CI-330F63?style=flat-square&logo=gitlab&logoColor=white) ![ArgoCD CD](https://img.shields.io/badge/CD-EF7B4D?style=flat-square&logo=argo&logoColor=white) | `install-ca-containerd.sh` | `Git Push ➔ CI ➔ GitOps Update ➔ Argo Sync` |

---

## ✅ Master Validation Checklist

각 Phase 완료 후, 다음 단계로 넘어가기 전 반드시 확인해야 할 상태 점검 리스트입니다. (상세 검증 증빙은 [Validation Evidence](Validation-Evidence) 페이지 참고)

- [ ] **Phase 1:** 플랫폼 서버에서 컨테이너 레지스트리로 이미지 Push/Pull 성공 여부
- [ ] **Phase 2:** `kubectl get nodes` 출력 결과 모든 노드의 상태가 `Ready` 인지 확인
- [ ] **Phase 3:** 브라우저를 통해 Ingress를 통과하여 Argo CD UI에 정상 접속되는지 확인
- [ ] **Phase 4:** Argo CD가 Config 저장소와 정상적으로 연결(Connection Status: Successful)되었는지 확인
- [ ] **Phase 5:** 개발자가 코드를 커밋했을 때, 클러스터의 파드가 새로운 이미지 버전으로 자동 롤링 업데이트되는지 확인

---

## 🔗 Related Documents

* [🗺️ Architecture Hub](Architecture) : 구축 전 전체 설계도 리뷰
* [🛠️ Troubleshooting](Troubleshooting) : 구축 과정에서 발생한 에러 및 해결 과정 기록
* [📋 Validation Evidence](Validation-Evidence) : 최종 파이프라인 동작 시연 및 모니터링 증빙 자료
