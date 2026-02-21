# 🚀 Phase 3 - Ingress + Argo CD

> **목적:** Kubernetes 클러스터에 **Ingress-NGINX**와 **Argo CD**를 설치하고,  
> 외부 접근 경로 및 GitOps 저장소 접근 인증을 구성하여 **배포 제어 평면(CD Control Plane)** 을 준비합니다.

---

## 1. Scope

Phase 3에서는 아래 항목을 다룹니다.

- Ingress-NGINX 설치 및 외부 접근 방식 결정
- Argo CD 설치 (`argocd` namespace)
- Argo CD UI 접근 확인 (NodePort 또는 Port-Forward)
- Argo CD의 GitOps 저장소 접근 인증(repo credentials) 구성
- 기본 운영 확인 (Argo CD 서버/컨트롤러 상태)

> 💡 **Note:** Argo CD `Application` 생성 및 GitOps 리포 구조(kustomize `base/overlays`)는 **Phase 4**에서 다룹니다.

---

## 2. Target Outcome (Phase Goal)



이 단계의 최종 목표:
- [x] Ingress-NGINX 설치 완료
- [x] 외부 접근 방식 결정 (NodePort 시작, 필요 시 MetalLB 확장)
- [x] Argo CD 설치 완료
- [x] Argo CD UI 접속 가능
- [x] Argo CD ↔ `gitops-repo` 인증 연결 성공

**Exit Criteria:**
- **Ingress 외부접속 가능**
- **Argo CD UI 접속 가능**
- **Argo CD repo 연결 성공**

---

## 3. Prerequisites

- [x] Phase 2 완료 (3노드 Ready + kube-system 정상)
- [x] `kubectl` 사용 가능 (kubeconfig 설정 완료)
- [x] 클러스터에서 인터넷/매니페스트 접근 가능 (필요 시)
- [x] GitLab / gitops-repo 준비 완료
- [x] GitOps 접근용 계정/토큰(PAT or Deploy Token) 준비

---

## 4. Configuration Decisions

### 4.1 Ingress External Access Strategy
- **초기 선택:** `NodePort`
- **이유:** 가장 단순하고 빠르게 외부 접근 검증 가능
- **확장 옵션:** `MetalLB`로 `LoadBalancer` 방식 전환 가능

### 4.2 Argo CD Exposure Strategy
- **초기 선택:** `NodePort` 또는 `kubectl port-forward`
- **이유:** 초기 구축/검증 단계에서는 운영 단순성 우선
- **향후 옵션:** Ingress + 도메인 + TLS

### 4.3 Repo Credentials Strategy
- **방식:** Kubernetes Secret (Argo CD repository secret)
- **권장:** GitOps 읽기 전용 토큰/계정 사용
- **주의:** `secret-type=repository` 라벨 필수

### 4.4 HTTP / HTTPS Git URL Handling
- **주의:** Argo CD repo secret의 `url` 값은 실제 접근 가능한 형식이어야 함
- **실무 팁:** `http://` / `https://` 스킴 누락 시 repo 연결 실패 가능

---

## 5. Deliverables (Phase Output)

**Phase 3 결과물:**
- [x] `ingress-nginx` 설치
- [x] `argocd` namespace 생성 및 Argo CD 설치
- [x] `argocd-server` 서비스 외부 접근 설정 (NodePort 등)
- [x] Argo CD 초기 로그인 가능
- [x] Argo CD repo secret 생성 및 `gitops-repo` 연결 성공

---

## 6. Validation Checklist

### 6.1 Ingress-NGINX
- [x] `ingress-nginx` namespace 생성/확인
- [x] Ingress controller pod Running
- [x] Service 타입(NodePort / LoadBalancer) 확인
- [x] 테스트 ingress 적용 시 라우팅 확인 (가능하면)

### 6.2 Argo CD Installation
- [x] `argocd` namespace 생성
- [x] Argo CD 주요 pod Running
- [x] `argocd-server` rollout 완료
- [x] UI 접근 가능

### 6.3 Argo CD Repo Connectivity
- [x] Argo repo secret 생성
- [x] `argocd.argoproj.io/secret-type=repository` 라벨 적용
- [x] repo URL/계정/토큰 입력값 검증
- [x] Argo CD에서 repo 연결 상태 정상

---

## 7. Execution Notes (Commands Used)

> 💡 **Note:** 아래 명령은 대표 예시입니다. 실제 호스트/IP/토큰/URL은 문서에 직접 노출하지 않고 마스킹합니다.

### 7.1 Helm 설치 (필요 시)
```bash
curl -fsSL [https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3](https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3) | bash
helm version
```

### 7.2 Ingress-NGINX 설치 (Helm)
```bash
helm repo add ingress-nginx [https://kubernetes.github.io/ingress-nginx](https://kubernetes.github.io/ingress-nginx)
helm repo update

helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  -n ingress-nginx \
  --create-namespace \
  --set controller.service.type=NodePort
```
**상태 확인:**
```bash
kubectl get pods -n ingress-nginx
kubectl get svc -n ingress-nginx
```
> 참고: LoadBalancer 타입으로 설치했는데 EXTERNAL-IP가 `<pending>`이면 MetalLB 미구성 상태일 수 있음. 초기에는 NodePort로 검증하고, 이후 MetalLB 적용을 고려합니다.

### 7.3 Argo CD 설치
```bash
kubectl create namespace argocd
kubectl apply -n argocd -f [https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml](https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml)
```
**롤아웃 확인:**
```bash
kubectl -n argocd rollout status deploy/argocd-server --timeout=900s
kubectl get pods -n argocd
```

