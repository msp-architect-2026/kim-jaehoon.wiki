<html>
<body>
<!--StartFragment--><html><head></head><body><h1>프로젝트 소개</h1>
<h2>프로젝트 개요</h2>
<p>본 프로젝트는 <strong>온프레미스 베어메탈 환경에서 GitOps 기반 마이크로서비스 플랫폼을 1인으로 설계하고 구축</strong>한 포트폴리오입니다. 클라우드 매니지드 서비스 없이 CI/CD 파이프라인, 컨테이너 오케스트레이션, 관측성 스택을 직접 구현하여, <strong>배포 자동화·장애 감지·인프라 변경 추적 전 과정을 GitOps 원칙으로 통합 운영</strong>하는 것을 목표로 합니다.</p>
<ul>
<li><strong>프로젝트명</strong>: MSP Architect 2026</li>
<li><strong>프로젝트 기간</strong>: 2025.02.26 ~ 2025.03.12 (2주)</li>
<li><strong>프로젝트 인원</strong>: 1인</li>
<li><strong>샘플 애플리케이션</strong>: Google Online Boutique (마이크로서비스 데모)</li>
</ul>
<hr>
<h2>프로젝트 목표</h2>
<h3>핵심 목표</h3>
<ol>
<li><strong>GitOps 원칙 구현</strong>: Git을 단일 진실 공급원(Single Source of Truth)으로 하여 인프라 상태를 선언적으로 관리</li>
<li><strong>배포 자동화</strong>: 코드 커밋부터 프로덕션 배포까지 수동 개입 없는 완전 자동화 파이프라인 구축</li>
<li><strong>관측성 확보</strong>: 메트릭·로그·트레이스 통합 수집으로 시스템 상태 실시간 가시화</li>
<li><strong>온프레미스 제약 극복</strong>: LoadBalancer, DNS, Registry 등 클라우드 매니지드 서비스 없이 모든 레이어 직접 설계</li>
</ol>
<h3>기술적 학습 목표</h3>
<ul>
<li>Kubernetes 클러스터 구축 및 CNI·Ingress·StorageClass 설정</li>
<li>ArgoCD 기반 선언적 배포 및 GitOps 워크플로우 이해</li>
<li>GitLab CI/CD 파이프라인 설계 및 컨테이너 이미지 빌드 자동화</li>
<li>Prometheus·Loki·Alloy 기반 관측성 스택 통합 운영</li>
<li>Network Policy 기반 마이크로서비스 간 트래픽 보안 정책 수립</li>
</ul>
<hr>
<h2>해결하려는 문제</h2>
<h3>Before: 수동 운영의 한계</h3>
<p>온프레미스 환경에서 마이크로서비스를 운영할 때 발생하는 전형적인 문제 상황을 시나리오로 설정했습니다:</p>

영역 | 문제 상황 | 영향
-- | -- | --
배포 | 개발자가 직접 서버 접속 → 이미지 빌드 → YAML 수정 → kubectl apply 수동 실행 | 배포 시간 30분 이상, 휴먼 에러 위험
장애 감지 | 시스템 상태를 주기적으로 SSH 접속하여 수동 확인 | 장애 발생 후 늦은 인지, 사후 대응
인프라 변경 추적 | 누가 언제 무엇을 변경했는지 추적 불가능 | 장애 발생 시 원인 파악 어려움
환경 일관성 | 개발·스테이징·프로덕션 환경이 수동 관리로 불일치 | 예상치 못한 환경 차이로 인한 버그


