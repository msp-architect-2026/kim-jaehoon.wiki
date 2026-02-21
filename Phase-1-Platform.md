# 🚀 Phase 1 - GitLab / Registry / Runner

> **목적:** Mini PC를 플랫폼 노드로 사용하여 **GitLab + Container Registry + GitLab Runner**를 구성하고,  
> 이미지 `push/pull` 및 CI 파이프라인 실행 가능 상태까지 검증한 결과를 기록합니다.

---

## 1. Scope

Phase 1에서는 아래 항목을 다룹니다.

- Mini PC에 GitLab 설치 및 웹 UI 접근 확인
- GitLab Container Registry 활성화
- Registry 인증(`docker login`) 및 이미지 `push/pull` 검증
- GitLab Runner 설치/등록 및 파이프라인 실행 확인
- 초기 운영 정책(토큰/인증/동시 실행 수) 정의

> 💡 **Note:** 이 문서는 “구축/검증 결과” 중심입니다.  
> 상세 설계 원칙은 아키텍처 문서(Platform / Security / CI-CD 관련 문서)에서 관리합니다.

---

## 2. Platform Role (Mini PC)



### Platform Node Responsibilities
- **GitLab** (SCM + CI Orchestration)
- **GitLab Container Registry** (사설 이미지 저장소)
- **GitLab Runner** (CI Job 실행)

### Why this separation matters
- 앱 소스 저장 / CI 수행 / 이미지 저장소를 **Mini PC에 집중**
- Kubernetes 클러스터는 **배포 대상(런타임)** 역할에만 집중
- CI(빌드)와 CD(배포)를 완벽하게 분리하는 기반 구성

---

## 3. Prerequisites

- [x] Phase 0 완료 (네트워크 / 시간 동기화 / 기본 환경)
- [x] Mini PC 네트워크 접근 가능
- [x] Docker 또는 GitLab 설치 런타임 준비
- [x] GitLab 웹 UI 접근 가능 포트/방화벽 확인
- [x] 내부망 IP/호스트명 정책 확정

---

## 4. Configuration Decisions

### 4.1 GitLab Deployment Model
- **현재 운영 방식:** Mini PC 기반 GitLab (로컬/온프레미스)
- **비고:** 초기 단계에서는 운영 단순성을 우선

### 4.2 Registry Access Policy
- **초기 방식:** 내부망에서 Registry 인증 기반 접근
- **이미지 태그 정책:** `commit SHA` 기반 immutable tag 사용
- **주의:** `latest` 태그는 검증/롤백 추적성 저하로 지양

### 4.3 Runner Policy
- **Runner 실행 위치:** Mini PC
- **초기 동시 실행 수:** `concurrent = 1` (안정성 우선)
- **이유:** 리소스 사용량 제어 및 디버깅 단순화

### 4.4 HTTP / HTTPS Strategy (중요)
- **초기 단계:** HTTP 기반으로 먼저 기능 검증 (환경에 따라)
- **권장 전환:** 이후 HTTPS/TLS 적용
- **이유:** Registry 인증/보안/클라이언트 신뢰 설정 안정화

---

## 5. Deliverables (Phase Output)

**Phase 1 결과물:**
- [x] GitLab 웹 UI 접속 가능
- [x] 프로젝트 저장소 생성 (`app-repo`, `gitops-repo`)
- [x] Registry 활성화 및 접근 가능
- [x] `docker login` 성공
- [x] 테스트 이미지 `push` 성공
- [x] 테스트 이미지 `pull` 성공
- [x] Runner 등록 완료
- [x] GitLab CI 파이프라인 실행 확인

---

## 6. Validation Checklist

### 6.1 GitLab UI
- [x] GitLab 웹 접속 가능
- [x] 관리자 로그인 가능
- [x] 프로젝트 생성 가능

### 6.2 Container Registry
- [x] Registry endpoint 확인
- [x] `docker login <registry>` 성공
- [x] 테스트 이미지 push 성공
- [x] 테스트 이미지 pull 성공

### 6.3 GitLab Runner
- [x] Runner 등록 완료
- [x] 프로젝트/그룹에 연결됨
- [x] 간단한 CI Job 실행 성공
- [x] Runner tags 확인 (필요 시)

---

## 7. Execution Notes (Commands Used)

> 💡 **Note:** 아래 명령은 대표 예시입니다. 실제 호스트/IP/계정/토큰 값은 문서에 직접 노출하지 않고 마스킹합니다.

### 7.1 Registry 로그인
```bash
docker login <registry-host:port>
```

### 7.2 테스트 이미지 push / pull
```bash
docker pull alpine:latest
docker tag alpine:latest <registry-host:port>/<namespace>/<image>:v1
docker push <registry-host:port>/<namespace>/<image>:v1
docker pull <registry-host:port>/<namespace>/<image>:v1
```

