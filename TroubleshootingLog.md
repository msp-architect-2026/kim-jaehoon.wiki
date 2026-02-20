# 🧾 Troubleshooting Log

**목적:** 구축/운영 중 발생한 실제 이슈의 증상, 원인, 해결 과정을 기록합니다.  
**원칙:** “무슨 문제가 있었는지”보다 **왜 생겼고, 어떻게 재발 방지할지**를 남깁니다.

---

## 📌 기록 규칙
- **Issue ID**: `TS-001`, `TS-002` 형식
- **Phase**: Phase 0~7 중 어디서 발생했는지
- **Verification**: 해결 후 검증 명령어/증거 남기기
- **Prevention**: 재발 방지 포인트 작성

---

## 📝 Entry Template (복붙용)

### [TS-XXX] 이슈 제목
* **Date:** YYYY-MM-DD
* **Phase:** Phase X
* **Severity:** Low / Medium / High
* **Symptoms:**
  * 예: `denied: access forbidden`
  * 예: `ImagePullBackOff`
* **Impact:**
  * 무엇이 안 되었는지
* **Root Cause:**
  * 실제 원인
* **Resolution:**
  * 조치 내용
* **Verification:**
```bash
# 확인 명령어
```
* **Prevention / Follow-up:**
  * 재발 방지 방법

---

## 🚨 해결된 이슈 목록 (Resolved Issues)

### [TS-001] Registry Push Denied (denied: access forbidden)
* **Date:** YYYY-MM-DD
* **Phase:** Phase 1 (Platform)
* **Severity:** Medium
* **Symptoms:**
  * `docker push <registry-host:port>/<group>/<project>/<image>:<tag>` 실행 시 `denied: access forbidden` 에러 발생
* **Impact:**
  * GitLab Registry로 테스트 이미지 push 불가
  * CI/CD 파이프라인 진행 차단
* **Root Cause:**
  * Registry 인증(login) 또는 권한(프로젝트/토큰) 설정 불일치
  * 계정/토큰 권한 범위(scope) 부족 가능성
* **Resolution:**
  * Registry 로그인 재수행
  * 대상 프로젝트/그룹의 Registry 권한 확인
  * 필요 시 Deploy Token 또는 PAT 권한 재발급 후 재로그인
* **Verification:**
```bash
docker login <registry-host:port>
docker push <registry-host:port>/<group>/<project>/<image>:v1
docker pull <registry-host:port>/<group>/<project>/<image>:v1
```
* **Prevention / Follow-up:**
  * Registry 로그인 절차 문서화
  * 테스트용 push/pull 검증 절차를 Phase 1 종료 조건에 포함

### [TS-002] kubeconfig / kubectl 권한 문제
* **Date:** YYYY-MM-DD
* **Phase:** Phase 2 (Kubernetes Cluster)
* **Severity:** Medium
* **Symptoms:**
  * 일반 사용자로 `kubectl get nodes` 실행 시 접속 실패
  * `root`에서는 되는데 일반 사용자에서는 안 됨
* **Impact:**
  * 운영/관리 명령을 `root`로만 실행해야 해서 불편하고 위험함
  * 자동화 스크립트 실행 시 계정 혼선 발생
* **Root Cause:**
  * `kubectl` 설정(`~/.kube/config`)이 `root` 계정에만 생성됨
  * 일반 사용자 홈 디렉토리에 `kubeconfig` 미복사 또는 권한 미설정
* **Resolution:**
  * 일반 사용자 홈에 `kubeconfig` 복사 및 소유권 변경(chown)
* **Verification:**
```bash
mkdir -p ~/.kube
sudo cp /etc/kubernetes/admin.conf ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
kubectl get nodes
```
* **Prevention / Follow-up:**
  * `kubeadm init` 직후 “일반 사용자 kubeconfig 설정”을 표준 절차로 고정
  * 스크립트에서 자동 처리하도록 개선

### [TS-003] Argo CD Repo Secret URL Scheme 누락
* **Date:** YYYY-MM-DD
* **Phase:** Phase 3~4 (ArgoCD / GitOps)
* **Severity:** Medium
* **Symptoms:**
  * Argo CD에서 repository 연결 실패
  * repo secret을 생성했는데도 인증/접근 오류 발생
