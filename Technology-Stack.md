<html>
<body>
<!--StartFragment--><html><head></head><body><h1>기술 비교 분석 및 결정</h1>
<h2>개요</h2>
<p>본 문서는 온프레미스 베어메탈 환경에서 GitOps 기반 마이크로서비스 플랫폼 구축 시 수행한 핵심 기술 선택 과정을 기록합니다. 클라우드 환경과 달리 온프레미스는 LoadBalancer, DNS, Registry 등의 매니지드 서비스가 없어 모든 레이어를 직접 설계해야 했으며, 이에 따라 <strong>설치 복잡도, 리소스 제약, 장기 운영 안정성</strong>을 중심으로 기술을 평가하고 선택했습니다.</p>
<hr>
<h2>핵심 기술 결정 목록</h2>

번호 | 결정 항목 | 선택 | 핵심 이유
-- | -- | -- | --
1 | GitOps CD 도구 | ArgoCD | Web UI 기반 시각적 운영, Sync/Diff/Rollback 직관적 확인
2 | 통합 플랫폼 | GitLab (Self-hosted) | 코드·CI/CD·Registry 단일 플랫폼 온프레미스 통합
3 | 온프레미스 LoadBalancer | MetalLB (L2 모드) | BGP 라우터 없이 일반 이더넷 환경에서 즉시 사용 가능
4 | 관측성 에이전트 | Grafana Alloy | Promtail/Agent 통합, OpenTelemetry 기반 리소스 효율화
5 | 매니페스트 관리 | Kustomize | 템플릿 문법 학습 부담 없는 YAML 오버레이 방식
6 | CNI 플러그인 | Calico | Network Policy 완전 지원, 온프레미스 안정성 검증


<h3>선택 이유</h3>
<p>Flannel은 설치가 매우 간단하지만 <strong>Network Policy를 지원하지 않아 Pod 간 트래픽 제어가 불가능</strong>합니다. 마이크로서비스 환경에서는 서비스 간 통신을 명시적으로 허용/차단하는 네트워크 보안 격리가 필수이므로, Flannel은 프로덕션 환경에 적합하지 않습니다.</p>
<p>Cilium은 eBPF 기반으로 성능이 매우 뛰어나지만, <strong>Linux 커널 4.9 이상(권장 5.10+)을 요구</strong>하며, 온프레미스 환경에서 레거시 커널 버전과의 호환성 문제가 발생할 수 있습니다. 또한 상대적으로 최신 기술이라 트러블슈팅 자료가 Calico 대비 적습니다.</p>
<p>Calico는 <strong>Network Policy 완전 지원, 낮은 설치 복잡도, 온프레미스 환경 안정성</strong>을 모두 충족하며, 엔터프라이즈 환경에서 오랜 기간 검증된 CNI입니다. NetworkPolicy를 통해 서비스별 Ingress/Egress 규칙을 세밀하게 정의할 수 있어, 보안 요구사항을 충족하는 동시에 운영 안정성을 확보할 수 있었습니다.</p>
&lt;/details&gt;
<hr>
<h2>관련 문서</h2>
<ul>
<li><a href="https://claude.ai/chat/System-Architecture-Design">시스템 아키텍처 설계</a> - 선택한 기술들의 전체 구성도</li>
<li><a href="https://claude.ai/chat/Networking-Design">네트워크 설계 (Calico / MetalLB)</a> - CNI 및 LoadBalancer 상세 설계</li>
<li><a href="https://claude.ai/chat/Observability-Design">통합 모니터링 (Metrics / Logs)</a> - Alloy 기반 관측성 스택</li>
<li><a href="https://claude.ai/chat/CI-CD-Workflow">배포 파이프라인 (CI/CD)</a> - GitLab CI + ArgoCD 통합 구조</li>
</ul></body></html><!--EndFragment-->
</body>
</html># 기술 비교 분석 및 결정

## 개요

본 문서는 온프레미스 베어메탈 환경에서 GitOps 기반 마이크로서비스 플랫폼 구축 시 수행한 핵심 기술 선택 과정을 기록합니다. 클라우드 환경과 달리 온프레미스는 LoadBalancer, DNS, Registry 등의 매니지드 서비스가 없어 모든 레이어를 직접 설계해야 했으며, 이에 따라 **설치 복잡도, 리소스 제약, 장기 운영 안정성**을 중심으로 기술을 평가하고 선택했습니다.

