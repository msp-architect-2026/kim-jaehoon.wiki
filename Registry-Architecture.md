# 저장소 및 컨테이너 레지스트리

## 개요

이 프로젝트는 소스 코드, 컨테이너 이미지, GitOps 매니페스트를 세 개의 저장소로 분리하여 관리한다.
모든 저장소는 온프레미스 자체 호스팅 GitLab EE 위에서 운영되며,
컨테이너 이미지는 GitLab 내장 Container Registry를 통해 배포된다.

---

## 저장소 구성

```
GitLab (self-hosted)
  ├── app-repo       ← 애플리케이션 소스 코드 + Dockerfile + .gitlab-ci.yml
  └── gitops-repo    ← Kubernetes 매니페스트 (Helm / Kustomize)

GitLab Container Registry
  └── <GITLAB_REGISTRY>/root/app-repo/<service-name>:<commit-sha>
```

### 역할 분리 원칙

| 저장소 | 관리 대상 | 변경 주체 |
|---|---|---|
| app-repo | 소스 코드, Dockerfile, CI 파이프라인 | 개발자 |
| gitops-repo | Kubernetes 매니페스트, 이미지 태그 | CI 파이프라인 (자동) |
| Container Registry | 빌드된 컨테이너 이미지 | GitLab CI (자동) |

app-repo와 gitops-repo를 분리한 이유는 **애플리케이션 변경과 배포 설정 변경의 히스토리를 독립적으로 추적**하기 위해서다.
단일 레포에서 관리하면 코드 커밋과 매니페스트 변경이 섞여 배포 이력 추적이 어려워진다.

---

## GitLab 구성

### 설치 환경

| 항목 | 값 |
|---|---|
| OS | Rocky Linux 9 |
| 에디션 | GitLab EE (Enterprise Edition) |
| 배포 방식 | Docker Compose |
| 프로토콜 | HTTPS (자체 서명 CA 인증서) |
| Container Registry 포트 | 5050 |

GitLab을 HTTPS로 구성한 이유는 GitLab CI Runner와 Kubernetes 노드가
레지스트리에서 이미지를 pull할 때 평문 통신(HTTP)을 허용하지 않기 때문이다.
자체 서명 인증서를 사용하므로 모든 클라이언트(Runner, K8s 노드, Argo CD)에
CA 인증서를 별도로 신뢰 등록해야 한다.

<details>
<summary>docker-compose.yml 핵심 구조</summary>

```yaml
services:
  gitlab:
    image: gitlab/gitlab-ee:18.9.0-ee.0
    ports:
      - "80:80"
      - "443:443"
      - "8022:22"      # SSH
      - "5050:5050"    # Container Registry
    volumes:
      - /home/gitlab/config:/etc/gitlab
      - /home/gitlab/logs:/var/log/gitlab
      - /home/gitlab/data:/var/opt/gitlab

  gitlab-runner:
    image: gitlab/gitlab-runner:alpine-v18.9.0
    volumes:
      - /home/gitlab-runner:/etc/gitlab-runner
      - /var/run/docker.sock:/var/run/docker.sock
```

</details>

---

## CA 인증서 배포

GitLab이 자체 서명 CA로 HTTPS를 운영하므로, 이 CA를 신뢰해야 하는 모든 컴포넌트에 인증서를 배포해야 한다.

| 컴포넌트 | 신뢰 등록 위치 | 이유 |
|---|---|---|
| K8s 워커 노드 (containerd) | `/etc/containerd/certs.d/<GITLAB_REGISTRY>/ca.crt` | 이미지 pull 시 TLS 검증 |
| OS 레벨 | `/usr/local/share/ca-certificates/gitlab-ca.crt` | curl, git 등 시스템 도구 |
| Argo CD repo-server | `argocd-tls-certs-cm` ConfigMap | gitops-repo clone 시 TLS 검증 |
| GitLab Runner | `--tls-ca-file` 옵션 | CI 파이프라인 내 git/docker 명령 |

CA 인증서 배포가 누락된 노드에서는 이미지 pull 시 `x509: certificate signed by unknown authority` 에러가 발생한다.

<details>
<summary>노드별 CA 등록 명령어</summary>

```bash
# OS 레벨 신뢰 등록 (Ubuntu)
sudo cp ca.crt /usr/local/share/ca-certificates/gitlab-ca.crt
sudo update-ca-certificates

# containerd 신뢰 등록
sudo mkdir -p /etc/containerd/certs.d/<GITLAB_REGISTRY>
sudo cp ca.crt /etc/containerd/certs.d/<GITLAB_REGISTRY>/ca.crt
sudo systemctl restart containerd
```

</details>

---

## Container Registry

### 이미지 네이밍 규칙

```
<GITLAB_REGISTRY>/root/app-repo/<service-name>:<CI_COMMIT_SHORT_SHA>
```

예시:
```
<GITLAB_REGISTRY>/root/app-repo/frontend:a1b2c3d4
<GITLAB_REGISTRY>/root/app-repo/cartservice:a1b2c3d4
```