<hr>
<h2>기대 효과 및 성과</h2>
<h3>정량적 성과</h3>
<ul>
<li><strong>배포 속도 개선</strong>: 수동 배포 30분 → 자동 배포 15분 (50% 단축)</li>
<li><strong>장애 감지 시간</strong>: 수동 확인 → 실시간 Slack 알림 (MTTD, Mean Time To Detect 단축)</li>
<li><strong>인프라 변경 추적</strong>: 0% → 100% (모든 변경이 Git Commit으로 기록)</li>
</ul>
<h3>정성적 성과</h3>
<ul>
<li><strong>운영 안정성</strong>: Self-Healing, Auto-Sync로 인적 개입 최소화</li>
<li><strong>재현 가능성</strong>: GitOps 원칙으로 동일한 환경을 언제든 재구축 가능</li>
<li><strong>가시성 확보</strong>: Grafana 단일 대시보드에서 메트릭·로그 통합 확인</li>
<li><strong>보안 강화</strong>: Network Policy로 서비스 간 트래픽 명시적 제어</li>
</ul>
<h3>학습 성과</h3>
<ul>
<li><strong>온프레미스 Kubernetes 구축 경험</strong>: kubeadm, CNI, Ingress, LoadBalancer 전 레이어 직접 설계</li>
<li><strong>GitOps 실무 적용</strong>: 선언적 인프라 관리 및 Git 기반 변경 추적 체계화</li>
<li><strong>관측성 통합 운영</strong>: 메트릭·로그·알림을 하나의 스택으로 통합하는 실무 역량</li>
<li><strong>트레이드오프 의사결정</strong>: 리소스 제약 하에서 기술 선택 및 우선순위 결정 경험</li>
</ul>
<hr>
<h2>관련 문서</h2>
<ul>
<li><a href="https://claude.ai/chat/Technology-Decision-Records">기술 비교 분석 및 결정 (TDR)</a> - 주요 기술 선택 배경 및 비교</li>
<li><a href="https://claude.ai/chat/System-Architecture-Design">시스템 아키텍처 설계</a> - 전체 시스템 구조 및 레이어별 구성</li>
<li><a href="https://claude.ai/chat/Problem-Definition">문제 정의 및 환경 분석</a> - 온프레미스 환경의 제약사항 및 해결 방안</li>
<li><a href="https://claude.ai/chat/CI-CD-Workflow">배포 파이프라인 (CI/CD)</a> - GitLab CI + ArgoCD 통합 워크플로우</li>
</ul></body></html><!--EndFragment-->
</body>
</html># 프로젝트 소개

## 프로젝트 개요

본 프로젝트는 **온프레미스 베어메탈 환경에서 GitOps 기반 마이크로서비스 플랫폼을 1인으로 설계하고 구축**한 포트폴리오입니다. 클라우드 매니지드 서비스 없이 CI/CD 파이프라인, 컨테이너 오케스트레이션, 관측성 스택을 직접 구현하여, **배포 자동화·장애 감지·인프라 변경 추적 전 과정을 GitOps 원칙으로 통합 운영**하는 것을 목표로 합니다.

- **프로젝트명**: MSP Architect 2026
- **프로젝트 기간**: 2025.02.26 ~ 2025.03.12 (2주)
- **프로젝트 인원**: 1인
- **샘플 애플리케이션**: Google Online Boutique (마이크로서비스 데모)

---

## 프로젝트 목표

### 핵심 목표

1. **GitOps 원칙 구현**: Git을 단일 진실 공급원(Single Source of Truth)으로 하여 인프라 상태를 선언적으로 관리
2. **배포 자동화**: 코드 커밋부터 프로덕션 배포까지 수동 개입 없는 완전 자동화 파이프라인 구축
3. **관측성 확보**: 메트릭·로그·트레이스 통합 수집으로 시스템 상태 실시간 가시화
4. **온프레미스 제약 극복**: LoadBalancer, DNS, Registry 등 클라우드 매니지드 서비스 없이 모든 레이어 직접 설계

### 기술적 학습 목표

- Kubernetes 클러스터 구축 및 CNI·Ingress·StorageClass 설정
- ArgoCD 기반 선언적 배포 및 GitOps 워크플로우 이해
- GitLab CI/CD 파이프라인 설계 및 컨테이너 이미지 빌드 자동화
- Prometheus·Loki·Alloy 기반 관측성 스택 통합 운영
- Network Policy 기반 마이크로서비스 간 트래픽 보안 정책 수립

---

## 해결하려는 문제

### Before: 수동 운영의 한계

온프레미스 환경에서 마이크로서비스를 운영할 때 발생하는 전형적인 문제 상황을 시나리오로 설정했습니다:

| 영역 | 문제 상황 | 영향 |
|------|-----------|------|
| **배포** | 개발자가 직접 서버 접속 → 이미지 빌드 → YAML 수정 → kubectl apply 수동 실행 | 배포 시간 30분 이상, 휴먼 에러 위험 |
| **장애 감지** | 시스템 상태를 주기적으로 SSH 접속하여 수동 확인 | 장애 발생 후 늦은 인지, 사후 대응 |
| **인프라 변경 추적** | 누가 언제 무엇을 변경했는지 추적 불가능 | 장애 발생 시 원인 파악 어려움 |
| **환경 일관성** | 개발·스테이징·프로덕션 환경이 수동 관리로 불일치 | 예상치 못한 환경 차이로 인한 버그 |

### After: GitOps 기반 자동화

| 영역 | 개선 방안 | 효과 |
|------|-----------|------|
| **배포** | Git Push → GitLab CI 자동 빌드 → ArgoCD 자동 Sync | **배포 시간 15분으로 단축** (50% 개선), 휴먼 에러 제거 |
| **장애 감지** | Prometheus 메트릭 수집 + Alertmanager → Slack 실시간 알림 | **장애 즉시 인지**, 평균 복구 시간(MTTR) 단축 |
| **인프라 변경 추적** | 모든 변경사항이 Git Commit으로 기록, ArgoCD History로 추적 | 변경 이력 완전 추적, 롤백 즉시 가능 |
| **환경 일관성** | Kustomize Overlay로 Base + Patch 구조, 환경별 차이 명시적 관리 | 환경 간 일관성 보장, 설정 드리프트 방지 |

---

## 프로젝트 환경

### 인프라 구성

```
┌─────────────────────────────────────────────────────────┐
│  Management Server (Rocky Linux 9)                      │
│  - GitLab (SCM + CI/CD + Registry)                      │
│  - Grafana (통합 대시보드)                                 │
│  - GitLab Runner (CI 실행 환경)                           │
│  ────────────────────────────────────────────────────    │
│  CPU: 6코어 | RAM: 12GB | Disk: 100GB                   │
└─────────────────────────────────────────────────────────┘
                          ▼ GitOps Sync
┌─────────────────────────────────────────────────────────┐
│  Kubernetes Cluster (Ubuntu 22.04 LTS)                  │
│                                                           │
│  [Control Plane]                                         │
│  - kubeadm, kubelet, kube-apiserver                     │
│  - ArgoCD, MetalLB Controller, Calico                   │
│  CPU: 4코어 | RAM: 6GB                                    │
│                                                           │
│  [Worker Node 1]                [Worker Node 2]          │
│  - Online Boutique Services    - Online Boutique Services│
│  - Alloy (관측성 에이전트)         - Alloy (관측성 에이전트)   │
│  CPU: 3코어 | RAM: 4GB          CPU: 3코어 | RAM: 4GB    │
└─────────────────────────────────────────────────────────┘
```

### 리소스 제약

총 **13코어, 22GB RAM**의 제한된 온프레미스 환경에서 GitLab, Kubernetes, 관측성 스택을 모두 운영해야 했으며, 이는 다음과 같은 설계 제약으로 작용했습니다:

- Service Mesh(Istio, Linkerd) 미적용: 컨트롤 플레인만 최소 1~2GB RAM 추가 소비
- HA 구성 제외: Control Plane 3대 구성 시 최소 18GB RAM 추가 필요
- 경량 관측성 스택 선택: ELK 대신 Loki, Grafana Agent 대신 Alloy 선택

---

## 프로젝트 범위

### 포함 범위

<details>
<summary><b>1. CI/CD 파이프라인</b></summary>

- GitLab CI를 통한 소스 코드 빌드·테스트 자동화
- 컨테이너 이미지 빌드 및 GitLab Registry 푸시
- ArgoCD 배포 트리거 및 GitOps 워크플로우 통합
- Kustomize 기반 환경별(Dev/Staging/Prod) 매니페스트 관리

</details>

<details>
<summary><b>2. GitOps 기반 배포 자동화</b></summary>