### 7.4 Argo CD UI 노출 (NodePort 방식)
```bash
kubectl -n argocd patch svc argocd-server -p '{"spec":{"type":"NodePort"}}'
kubectl -n argocd get svc argocd-server
```
**초기 비밀번호 확인:**
```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d && echo
```
> 대안: 로컬 검증 시 `kubectl port-forward svc/argocd-server -n argocd 8080:443`

### 7.5 Argo CD Repo Secret 생성 (GitOps 저장소 연결)
```bash
kubectl -n argocd create secret generic repo-gitops-repo \
  --from-literal=type=git \
  --from-literal=url="http://<gitlab-host>/<namespace>/gitops-repo.git" \
  --from-literal=username="<read-user>" \
  --from-literal=password="<read-token>" \
  --dry-run=client -o yaml | kubectl apply -f -
```
**라벨 적용:**
```bash
kubectl -n argocd label secret repo-gitops-repo \
  argocd.argoproj.io/secret-type=repository --overwrite
```
**검증 (예시):**
```bash
kubectl -n argocd get secret repo-gitops-repo -o yaml
kubectl -n argocd get secret repo-gitops-repo -o jsonpath='{.data.url}' | base64 -d; echo
```

---

## 8. Validation Evidence
실제 결과는 스크린샷/터미널 출력 캡처로 보강합니다.

**Evidence Items:**
- [ ] `kubectl get pods -n ingress-nginx` 결과 캡처
- [ ] `kubectl get svc -n ingress-nginx` 결과 캡처 (NodePort/LoadBalancer 상태)
- [ ] `kubectl get pods -n argocd` 결과 캡처
- [ ] Argo CD 로그인 화면 캡처
- [ ] Argo CD UI에서 repo 연결 성공 상태 캡처
- [ ] repo secret URL/base64 확인 결과 캡처 (민감정보 마스킹)

---

## 9. Known Issues / Troubleshooting Summary
상세 이력은 `Troubleshooting Log`에 누적 기록하며, 여기에는 Phase 3에서 자주 발생하는 대표 이슈만 요약합니다.

### 9.1 Ingress Service EXTERNAL-IP가 `<pending>`
* **증상:** LoadBalancer 타입 서비스가 외부 IP를 못 받음
* **원인:** 베어메탈/로컬 환경에서 클라우드 LB가 없음 (MetalLB 미설치)
* **대응:** 초기에는 NodePort로 운영/검증하고, 이후 MetalLB 설치하여 LoadBalancer 방식 지원

### 9.2 Argo CD UI 접근 불가
* **증상:** 브라우저에서 접속 안 됨 / NodePort 확인 불가
* **원인:** 서비스 타입 미변경, 방화벽/포트 문제, 잘못된 노드 IP 접근
* **대응:** `argocd-server` svc 타입 확인(NodePort), 방화벽/보안그룹/로컬 네트워크 접근성 점검

### 9.3 Argo CD repo 연결 실패 (URL 스킴 누락)
* **증상:** repo secret은 생성됐지만 Argo CD에서 연결 실패
* **원인:** url 값에 `http://` 또는 `https://` 누락
* **대응:** repo URL 형식 재확인, secret 재생성 또는 patch 후 URL base64 디코딩 확인으로 검증

### 9.4 Repo secret 생성했는데 Argo CD가 인식 못함
* **증상:** secret 존재하지만 repo 목록/연결에 반영 안 됨
* **원인:** `argocd.argoproj.io/secret-type=repository` 라벨 누락
* **대응:** 라벨 적용 후 재확인

### 9.5 HTTP GitLab / TLS 이슈
* **증상:** repo 연결 또는 이후 image pull 시 인증/TLS 관련 오류
* **원인:** HTTP 사용, self-signed TLS 신뢰 미설정
* **대응:** 초기엔 기능 검증 우선. 이후 HTTPS 전환 시 Argo/노드(containerd) 신뢰 설정 정리

---

## 10. Security Notes (Phase 3)
- [ ] GitOps repo 연결 토큰은 읽기 전용 권한 사용 권장
- [ ] PAT/Deploy Token 값은 문서/스크린샷에 노출 엄격히 금지
- [ ] repo secret YAML 공유 시 username, password 마스킹
- [ ] Argo CD admin 초기 비밀번호는 확인 후 정책에 따라 변경 권장
- [ ] NodePort UI 노출은 내부망 한정 운영 (외부 공개 지양)

---

## 11. Exit Criteria (Phase Completion)
**Phase 3 완료 기준:**
- [x] Ingress-NGINX 설치 및 외부 접근 경로 확보
- [x] Argo CD 설치 완료
- [x] Argo CD UI 접속 가능
- [x] Argo CD ↔ `gitops-repo` 연결 성공
- [x] Phase 4 진행 가능한 배포 제어 평면 준비 완료

---

## 12. Handover to Next Phase
**다음 단계:** [Phase 4 - GitOps Repo Design (Kustomize)](Phase-4-GitOps-Structure)

Phase 4에서는 아래를 진행합니다:
1. `gitops-repo`의 base/overlays 구조 설계
2. 이미지 태그 관리 방식 정리
3. Argo CD Application 생성 및 sync 정책 구성

---

## 13. Related Documents
* [Build & Deploy Index](Build-Deploy-Index)
* [Operations Runbook](Operations-Runbook)
* [Troubleshooting Log](Troubleshooting-Log)
* [Infrastructure Architecture](Infrastructure-Architecture)
* [Application Architecture](Application-Architecture)

> **Status:** Verified  
> **Last Updated:** 2026-02-21  
> **Owner:** MSP Architect 2026