### 7.3 GitLab 설정 확인 (컨테이너/호스트 기준 예시)
```bash
# GitLab 설정 파일 확인 (Docker 기반 예시)
docker exec -it <gitlab-container> grep -nE "external_url|registry_external_url" /etc/gitlab/gitlab.rb

# GitLab 컨테이너 시간 확인 (시간/타임존 점검)
docker exec -it <gitlab-container> date
```

### 7.4 Runner 상태 확인 (예시)
```bash
gitlab-runner list
gitlab-runner verify
```
> Docker 기반 Runner인 경우 실행 방식/명령은 환경에 따라 다를 수 있습니다.

---

## 8. CI Baseline (Initial Pipeline Policy)

**초기 파이프라인 정책:**
* **목적:** “Runner가 Job을 정상 실행하는지” 검증
* **범위:** 간단한 build/test 또는 echo job부터 시작
* **다음 단계:** Phase 5에서 실제 이미지 빌드 + `gitops-repo` 업데이트까지 확장

**CI 최소 검증 기준:**
- [x] `.gitlab-ci.yml` 정상 인식
- [x] Runner 태그 매칭 성공
- [x] Job 성공 상태 확인
- [x] 로그 확인 가능

---

## 9. Validation Evidence
실제 결과는 스크린샷/터미널 출력 캡처로 보강합니다.

**Evidence Items:**
- [ ] GitLab 로그인/프로젝트 화면 캡처
- [ ] Registry `docker login` 성공 출력 캡처
- [ ] 이미지 push/pull 성공 출력 캡처
- [ ] Registry UI(태그/이미지) 캡처
- [ ] Runner 등록 상태 화면 캡처
- [ ] CI 파이프라인 성공 화면 캡처

---

## 10. Known Issues / Troubleshooting Summary
상세 이력은 `Troubleshooting Log`에 누적 기록하며, 여기에는 Phase 1에서 자주 발생하는 대표 이슈만 요약합니다.

### 10.1 Registry 인증 실패 (denied: access forbidden)
* **가능 원인:** 로그인 사용자 권한 부족, 잘못된 registry URL/경로, 토큰 불일치
* **대응:** `docker login` 재확인, 이미지 경로 재검증, 권한/토큰 재발급

### 10.2 HTTP Registry / TLS 신뢰 문제
* **증상:** `docker push/pull` 시 인증서 또는 insecure registry 오류
* **대응:** 초기에는 내부망 HTTP로 기능 검증. 이후 HTTPS 전환 시 Docker/containerd에 CA 신뢰 설정 추가.

### 10.3 이미지 태그 누락 (tag does not exist)
* **증상:** `docker push` 전에 tag 미지정/미생성
* **대응:** `docker tag` 먼저 수행 후 `docker push` 진행. CI에서도 명시적으로 태그 생성 단계 포함.

### 10.4 시간 표시 혼동 (UTC vs Local Time)
* **증상:** Registry/GitLab UI 시간과 로컬 시간이 다르게 보임
* **원인:** 컨테이너 내부 타임존(UTC) 설정 차이
* **대응:** 시스템 시간 동기화 상태 확인 및 문서에 타임존(예: KST/UTC) 명시

### 10.5 Runner가 Job을 못 잡는 문제
* **가능 원인:** Runner tag 불일치, Runner 비활성화, 등록 대상 불일치
* **대응:** Runner tags와 `.gitlab-ci.yml` tags 일치 확인, `gitlab-runner verify` 상태 점검

---

## 11. Security Notes (Phase 1)
- [ ] 토큰/PAT/Deploy Token은 문서에 원문 기록 엄격히 금지
- [ ] `.env`, 인증서, kubeconfig, Docker auth 파일은 Git commit 금지
- [ ] 문서 스크린샷 업로드 시 계정명/내부 IP/토큰값 마스킹 처리
- [ ] HTTP 운용 시 내부망 한정 접근 허용 (추후 HTTPS 전환 계획 유지)

---

## 12. Exit Criteria (Phase Completion)
**Phase 1 완료 기준:**
- [x] GitLab UI 접속 및 프로젝트 생성 가능
- [x] Registry `docker login` 성공
- [x] 테스트 이미지 push/pull 성공
- [x] Runner 등록 및 기본 파이프라인 실행 성공
- [x] Phase 2 진행에 필요한 플랫폼 기반 확보

---

## 13. Handover to Next Phase
**다음 단계:** [Phase 2 - Kubernetes Cluster (kubeadm)](Phase-2-Kubernetes-Cluster)

Phase 2에서는 아래를 진행합니다:
1. VM 공통 설정 (swap off, containerd, kubeadm/kubelet/kubectl)
2. `kubeadm init` 수행
3. CNI 설치 (Calico/Cilium)
4. Worker join 및 3노드 Ready 상태 검증

---

## 14. Related Documents
* [Build & Deploy Index](Build-Deploy-Index)
* [Troubleshooting Log](Troubleshooting-Log)
* [Infrastructure Architecture](Infrastructure-Architecture)
* [Application Architecture](Application-Architecture)

> **Status:** Verified  
> **Last Updated:** 2026-02-21  
> **Owner:** MSP Architect 2026