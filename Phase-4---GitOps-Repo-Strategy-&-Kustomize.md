# 🚀 Phase 4: GitOps Repo Strategy & Kustomize

> **Objective:** GitLab API를 활용하여 Application과 Infrastructure 저장소를 자동 프로비저닝하고, 환경별(Dev/Prod) 설정을 효율적으로 관리하기 위한 **Kustomize 기반의 레포지토리 구조**를 설계합니다.

---

## 🗺️ Repository Architecture

[![Repo Strategy](https://raw.githubusercontent.com/msp-architect-2026/kim-jaehoon/main/docs/images/cicd-gitops-platform.png)](https://raw.githubusercontent.com/msp-architect-2026/kim-jaehoon/main/docs/images/cicd-gitops-platform.png)
*(그림 1: App Repo와 Config Repo의 물리적 분리 및 파이프라인 연동 구조)*


---


## 1. Automation & Provisioning (GitLab API)

자체 제작한 `repo_Auto.sh` 스크립트를 통해 수동 작업을 배제하고 보안 자격 증명을 자동화합니다.

| 작업 항목 | 상세 내용 및 엔지니어링 포인트 | 핵심 API / 파라미터 |
| :--- | :--- | :--- |
| **Project Creation** | GitLab API(v4)를 사용하여 App/Config 2-Repo 자동 생성 | `POST /projects` |
| **Token Lifecycle** | Registry Pull, Argo Read, CI Push용 전용 토큰 3종 발급 | `Deploy Tokens API` |
| **CI/CD Variables** | 이미지 태그 업데이트를 위한 자격 증명을 App Repo 변수로 자동 등록 | `variables API` |


---


## 2. Directory Structure (Kustomize Strategy)

환경별 중복을 최소화하고 재사용성을 극대화하기 위한 저장소 내부 설계입니다.

### 📂 Config Repository (Infrastructure-as-Code)

| 경로 (Path) | 역할 및 포함 내용 | 비고 |
| :--- | :--- | :--- |
| **base/** | Deployment, Service 등 모든 환경 공통 매니페스트 | 표준 템플릿 |
| **overlays/dev/** | 개발 환경 전용 설정 (Replica 수, Ingress 도메인 등) | `kustomization.yaml` |
| **overlays/prod/** | 운영 환경 전용 설정 (Resource Limit, 고가용성 설정 등) | `kustomization.yaml` |


---


## 3. Engineering Design Decisions

### Q1. 왜 GitLab API로 프로젝트를 생성하고 변수를 자동 등록하나요?
저장소가 늘어날 때마다 수동으로 토큰을 복사/붙여넣기 하는 과정에서 발생하는 **휴먼 에러를 원천 차단**하기 위함입니다. 스크립트 기반의 자동화는 인프라의 확장성과 일관성을 보장하며, 자격 증명 누락으로 인한 빌드 실패를 방지합니다.

### Q2. 왜 Helm 대신 Kustomize를 overlays 구조로 사용했나요?
순수 YAML 구조를 유지하면서도 환경별 차이점만 오버레이(Overlay) 할 수 있어 가독성이 높고, 별도의 템플릿 문법 학습 없이도 **쿠버네티스 네이티브한 설정 관리**가 가능하기 때문입니다. 특히 베어메탈 환경에서 빠른 디버깅에 유리합니다.


---


## ✅ 4. Validation (검증 포인트)

- [ ] **GitLab Projects:** 지정한 Namespace 내에 프로젝트 2개가 정상 생성되었는지 확인.
- [ ] **CI Variables:** App Repo의 `Settings > CI/CD > Variables`에 토큰 정보가 등록되었는지 확인.
- [ ] **Kustomize Build:** 로컬에서 `kubectl kustomize overlays/dev` 실행 시 매니페스트 정상 출력 여부.


---


## 🔗 Related Documents
* ⏭️ **Next Phase:** [Phase 5 - CI/CD Integration](Phase-5---CI/CD-Integration)
* 🏠 **Home:** [Build & Deploy 허브](Build-&-Deploy)