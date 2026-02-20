# ☁️ Infrastructure Architecture

**목적:** 온프레미스 DevOps Lab의 인프라 구성(플랫폼 노드, Kubernetes 클러스터, GitOps/Ingress/Observability 배치 구조)을 정의합니다.

---

## 1. Summary

- **대상:** Mini PC + Local VM 기반 온프레미스 DevOps Lab
- **범위:** GitLab/Registry/Runner, kubeadm 클러스터, Ingress, Argo CD, 관측 스택 배치
- **비범위 (Non-goals):**
  - 클라우드 관리형 Kubernetes (EKS/GKE/AKS)
  - 대규모 HA 제어평면 (멀티 마스터)
  - 프로덕션급 DR/백업 자동화 (추후 확장)
- **관련 문서:**
  - [Architecture Index](ArchitectureIndex)
  - [Application Architecture](Application-Architecture)
  - [Operations Runbook](Operations-Runbook)
  - [Troubleshooting Log](Troubleshooting-Log)

---

## 2. Requirements

### 2-1) Functional Requirements
- GitLab 기반 소스 관리 및 CI 실행
- 사설 Container Registry 운영
- kubeadm 기반 Kubernetes 3노드 클러스터
- Argo CD 기반 GitOps 배포
- Ingress를 통한 외부 접근
- 모니터링/로그/알람 스택 연동 (Prometheus/Loki/Grafana/Alertmanager)

### 2-2) Non-Functional Requirements
- **재현성:** 동일 절차로 재구축 가능해야 함
- **운영성:** 장애 발생 시 로그/메트릭 기반 추적 가능해야 함
- **보안성:** 민감정보 분리 및 문서 내 비공개 값 노출 금지
- **확장성:** 이후 HPA/로드테스트/Terraform 확장 가능 구조

---

## 3. Architecture Overview

### 3-1) 구성 개요
- **Mini PC (Platform Node)**
  - GitLab
  - GitLab Container Registry
  - GitLab Runner
  - (선택) Grafana
- **Local VM Cluster**
  - Control Plane x1
  - Worker x2
  - Ingress-NGINX
  - Argo CD
  - Online Boutique workloads
  - Prometheus / Alertmanager / Loki (선택 배치)

### 3-2) 논리 흐름 (요약)
1. 개발자가 `app-repo`에 코드 변경
2. GitLab CI가 이미지 빌드 후 Registry push
3. CI가 `gitops-repo` 이미지 태그 업데이트
4. Argo CD가 `gitops-repo` 변경 감지 및 sync
5. Kubernetes에서 Pod 롤링 업데이트 수행

---

## 4. Component Details

### 4-1) Mini PC (Platform)
* **역할:**
  - SCM/CI 플랫폼 제공
  - 사설 Registry 제공
  - Runner 실행 환경 제공
* **구성 요소:**
  - GitLab (Web / API / CI)
  - GitLab Container Registry
  - GitLab Runner (초기 `concurrent=1` 권장)
* **운영 포인트:**
  - Registry push/pull 테스트 필수
  - 토큰/PAT/Deploy Token 관리 정책 필요
  - 시간 동기화(NTP) 중요 (TLS 사용 시 특히 중요)

---

### 4-2) Kubernetes Cluster (kubeadm)
* **역할:**
  - 애플리케이션 및 플랫폼 컴포넌트 실행
  - GitOps 기반 선언적 배포 대상
* **구성:**
  - Control Plane x1, Worker x2
  - Container Runtime: containerd (권장)
  - CNI: Calico 또는 Cilium
  - Ingress-NGINX
  - Argo CD
* **운영 포인트:**
  - `kubectl` 접근 권한(일반 사용자 kubeconfig) 표준화
  - CNI 설치 후 CoreDNS 정상 여부 확인
  - 노드 런타임의 Registry 신뢰 설정 확인

---

### 4-3) GitOps Repository (`gitops-repo`)
* **역할:**
  - Kubernetes 배포 선언 상태의 단일 진실원천 (Source of Truth)