---

## 핵심 기술 결정 목록

| 번호 | 결정 항목 | 선택 | 핵심 이유 |
|:----:|-----------|------|-----------|
| 1 | GitOps CD 도구 | **ArgoCD** | Web UI 기반 시각적 운영, Sync/Diff/Rollback 직관적 확인 |
| 2 | 통합 플랫폼 | **GitLab (Self-hosted)** | 코드·CI/CD·Registry 단일 플랫폼 온프레미스 통합 |
| 3 | 온프레미스 LoadBalancer | **MetalLB (L2 모드)** | BGP 라우터 없이 일반 이더넷 환경에서 즉시 사용 가능 |
| 4 | 관측성 에이전트 | **Grafana Alloy** | Promtail/Agent 통합, OpenTelemetry 기반 리소스 효율화 |
| 5 | 매니페스트 관리 | **Kustomize** | 템플릿 문법 학습 부담 없는 YAML 오버레이 방식 |
| 6 | CNI 플러그인 | **Calico** | Network Policy 완전 지원, 온프레미스 안정성 검증 |

---

## 상세 비교 분석

<details>
<summary><b>1. GitOps CD 도구 - ArgoCD</b></summary>

### 비교 대상

| 항목 | Argo CD | Flux CD | Jenkins X |
|------|---------|---------|-----------|
| Web UI 대시보드 | ✅ 지원 | ❌ 미지원 (CLI 중심) | 제한적 |
| Self-Healing | ✅ 지원 | ✅ 지원 | 설정 복잡 |
| 리소스 소비 | 중간 (Redis 포함) | 경량 | 높음 |
| 학습 난이도 | 낮음 | 중간 | 높음 |
| GitOps 성숙도 | CNCF Graduated | CNCF Graduated | 낮음 |
| 온프레미스 적합성 | 높음 | 높음 | 낮음 |

### 선택 이유

Flux CD는 리소스 효율이 우수하지만 CLI 중심으로 Sync 상태, Diff 확인, Rollback 작업 시 명령어를 직접 입력해야 합니다. 온프레미스 환경에서는 클라우드와 달리 외부 모니터링 도구 연동이 제한적이므로, **배포 상태를 시각적으로 즉시 파악할 수 있는 Web UI가 운영 효율성 측면에서 필수적**이라고 판단했습니다.

Jenkins X는 클라우드 네이티브 환경에 최적화되어 있어 온프레미스 베어메탈에서는 설정 복잡도가 높고, GitOps 전용 도구로서의 성숙도가 낮아 제외했습니다.

ArgoCD는 CNCF Graduated 프로젝트로 안정성이 검증되었으며, Application·Sync·Health 상태를 대시보드에서 직관적으로 확인할 수 있어 GitOps 운영 복잡도를 낮출 수 있었습니다.

</details>

<details>
<summary><b>2. 통합 플랫폼 - GitLab (Self-hosted)</b></summary>

### 비교 대상

| 항목 | GitLab Self-hosted | GitHub | Gitea |
|------|-------------------|--------|-------|
| 온프레미스 완전 운영 | ✅ 지원 | ❌ 클라우드 기반 | ✅ 지원 |
| 코드 보안 (외부 유출) | 완전 차단 | 외부 서버 저장 | 완전 차단 |
| CI/CD 통합 | ✅ 네이티브 (GitLab CI) | GitHub Actions | 제한적 |
| Container Registry 내장 | ✅ 지원 | GitHub Packages | ❌ 미지원 |
| 학습 난이도 | 중간 | 낮음 | 낮음 |
| 엔터프라이즈 기능 | 풍부 | 풍부 | 제한적 |

### 선택 이유

GitHub는 클라우드 기반으로 소스 코드가 외부 서버에 저장되어 온프레미스 보안 요구사항과 맞지 않습니다. Gitea는 경량 Self-hosted SCM이지만 **CI/CD와 Container Registry가 분리되어 있어 별도 도구(Jenkins, Harbor 등)를 추가로 구축하고 통합해야 하는 운영 부담**이 발생합니다.

GitLab Self-hosted는 코드 저장소, GitLab CI, GitLab Registry를 단일 플랫폼에서 제공하며, 모든 컴포넌트가 네이티브로 통합되어 있어 **인증·권한·파이프라인 연동을 별도 설정 없이 즉시 사용**할 수 있었습니다. 특히 `.gitlab-ci.yml` 한 파일로 빌드·테스트·이미지 푸시·배포 트리거까지 GitOps 원칙에 맞춰 코드로 관리할 수 있는 것이 결정적이었습니다.