- ArgoCD Application 선언적 정의 및 자동 Sync
- Git 커밋 기반 인프라 변경 추적
- Sync 실패 시 자동 롤백 및 Health Check
- 배포 이력 추적 및 Diff 시각화

</details>

<details>
<summary><b>3. 관측성 스택 구축</b></summary>

- Prometheus: 메트릭 수집 (CPU, Memory, Network, Custom Metrics)
- Loki: 로그 집계 및 중앙화 (매니지먼트 서버로 전송)
- Grafana Alloy: 메트릭·로그 통합 수집 에이전트
- Alertmanager: 임계값 기반 알림 규칙 정의 및 Slack 알림
- Grafana: 통합 대시보드 (메트릭·로그 단일 뷰)

</details>

<details>
<summary><b>4. 네트워크 및 클러스터 보안</b></summary>

- Calico CNI: Network Policy 기반 Pod 간 트래픽 제어
- MetalLB: L2 모드 LoadBalancer 구현 (온프레미스 External IP 할당)
- Ingress-NGINX: HTTP/HTTPS 라우팅 및 TLS 종료
- RBAC: ServiceAccount 기반 최소 권한 원칙 적용
- Network Policy: 서비스별 Ingress/Egress 트래픽 명시적 허용

</details>

### 제외 범위 및 고려사항

| 항목 | 상태 | 이유 |
|------|------|------|
| **Service Mesh** | 제외 (추후 고려) | Istio/Linkerd는 최소 1~2GB RAM 추가 소비, 현재 리소스 제약으로 부적합 |
| **HA 구성** | 단일 Control Plane | Control Plane 3대 구성 시 최소 18GB RAM 추가 필요, 학습 우선순위로 제외 |
| **백업 전략** | S3 호환 스토리지 고려 중 | Stateless 구조로 PV 데이터 최소화, GitOps로 클러스터 재구축 가능 |
| **로그 장기 보관** | 매니지먼트 서버 저장 | S3 호환 스토리지(MinIO 등) 추가 구축 검토 중 |

---

## 기대 효과 및 성과

### 정량적 성과

- **배포 속도 개선**: 수동 배포 30분 → 자동 배포 15분 (50% 단축)
- **장애 감지 시간**: 수동 확인 → 실시간 Slack 알림 (MTTD, Mean Time To Detect 단축)
- **인프라 변경 추적**: 0% → 100% (모든 변경이 Git Commit으로 기록)

### 정성적 성과

- **운영 안정성**: Self-Healing, Auto-Sync로 인적 개입 최소화
- **재현 가능성**: GitOps 원칙으로 동일한 환경을 언제든 재구축 가능
- **가시성 확보**: Grafana 단일 대시보드에서 메트릭·로그 통합 확인
- **보안 강화**: Network Policy로 서비스 간 트래픽 명시적 제어

### 학습 성과

- **온프레미스 Kubernetes 구축 경험**: kubeadm, CNI, Ingress, LoadBalancer 전 레이어 직접 설계
- **GitOps 실무 적용**: 선언적 인프라 관리 및 Git 기반 변경 추적 체계화
- **관측성 통합 운영**: 메트릭·로그·알림을 하나의 스택으로 통합하는 실무 역량
- **트레이드오프 의사결정**: 리소스 제약 하에서 기술 선택 및 우선순위 결정 경험

---

## 관련 문서

- [[기술 비교 분석 및 결정 (TDR)](https://claude.ai/chat/Technology-Decision-Records)](Technology-Decision-Records) - 주요 기술 선택 배경 및 비교
- [[시스템 아키텍처 설계](https://claude.ai/chat/System-Architecture-Design)](System-Architecture-Design) - 전체 시스템 구조 및 레이어별 구성
- [[문제 정의 및 환경 분석](https://claude.ai/chat/Problem-Definition)](Problem-Definition) - 온프레미스 환경의 제약사항 및 해결 방안
- [[배포 파이프라인 (CI/CD)](https://claude.ai/chat/CI-CD-Workflow)](CI-CD-Workflow) - GitLab CI + ArgoCD 통합 워크플로우