태그로 `latest` 대신 `CI_COMMIT_SHORT_SHA`를 사용하는 이유는 **이미지와 소스 커밋의 1:1 추적**을 위해서다.
`latest` 태그는 어느 커밋에서 빌드된 이미지인지 알 수 없어 롤백 시 신뢰할 수 없다.

### imagePullSecret

Kubernetes 클러스터가 GitLab Private Registry에서 이미지를 pull하려면
인증 정보를 Secret으로 등록해야 한다.

```bash
kubectl -n boutique create secret docker-registry gitlab-regcred \
  --docker-server=<GITLAB_REGISTRY> \
  --docker-username=<REGISTRY_PULL_USER> \
  --docker-password=<REGISTRY_PULL_TOKEN>
```

이 Secret은 `boutique` 네임스페이스의 모든 Deployment에 자동 주입된다.
Kustomize overlay의 `patches` 블록이 모든 Deployment에 `imagePullSecrets`를 추가한다.

```yaml
patches:
  - patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: not-used
      spec:
        template:
          spec:
            imagePullSecrets:
              - name: gitlab-regcred
    target:
      kind: Deployment
```

---

## app-repo 구조

app-repo는 Google Online Boutique 소스 코드를 기반으로 구성된다.
직접 비즈니스 로직을 작성한 것이 아니라, 공개된 이커머스 MSA 소스를 가져와
인프라 파이프라인 위에서 운영하는 것이 이 프로젝트의 목적이다.

```
app-repo/
  ├── adservice/         ← 서비스별 소스 코드 + Dockerfile
  ├── cartservice/
  ├── checkoutservice/
  ├── currencyservice/
  ├── emailservice/
  ├── frontend/
  ├── paymentservice/
  ├── productcatalogservice/
  ├── recommendationservice/
  ├── shippingservice/
  └── .gitlab-ci.yml     ← CI 파이프라인 정의
```

loadgenerator는 부하 발생기로 서비스 운영과 무관하여 제외했다.

### 토큰 보안 처리

app-repo push 시 GitLab 토큰을 URL에 직접 삽입하지 않고
git credential helper를 사용하여 `.git/config` 및 로그에 토큰이 노출되지 않도록 처리했다.

```bash
git config --global credential.helper store
printf "https://root:%s@%s\n" "${GITLAB_ADMIN_TOKEN}" "${GITLAB_HOST}" \
  > ~/.git-credentials
chmod 600 ~/.git-credentials

git push -u origin main

# push 완료 후 즉시 credential 제거
rm -f ~/.git-credentials
git config --global --unset credential.helper
```

---

## gitops-repo 구조

gitops-repo는 Kubernetes 매니페스트를 관리한다.
Argo CD가 이 레포의 상태를 감지하여 클러스터에 자동 동기화한다.

```
gitops-repo/
  └── apps/boutique/
        ├── base/
        │     ├── adservice.yaml       ← Google 원본 매니페스트 (로컬 저장)
        │     ├── cartservice.yaml
        │     ├── ... (10개 서비스)
        │     └── kustomization.yaml   ← 로컬 파일 참조
        └── overlays/
              └── dev/
                    └── kustomization.yaml  ← CI가 이미지 태그 자동 갱신
```

### v1 → v2 구조 변경

초기(v1)에는 `base/kustomization.yaml`이 GitHub raw URL을 원격 참조했다.
이 방식은 Argo CD가 GitHub 파일을 직접 추적하지 못해 리소스 수정 후 Sync해도 반영되지 않는 문제가 있었다.

v2에서는 Google Online Boutique 공식 레포에서 `kubernetes-manifests/`를 직접 clone하여
`base/` 디렉터리에 로컬로 저장하는 방식으로 전환했다.
이후 리소스 수정은 `base/*.yaml` 파일을 직접 편집하고 commit → push → Argo CD Sync로 반영한다.

### 이미지 태그 자동 갱신 흐름

CI 파이프라인이 빌드 완료 후 gitops-repo의 overlay 파일에서 이미지 태그를 자동으로 업데이트한다.

```
코드 push (app-repo)
  └── GitLab CI build + push → Registry
        └── gitops-repo overlays/dev/kustomization.yaml 태그 갱신 (yq)
              └── Argo CD auto-sync → K8s rolling update
```

```yaml
# overlays/dev/kustomization.yaml — CI가 자동 관리
images:
  - name: adservice
    newName: <GITLAB_REGISTRY>/root/app-repo/adservice
    newTag: a1b2c3d4   ← CI_COMMIT_SHORT_SHA로 자동 갱신
```

> `overlays/dev/kustomization.yaml`의 `images[].newTag`는 CI가 자동으로 관리한다.
> 수동으로 수정하지 않는다. 리소스(requests/limits) 수정은 `base/*.yaml`을 직접 편집한다.

---

## 관련 페이지

- CI/CD 파이프라인 상세 → [배포 파이프라인 (CI/CD)](CI-CD-Workflow)
- Argo CD GitOps 설정 → [매니페스트 관리 (Helm)](Kustomize-Strategy)
- 트러블슈팅 TS-02 (ImagePullBackOff) → [트러블슈팅 아카이브](Troubleshooting-Archive#ts-02)

---

*마지막 업데이트: 2026-03*
