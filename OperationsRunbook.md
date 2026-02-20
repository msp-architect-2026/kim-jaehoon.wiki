# 🛠️ Operations Runbook

> **목적:** 운영 중 자주 필요한 점검/배포/복구 절차를 표준화합니다.  
> **대상:** Kubernetes 클러스터, Argo CD, Ingress, 애플리케이션 배포 상태 점검

---

## 1. Quick Health Check

### 1-1) Cluster 상태 확인
```bash
kubectl get nodes
kubectl get pods -A
kubectl get events -A --sort-by=.lastTimestamp | tail -n 30
```

### 1-2) Argo CD 상태 확인
```bash
kubectl -n argocd get pods
kubectl -n argocd get applications
kubectl -n argocd get svc
```

### 1-3) Ingress / App 상태 확인
```bash
kubectl -n ingress-nginx get pods,svc
kubectl -n boutique get pods,svc,ingress
```

---

## 2. Release Procedure (표준 배포 절차)

### 2-1) 배포 전 확인
- [ ] 대상 브랜치/커밋 확인
- [ ] CI 변수/토큰 유효성 확인
- [ ] Argo CD application 상태 정상 여부 확인

### 2-2) 배포 흐름
1. `app-repo`에 코드 변경 머지
2. GitLab CI 파이프라인 성공 확인
3. Registry 이미지 push 확인 (`:<commit_sha>`)
4. `gitops-repo` 이미지 태그 업데이트 커밋 확인
5. Argo CD sync (자동/수동) 반영 확인
6. 신규 Pod rollout 완료 확인

### 2-3) 배포 검증 명령어
```bash
kubectl -n boutique rollout status deploy/frontend
kubectl -n boutique get pods -o wide
kubectl -n boutique describe deploy frontend
```

---

## 3. Rollback Procedure (표준 롤백 절차)

### Option A) Argo CD UI에서 롤백
1. Argo CD UI 접속
2. 대상 Application 선택
3. History / Rollback 메뉴 이동
4. 이전 정상 revision 선택 후 Rollback
5. Sync 및 Pod 상태 확인

### Option B) GitOps repo revert (권장)
```bash
git revert <gitops-repo-commit>
git push origin main
```
**이후 확인:**
```bash
kubectl -n boutique get pods
kubectl -n argocd get applications
```

---

## 4. Incident Triage (장애 초기 대응)

### 4-1) 증상 분류
* HTTP 5xx 에러 증가
* Pod `CrashLoopBackOff` 상태
* Pod `ImagePullBackOff` 상태
* Ingress 응답 없음
* Argo CD sync 실패

### 4-2) 1차 확인 순서
1. 장애 범위 확인 (단일 서비스 장애인지, 전체 서비스 장애인지 파악)
2. 최근 변경 이력 확인 (CI / gitops commit / Argo sync history)
3. Pod 상태 및 이벤트 확인
4. 로그 확인
5. 필요 시 롤백 판단

### 4-3) 자주 쓰는 확인 명령어
```bash
kubectl -n boutique get pods
kubectl -n boutique describe pod <pod-name>
kubectl -n boutique logs <pod-name> --tail=100
kubectl -n boutique logs <pod-name> --previous --tail=100
```

---

## 5. Common Failure Patterns

### 5-1) ImagePullBackOff
* **원인 예시:**
  * Registry 인증 정보 오류
  * `imagePullSecret` 미연결
  * Registry TLS/insecure 설정 문제
  * 이미지 태그 오타
* **확인 명령어:**
```bash
kubectl -n boutique describe pod <pod-name>
kubectl -n boutique get sa default -o yaml
kubectl -n boutique get secret gitlab-regcred
```

### 5-2) CrashLoopBackOff
* **원인 예시:**
  * 환경변수 누락
  * 앱 시작 실패
  * 의존 서비스 연결 실패
* **확인 명령어:**
```bash
kubectl -n boutique logs <pod-name> --previous
kubectl -n boutique describe pod <pod-name>
```

### 5-3) Ingress 미응답
* **원인 예시:**
  * `ingress-nginx` 서비스 노출 문제
  * ingress 규칙 / host / path 불일치
  * 서비스 및 엔드포인트 연결 문제
* **확인 명령어:**
```bash
kubectl -n ingress-nginx get svc
kubectl -n boutique get ingress
kubectl -n boutique get endpoints
```

### 5-4) Argo CD repo 인증 실패
* **원인 예시:**
  * repo secret URL 형식 오류 (`http://` 누락 등)
  * 토큰 만료 또는 권한 부족
* **확인 명령어:**
```bash
kubectl -n argocd get secret | grep repo
kubectl -n argocd get secret <repo-secret-name> -o yaml
```

---

## 6. Daily Ops Checklist (일일 점검)
- [ ] 노드 상태 Ready 확인
- [ ] 핵심 네임스페이스 파드 정상 동작 확인
- [ ] Argo CD Application Healthy / Synced 상태 확인
- [ ] 최근 발생한 경고(Warning) 이벤트 이상 여부 파악
- [ ] 알람 채널(Slack) 수신 상태 이상 없음

---

## 7. References
* Troubleshooting Log
* Phase 3 - Gateway & ArgoCD
* Phase 5 - CI/CD Integration
* Alerts Routing

> **Status:** Draft  
> **Last Updated:** 2026-02-21  
> **Owner:** MSP Architect 2026