</details>

<details>
<summary><b>3. 온프레미스 LoadBalancer - MetalLB (L2 모드)</b></summary>

### 비교 대상

| 항목 | MetalLB | kube-vip | NodePort 직접 사용 |
|------|---------|----------|-------------------|
| LoadBalancer 타입 지원 | ✅ 지원 | ✅ 지원 | ❌ 미지원 |
| 설치 복잡도 | 낮음 | 중간 | 없음 |
| L2/BGP 모드 | 둘 다 지원 | BGP 중심 | 해당 없음 |
| 일반 이더넷 환경 | L2 모드 즉시 사용 | 추가 설정 필요 | 바로 사용 가능 |
| 포트 제약 | 없음 | 없음 | 30000-32767 제한 |
| 운영 성숙도 | CNCF Sandbox | 상대적으로 낮음 | Kubernetes 기본 기능 |

### 선택 이유

NodePort는 Kubernetes 기본 기능이지만 **30000-32767 포트 범위로 제한**되어 표준 HTTP(80), HTTPS(443) 포트 사용이 불가능합니다. 사용자가 `http://example.com:30080`처럼 비표준 포트를 입력해야 하므로 실무 서비스로 적합하지 않습니다.

kube-vip은 주로 Control Plane HA 구성에 사용되며, 일반 Service LoadBalancer로 활용 시 BGP 라우터 설정이 필요한 경우가 많아 일반 이더넷 환경에서 즉시 사용하기 어렵습니다.

MetalLB는 **L2 모드를 통해 별도 BGP 라우터 없이 ARP 프로토콜만으로 External IP를 할당**할 수 있어, 온프레미스 일반 네트워크 환경에서 가장 빠르고 안정적으로 LoadBalancer를 구현할 수 있었습니다. CNCF Sandbox 프로젝트로 커뮤니티 지원도 활발합니다.

</details>

<details>
<summary><b>4. 관측성 에이전트 - Grafana Alloy</b></summary>

### 비교 대상

| 항목 | Grafana Alloy | Promtail + Prometheus | Grafana Agent |
|------|--------------|----------------------|---------------|
| 메트릭 수집 | ✅ 지원 | Prometheus 별도 | ✅ 지원 |
| 로그 수집 | ✅ 지원 | Promtail 별도 | ✅ 지원 |
| 트레이스 수집 | ✅ 지원 | ❌ 미지원 | ✅ 지원 |
| OpenTelemetry 호환 | ✅ 기반 | 제한적 | 제한적 |
| 리소스 소비 | 최적화 (단일 에이전트) | 높음 (별도 배포) | 중간 |
| Grafana Labs 지원 | 공식 권장 | Promtail EOL 예정 | Agent → Alloy 통합 |

### 선택 이유

기존에는 Promtail(로그)과 Prometheus(메트릭)를 각각 배포하여 운영했으나, Grafana Labs가 **Promtail의 EOL(End-of-Life)을 발표**하며 Grafana Alloy로의 통합을 공식 권장했습니다. Alloy는 Promtail, Grafana Agent, OpenTelemetry Collector 기능을 하나의 에이전트로 통합한 것으로, 마이크로서비스 환경에서 **메트릭·로그·트레이스를 단일 에이전트로 수집하여 리소스 효율을 높일 수 있습니다**.

또한 OpenTelemetry를 기반으로 설계되어 향후 관측성 표준과의 호환성이 보장되며, Promtail과 달리 다양한 데이터 소스(AWS CloudWatch, Azure Monitor 등)와의 통합도 가능합니다. 

온프레미스 환경에서 리소스 제약이 있는 상황에서, 별도 에이전트를 여러 개 배포하는 대신 **Alloy 하나로 전체 관측성 스택을 단순화**할 수 있는 것이 핵심 선택 이유였습니다.

</details>

<details>
<summary><b>5. 매니페스트 관리 - Kustomize</b></summary>

### 비교 대상

