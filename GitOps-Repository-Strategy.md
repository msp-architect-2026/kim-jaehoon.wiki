# 🔄 GitOps Repository Strategy

![GitLab](https://img.shields.io/badge/GitLab_CI-330F63?style=for-the-badge&logo=gitlab&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)

> [!IMPORTANT]
> 본 프로젝트는 애플리케이션 소스 코드와 인프라 배포 명세서를 물리적으로 분리하는 **2-Repo 전략(App Repo & Config Repo)**을 채택하여, CI(지속적 통합)와 CD(지속적 배포)의 책임을 명확히 격리한 GitOps를 구현했습니다.

---

## 1. CI/CD & GitOps Pipeline Flow

코드 커밋부터 클러스터 배포까지 이어지는 전체 자동화 파이프라인입니다.

> [!TIP]
> **Push(CI) & Pull(CD) Architecture**
> 빌드와 이미지 푸시는 GitLab CI가 주도(Push)하고, 클러스터로의 배포는 내부의 Argo CD가 감지하여 당겨가는(Pull) 구조입니다.

[![CI/CD GitOps Platform](https://raw.githubusercontent.com/msp-architect-2026/kim-jaehoon/main/docs/images/cicd-gitops-platform.png)](https://raw.githubusercontent.com/msp-architect-2026/kim-jaehoon/main/docs/images/cicd-gitops-platform.png)

> 그림 1: GitLab CI와 Argo CD를 연동한 End-to-End GitOps 파이프라인

---

## 2. Repository Separation Strategy (2-Repo)

단일 레포지토리(Monorepo) 방식의 한계를 극복하기 위해 역할을 분리했습니다.

| 구분 | Application Repository (App Repo) | Configuration Repository (Config Repo) |
| :--- | :--- | :--- |
| **목적** | 애플리케이션 비즈니스 로직 및 테스트 코드 관리 | 쿠버네티스 배포용 Manifest 및 Helm Chart 관리 |
| **관리 대상** | Source Code, `Dockerfile`, `.gitlab-ci.yml` | `deployment.yaml`, `values.yaml`, `Chart.yaml` |
| **트리거** | 개발자의 `git push` | CI 파이프라인의 이미지 태그 업데이트 커밋 |
| **주체 도구** | ![GitLab](https://img.shields.io/badge/GitLab_CI-330F63?style=flat-square&logo=gitlab&logoColor=white) (Build & Test) | ![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white) (Sync & Apply) |

---

## 3. Automated Pipeline Lifecycle

개발자가 코드를 푸시한 순간부터 발생하는 일련의 자동화 프로세스입니다.

1. **Code Commit:** 개발자가 기능 구현 후 App Repo에 코드를 푸시합니다.
2. **CI Pipeline (Build):** GitLab Runner가 트리거되어 소스 코드를 빌드하고 컨테이너 이미지를 생성합니다.
3. **Image Push:** 생성된 이미지를 GitLab Container Registry에 푸시합니다.
4. **Manifest Update (The Bridge):** GitLab CI의 마지막 단계에서 Config Repo를 Clone한 뒤, 새롭게 빌드된 이미지 태그로 Helm `values.yaml`을 수정하고 다시 Commit & Push합니다. 현재는 Google Online Boutique의 Helm 차트를 기반으로 운영하고 있으며, 환경별 설정 분리와 패치 관리를 위해 Kustomize overlay 구조로 전환을 계획하고 있습니다.
5. **GitOps Sync (Deploy):** Control Plane에 위치한 Argo CD가 Config Repo의 변경을 감지하고, 클러스터의 상태를 선언된 Manifest와 동일하게 자동 동기화(Sync)합니다.

---

## 4. Engineering Design Decisions

<details>
<summary><b>Q1. 왜 App Repo와 Config Repo를 분리했나요?</b></summary>

세 가지 엔지니어링 이점 때문입니다.

1. **무한 루프 방지:** 설정 변경 커밋이 다시 앱 빌드를 트리거하는 CI 무한 루프를 원천 차단합니다.
2. **권한 분리:** 개발자는 App Repo에만 접근하고, 인프라 담당자는 Config Repo를 관리하여 보안 및 책임 소재를 명확히 합니다.
3. **버전 관리의 순수성:** 인프라 상태(Config)의 롤백이 필요할 때 애플리케이션 소스 코드(App)의 버전 히스토리에 영향을 주지 않고 독립적으로 롤백할 수 있습니다.
</details>

<details>
<summary><b>Q2. 왜 GitLab CI로 직접 배포(Push)하지 않고 Argo CD(Pull)를 사용하나요?</b></summary>

**보안(Security)**과 **자기 치유(Self-Healing)** 능력 때문입니다. GitLab CI가 클러스터에 직접 배포하려면 클러스터의 `kubeconfig` 권한을 CI 서버에 부여해야 하는 보안 취약점이 발생합니다. 반면, 클러스터 내부에 있는 Argo CD가 외부 저장소를 감시하고 당겨오는(Pull) 방식을 사용하면 자격 증명이 클러스터 외부로 유출되지 않으며, 누군가 수동으로 리소스를 수정하더라도 Git 상태로 즉각 원복(Self-Healing)시킬 수 있습니다.
</details>

<details>
<summary><b>Q3. 현재 Helm을 사용하고 있는데 Kustomize로 전환하려는 이유는 무엇인가요?</b></summary>

현재는 Google Online Boutique의 Helm 차트를 그대로 사용하고 있습니다. Helm은 패키지 단위의 배포와 버전 관리에 강점이 있지만, 환경별(dev/staging/prod) 설정 분리가 필요할 때 `values.yaml`이 복잡해지는 한계가 있습니다. Kustomize는 base 매니페스트를 수정하지 않고 overlay 방식으로 환경별 패치를 적용할 수 있어, GitOps 원칙인 선언적 상태 관리에 더 적합한 구조입니다.
</details>

---

## 🔗 Related Documents

* [🗺️ Architecture Hub](Architecture)
* [🖥️ Infrastructure Architecture](Infrastructure-Architecture)
* [📦 Application Architecture](Application-Architecture)
