# 배포 파이프라인 (CI/CD)

## 개요

본 문서는 GitLab CI와 Argo CD로 구성된 CI/CD 파이프라인의 전체 구조, 각 스테이지의 동작 방식, 보안 설계, 그리고 운영 중 발생한 트러블슈팅을 기록합니다.

**전체 흐름**
```
코드 push (app-repo)
  → GitLab CI 트리거
      → Stage 1: build  — docker build + Registry push
      → Stage 2: gitops — values.yaml image.tag 갱신
          → Argo CD auto-sync
              → 클러스터 Rolling Update
```

---

## 파이프라인 구조

파이프라인은 두 개의 스테이지로 구성됩니다.
```yaml
stages:
  - build
  - gitops
```

| 스테이지 | 잡 이름 | 실행 조건 |
|---------|--------|---------|
| build | `build_boutique_images` | 모든 브랜치 push |
| gitops | `update_gitops_tags` | build 성공 후 |

---

## Stage 1 — build

### 동작 방식

`docker:27-cli` 이미지에서 실행되며, GitLab Runner의 `docker.sock`을 공유하여 호스트 Docker 데몬을 직접 사용합니다. DinD(Docker in Docker) 방식을 사용하지 않습니다.
```yaml
variables:
  DOCKER_HOST: "unix:///var/run/docker.sock"
  DOCKER_TLS_CERTDIR: ""
```

<details>
<summary><b>DinD를 사용하지 않은 이유</b></summary>

DinD는 컨테이너 안에서 별도 Docker 데몬을 실행합니다. Self-hosted GitLab Registry에 Self-signed CA 인증서를 신뢰 등록할 때 내부 데몬에도 별도로 CA를 주입해야 하며, 특권(privileged) 컨테이너가 필요합니다.

`docker.sock` 방식은 호스트 데몬을 그대로 사용하므로 Runner가 설치된 호스트에 CA가 한 번만 등록되면 충분하고, 특권 컨테이너가 불필요합니다.

</details>

### Registry 인증 및 CA 처리

Self-hosted GitLab Registry는 Self-signed 인증서를 사용합니다. CI 잡 실행 시 CA 인증서를 Docker certs.d에 동적으로 주입합니다.
```yaml
before_script:
  - mkdir -p "/etc/docker/certs.d/${REGISTRY_HOSTPORT}"
  - echo "$GITLAB_CA_CERT_B64" | base64 -d \
      > "/etc/docker/certs.d/${REGISTRY_HOSTPORT}/ca.crt"
  - docker login "${REGISTRY_HOSTPORT}" \
      -u "${CI_REGISTRY_USER}" --password-stdin
```

`GITLAB_CA_CERT_B64`는 CA 인증서를 base64로 인코딩한 값으로, GitLab CI Variable에 masked 상태로 저장됩니다. 잡 실행 시마다 디코딩하여 Docker가 신뢰할 수 있도록 주입합니다.

### 빌드 및 push

10개 서비스를 순차적으로 빌드합니다. 각 서비스 디렉터리에서 Dockerfile을 자동으로 탐색하고, 빌드 실패 시 해당 서비스를 실패 목록에 기록하되 나머지 서비스는 계속 빌드합니다.
```
이미지 태그: CI_COMMIT_SHORT_SHA (예: 8f0fcd7a)
이미지 경로: 192.168.x.x:5050/root/app-repo/{서비스명}:{SHA}
```

빌드 완료 후 이미지 태그를 `build.env` artifact로 저장하여 다음 스테이지에 전달합니다.
```yaml
artifacts:
  reports:
    dotenv: build.env
  expire_in: 1 hour
```

---

## Stage 2 — gitops

### 동작 방식

`alpine:3.20` 이미지에서 실행됩니다. `yq`를 사용하여 `gitops-repo`의 `values.yaml`에서 각 서비스의 `image.tag`를 `CI_COMMIT_SHORT_SHA`로 갱신하고 push합니다.
```yaml
needs: ["build_boutique_images"]
resource_group: boutique-gitops-update
```

`resource_group`을 지정하여 동시에 여러 파이프라인이 실행될 때 gitops 스테이지가 순차적으로 실행되도록 보장합니다.

### values.yaml 태그 갱신
```yaml
yq -i '
  (.services.{서비스명}.image.tag) = strenv(NEW_TAG)
' values.yaml
```

10개 서비스 각각에 대해 `image.tag`를 `CI_COMMIT_SHORT_SHA`로 갱신합니다. 변경 사항이 없으면 commit과 push를 스킵합니다.

### git push 및 race condition 방어

여러 파이프라인이 거의 동시에 실행될 경우, 먼저 push한 파이프라인이 gitops-repo를 변경하면 이후 파이프라인의 push가 충돌할 수 있습니다. 이를 방어하기 위해 push 실패 시 rebase 후 재시도합니다.
```bash
PUSH_RETRY=0
until git push origin "HEAD:${GITOPS_BRANCH}"; do
  PUSH_RETRY=$((PUSH_RETRY + 1))
  if [ $PUSH_RETRY -ge 3 ]; then
    echo "gitops push 최종 실패"
    exit 1
  fi
  echo "push 충돌 rebase 재시도 ${PUSH_RETRY}/3"
  git pull --rebase origin "${GITOPS_BRANCH}"
done
```