* **Impact:**
  * Argo CD가 `gitops-repo`를 읽지 못해 Sync 불가
* **Root Cause:**
  * repo URL에 scheme(`http://` 또는 `https://`)이 누락됨
  * 예: `192.168.x.x/root/gitops-repo.git` 형태로 입력됨
* **Resolution:**
  * repo secret의 URL을 `http://...` 또는 `https://...` 전체 형식으로 수정
  * 스크립트에서 URL 보정 로직 추가
* **Verification:**
```bash
kubectl -n argocd get secret <repo-secret-name> -o yaml
kubectl -n argocd get applications
```
* **Prevention / Follow-up:**
  * `.env` 및 스크립트에서 URL scheme 자동 보정 적용
  * repo secret 생성 전 URL 검증 로직 추가

### [TS-004] Registry TLS / Insecure 설정 문제
* **Date:** YYYY-MM-DD
* **Phase:** Phase 1 / Phase 5
* **Severity:** High
* **Symptoms:**
  * `docker pull` 또는 Pod `image pull` 실패
  * 사설 Registry 사용 시 TLS 인증서 오류 또는 insecure registry 관련 오류 발생
* **Impact:**
  * 이미지 배포 불가 (CI는 성공해도 클러스터에서 이미지 pull 실패)
* **Root Cause:**
  * Registry가 HTTP 또는 자체 서명 인증서(TLS)를 사용함
  * 노드(containerd/Docker)가 해당 Registry를 신뢰하지 않음
* **Resolution:**
  * 환경에 맞게 선택하여 조치:
    * (A) 정식 TLS 인증서 구성
    * (B) 노드 런타임에 insecure registry 설정 추가
    * (C) 사설 CA 신뢰 설정 추가
  * Kubernetes `imagePullSecret`도 함께 점검
* **Verification:**
```bash
# 환경에 따라 사용
ctr -n k8s.io images pull <registry>/<image>:<tag>
# 또는
docker pull <registry>/<image>:<tag>
```
* **Prevention / Follow-up:**
  * Registry 운영 정책(HTTP/HTTPS) 명확화
  * 노드 런타임 설정 표준화 문서 작성

### [TS-005] Ingress / NodePort 외부 접속 불가
* **Date:** YYYY-MM-DD
* **Phase:** Phase 3
* **Severity:** Medium
* **Symptoms:**
  * 브라우저에서 서비스 접속 불가
  * NodePort / Ingress 설정 후에도 응답 없음
* **Impact:**
  * Argo CD UI 또는 앱 프론트엔드 접근 불가 (배포 검증 지연)
* **Root Cause:**
  * Service 타입/포트 매핑 오류
  * Ingress rule host/path 불일치
  * Node IP/방화벽/네트워크 경로 문제
* **Resolution:**
  * `ingress-nginx` 서비스 타입 및 포트 확인
  * Ingress 리소스와 서비스/엔드포인트 연결 상태 확인
  * Node IP 기준 직접 접속 테스트 진행
* **Verification:**
```bash
kubectl -n ingress-nginx get svc
kubectl -n boutique get ingress
kubectl -n boutique get svc,endpoints
```
* **Prevention / Follow-up:**
  * Ingress 설치 후 “샘플 앱 ingress 테스트”를 필수 단계로 포함
  * host/path 규칙 템플릿 표준화

---

## 📝 Backlog (기록 예정 이슈)
- [ ] GitLab Runner concurrent 설정 관련 이슈
- [ ] Argo CD sync 상태 Degraded/Progressing 원인 분석
- [ ] `imagePullSecret` namespace 누락 이슈
- [ ] Online Boutique 특정 서비스 CrashLoop 원인 기록

---

## 🔗 References
* Operations Runbook
* Phase 1 - Platform
* Phase 3 - Gateway & ArgoCD
* Phase 5 - CI/CD Integration

> **Status:** Active  
> **Last Updated:** 2026-02-21  
> **Owner:** MSP Architect 2026