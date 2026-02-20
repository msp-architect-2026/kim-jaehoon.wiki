# Application Architecture (GitOps CI/CD)

## 1. Git 저장소 분리 전략
* **app-repo:** 애플리케이션 소스코드 및 GitLab CI 파이프라인 구성 (`.gitlab-ci.yml`)
* **gitops-repo:** Kubernetes 배포 선언 상태(Manifests) 보관, Kustomize 기반 환경 분리(base/overlays)

## 2. 배포 파이프라인 흐름도
```mermaid
sequenceDiagram
    participant Dev as Developer
    participant AppRepo as GitLab (app-repo)
    participant Registry as Container Registry
    participant GitOpsRepo as GitLab (gitops-repo)
    participant Argo as Argo CD (K8s)

    Dev->>AppRepo: 1. 애플리케이션 코드 Push
    AppRepo->>Registry: 2. CI: 이미지 빌드 및 Push
    AppRepo->>GitOpsRepo: 3. CI: Kustomize 이미지 태그 업데이트 (Commit SHA)
    Argo->>GitOpsRepo: 4. 변경사항 감지 (Auto Sync)
    Argo->>Argo: 5. Kubernetes 클러스터 배포 (Self-healing)