### CA 인증서 처리 (git SSL)

gitops-repo는 Self-signed HTTPS GitLab에서 clone합니다. alpine 이미지에는 해당 CA가 없으므로 CI Variable에서 디코딩하여 시스템 CA store에 등록합니다.
```bash
echo "$GITLAB_CA_CERT_B64" | base64 -d \
  > /usr/local/share/ca-certificates/gitlab-ca.crt
update-ca-certificates --fresh
git config --global http.sslCAInfo \
  /usr/local/share/ca-certificates/gitlab-ca.crt
```

### 토큰 보안

gitops-repo clone 시 토큰이 포함된 URL이 CI 로그에 노출되지 않도록 `set +x` 구간을 사용합니다.
```bash
set +x
AUTH_URL="$(echo "$GITOPS_REPO_URL" | \
  sed "s|https://|https://${GITOPS_PUSH_USER}:${GITOPS_PUSH_TOKEN}@|")"
git clone "$AUTH_URL" /tmp/gitops
set -x
```

---

## CI Variables

파이프라인 실행에 필요한 민감 정보는 모두 GitLab CI Variables로 관리합니다.

| 변수명 | 용도 | masked |
|--------|------|--------|
| `GITLAB_CA_CERT_B64` | GitLab CA 인증서 (base64) | O |
| `REGISTRY_HOSTPORT` | GitLab Registry 주소 | X |
| `GITOPS_PUSH_USER` | gitops-repo push 계정 | X |
| `GITOPS_PUSH_TOKEN` | gitops-repo push 토큰 | O |
| `GITOPS_REPO_URL` | gitops-repo HTTPS URL | X |

`GITLAB_ADMIN_TOKEN`과 `GITOPS_PUSH_TOKEN`은 역할을 분리합니다. API 호출용 토큰과 git push 전용 토큰을 분리하여, 토큰이 유출되더라도 피해 범위를 제한합니다.

---

## Argo CD auto-sync 연동

gitops-repo에 push가 완료되면 Argo CD가 변경을 감지하고 클러스터에 자동 반영합니다.
```yaml
# argocd-application.yaml
syncPolicy:
  automated:
    prune: true
    selfHeal: true
```

| 설정 | 효과 |
|------|------|
| `automated` | gitops-repo 변경 감지 시 자동 sync |
| `prune: true` | gitops-repo에서 제거된 리소스를 클러스터에서도 삭제 |
| `selfHeal: true` | 클러스터 리소스가 수동 변경되면 gitops-repo 상태로 복원 |

`selfHeal`이 활성화되어 있으므로 `kubectl`로 직접 리소스를 수정해도 Argo CD가 다음 sync 시 gitops-repo 상태로 되돌립니다. 모든 변경은 gitops-repo를 통해서만 이루어져야 합니다.

---

## 트러블슈팅

<details>
<summary><b>ImagePullBackOff — overlay images name 불일치</b></summary>

**현상**

파이프라인 성공 후 Argo CD sync는 완료되었으나 전 Pod에서 `ImagePullBackOff`가 발생했습니다.

**원인**

Kustomize overlay의 `images[].name` 필드에 GCR 전체 경로(`us-central1-docker.pkg.dev/google-samples/microservices-demo/adservice`)를 지정했으나, base YAML의 실제 이미지 필드는 짧은 이름(`adservice`)을 사용하고 있었습니다. Kustomize는 `name`이 정확히 일치해야 이미지를 교체합니다. 불일치로 인해 이미지 교체가 적용되지 않고 base의 원본 이미지를 그대로 pull 시도했습니다.

**해결**

`images[].name`을 base YAML의 실제 이미지 필드값인 짧은 이름으로 변경했습니다. 이후 Helm 전환으로 `values.yaml`의 `services.{서비스명}.image.name`이 짧은 이름을 직접 참조하도록 구조를 단순화했습니다.

</details>

<details>
<summary><b>gitops push race condition — 동시 파이프라인 충돌</b></summary>

**현상**

두 개의 파이프라인이 거의 동시에 실행될 때, gitops 스테이지에서 한 파이프라인의 push가 실패했습니다.

**원인**

두 파이프라인이 동일한 base commit에서 gitops-repo를 clone한 뒤, 먼저 push한 파이프라인이 HEAD를 앞으로 이동시키면서 이후 파이프라인의 push가 non-fast-forward로 거부되었습니다.

**해결**

`resource_group: boutique-gitops-update`로 gitops 스테이지의 동시 실행을 차단하고, push 실패 시 `git pull --rebase` 후 최대 3회 재시도하는 로직을 추가했습니다.

</details>