* **구조:**
  - `base/`
  - `overlays/dev`
  - Kustomize 기반 이미지 태그 관리
* **운영 포인트:**
  - 앱 소스와 분리된 변경 추적 가능
  - Argo CD sync history / rollback 근거 확보

---

### 4-4) Observability Stack
* **역할:**
  - 메트릭 수집, 로그 수집, 알람 전파
* **구성 (권장):**
  - Prometheus + Alertmanager (클러스터 내부)
  - Loki + Promtail (클러스터 내부)
  - Grafana (클러스터 또는 Mini PC)
* **운영 포인트:**
  - Alertmanager → Slack Webhook 연동
  - 최소 3개 알람 룰 정의 (5xx, CrashLoop, 리소스 압박)

---

## 5. Deployment / Request Flow

### 5-1) Delivery Flow (CI/CD + GitOps)
1. Developer pushes code to `app-repo`
2. GitLab CI builds image
3. CI pushes image to GitLab Registry with `commit SHA` tag
4. CI updates image tag in `gitops-repo`
5. Argo CD detects change and syncs
6. Kubernetes rolls out updated Pods

### 5-2) Runtime Request Flow
1. Client request enters via NodePort / Ingress
2. Ingress-NGINX routes traffic to target service
3. Service forwards to Pods
4. App emits logs/metrics
5. Prometheus/Loki collect telemetry
6. Alertmanager routes alerts to Slack (if triggered)

---

## 6. Security Considerations

### 6-1) Secret Management
- GitLab PAT / Deploy Token / Registry 인증정보는 **문서에 값 미기록**
- Kubernetes Secret로 관리
- `.env`, kubeconfig, token 파일은 Git 커밋 금지

### 6-2) Registry Access
- 사설 Registry 접근 정책 명확화
- TLS 사용 여부(HTTPS / insecure registry) 결정 및 표준화
- `imagePullSecret` namespace/ServiceAccount 연결 확인

### 6-3) Network Exposure
- 외부 노출 대상 최소화
- Argo CD UI / GitLab UI / App Ingress 노출 범위 관리
- 향후 NetworkPolicy 적용 검토

---

## 7. Operational Considerations

### 7-1) Health Checks
```bash
kubectl get nodes
kubectl get pods -A
kubectl -n argocd get applications
kubectl -n ingress-nginx get svc
```

### 7-2) Failure Domains
- **Mini PC 장애:** CI / Registry / GitLab 영향
- **클러스터 장애:** 앱 서비스 영향
- **Repo 인증 실패:** Argo CD sync 중단

### 7-3) Recovery Strategy (초기)
- `gitops-repo` revert 기반 롤백
- Argo CD history 기반 롤백
- Runbook 문서 기준 표준 절차 적용

---

## 8. Risks & Trade-offs

### 8-1) Trade-offs
- **On-Prem 구성 장점:** 인프라 구성 이해도 증가 / 완벽한 제어권 확보
- **On-Prem 구성 단점:** 네트워크, TLS, 런타임 설정 등 수동 작업 증가

### 8-2) Known Risks
- 사설 Registry TLS / insecure 설정 혼선 가능성
- 단일 Mini PC 운영에 따른 의존성 (SPOF)
- 문서/스크립트와 실제 환경 간의 Drift(설정 불일치) 발생 가능성

### 8-3) Mitigation
- 표준 스크립트 및 Runbook 지속 유지 관리
- Troubleshooting Log에 문제 해결 과정 꼼꼼히 기록
- 주요 설정값 템플릿화 (`.env.example` 등)

---

## 9. Evidence & Verification (작성 예정)
- [ ] 인프라 논리도(다이어그램) 이미지 첨부
- [ ] `kubectl get nodes` 결과 캡처
- [ ] Argo CD UI 상태 캡처
- [ ] Ingress 접근 성공 캡처
- [ ] Registry push/pull 검증 로그

---

## 10. References
* Architecture Index
* Operations Runbook
* Troubleshooting Log

> **Status:** Draft  
> **Last Updated:** 2026-02-21  
> **Owner:** MSP Architect 2026