| 항목 | Kustomize | Helm | 직접 YAML 관리 |
|------|-----------|------|---------------|
| 템플릿 문법 | ❌ 불필요 (순수 YAML) | ✅ Go Template 필수 | ❌ 불필요 |
| 학습 난이도 | 낮음 | 높음 (values.yaml + Go 문법) | 없음 |
| 환경별 오버레이 | ✅ Patch 방식 | ✅ values 분리 | 수동 복사 |
| kubectl 통합 | ✅ 네이티브 (`-k` 옵션) | 별도 CLI 필요 | 기본 지원 |
| 재사용성 | 중간 (Base/Overlay) | 높음 (Chart 배포) | 낮음 |
| 디버깅 난이도 | 낮음 (명확한 Diff) | 높음 (Template 렌더링 확인) | 중간 |

### 선택 이유

Helm은 Chart라는 패키징 개념으로 재사용성이 뛰어나지만, **Go Template 문법과 values.yaml 구조를 학습해야 하며**, 템플릿 렌더링 결과를 예측하기 어려워 디버깅 복잡도가 높습니다. 특히 Kubernetes 매니페스트 자체에 익숙하지 않은 상태에서 Helm까지 학습하면 **오히려 두 가지를 동시에 배우는 부담**이 생깁니다.

Kustomize는 **순수 YAML 오버레이 방식**으로 Base 매니페스트를 정의하고, 환경별로 Patch를 적용하는 구조입니다. 별도 템플릿 문법이 없어 YAML 파일 자체가 최종 배포 형태와 동일하며, `kubectl apply -k` 명령으로 kubectl에 네이티브 통합되어 있어 추가 도구 설치가 불필요합니다.

**먼저 Kustomize로 매니페스트 구조를 완전히 이해한 뒤, 향후 복잡한 차트 배포가 필요할 때 Helm으로 전환하는 단계적 학습 전략**을 선택했습니다.

</details>

<details>
<summary><b>6. CNI 플러그인 - Calico</b></summary>

### 비교 대상

| 항목 | Calico | Flannel | Cilium |
|------|--------|---------|--------|
| Network Policy | ✅ 완전 지원 | ❌ 미지원 | ✅ 완전 지원 |
| 성능 | 높음 | 중간 | 매우 높음 (eBPF) |
| 설치 복잡도 | 낮음 | 매우 낮음 | 높음 |
| 온프레미스 적합성 | 높음 | 높음 | 커널 요구사항 있음 |
| BGP 라우팅 | ✅ 지원 | ❌ 미지원 | ✅ 지원 |
| 운영 성숙도 | 매우 높음 | 높음 | 상대적으로 낮음 |

### 선택 이유

Flannel은 설치가 매우 간단하지만 **Network Policy를 지원하지 않아 Pod 간 트래픽 제어가 불가능**합니다. 마이크로서비스 환경에서는 서비스 간 통신을 명시적으로 허용/차단하는 네트워크 보안 격리가 필수이므로, Flannel은 프로덕션 환경에 적합하지 않습니다.

Cilium은 eBPF 기반으로 성능이 매우 뛰어나지만, **Linux 커널 4.9 이상(권장 5.10+)을 요구**하며, 온프레미스 환경에서 레거시 커널 버전과의 호환성 문제가 발생할 수 있습니다. 또한 상대적으로 최신 기술이라 트러블슈팅 자료가 Calico 대비 적습니다.

Calico는 **Network Policy 완전 지원, 낮은 설치 복잡도, 온프레미스 환경 안정성**을 모두 충족하며, 엔터프라이즈 환경에서 오랜 기간 검증된 CNI입니다. NetworkPolicy를 통해 서비스별 Ingress/Egress 규칙을 세밀하게 정의할 수 있어, 보안 요구사항을 충족하는 동시에 운영 안정성을 확보할 수 있었습니다.

</details>

---

## 관련 문서

- [[시스템 아키텍처 설계](https://claude.ai/chat/System-Architecture-Design)](System-Architecture-Design) - 선택한 기술들의 전체 구성도
- [[네트워크 설계 (Calico / MetalLB)](https://claude.ai/chat/Networking-Design)](Networking-Design) - CNI 및 LoadBalancer 상세 설계
- [[통합 모니터링 (Metrics / Logs)](https://claude.ai/chat/Observability-Design)](Observability-Design) - Alloy 기반 관측성 스택
- [[배포 파이프라인 (CI/CD)](https://claude.ai/chat/CI-CD-Workflow)](CI-CD-Workflow) - GitLab CI + ArgoCD 통합 구조