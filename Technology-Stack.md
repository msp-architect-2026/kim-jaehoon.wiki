# 기술 비교 분석 및 결정

## 개요

본 문서는 온프레미스 베어메탈 환경에서 GitOps 기반 마이크로서비스 플랫폼 구축 시 수행한 핵심 기술 선택 과정을 기록한 것이다. 클라우드 환경과 달리 온프레미스 환경에서는 LoadBalancer, DNS, Registry 등의 매니지드 서비스가 존재하지 않으므로 모든 레이어를 직접 설계해야 한다. 이에 따라 설치 복잡도, 리소스 제약, 장기 운영 안정성을 중심으로 기술을 평가하고 선택하였다.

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

Flux CD는 리소스 효율성이 우수하지만 CLI 중심으로 동작하며 Sync 상태 확인, Diff 분석, Rollback 작업 수행 시 명령어 기반 접근이 필요하다. 온프레미스 환경에서는 클라우드 환경과 달리 외부 관리 도구와의 통합이 제한되는 경우가 많으므로, 배포 상태를 시각적으로 즉시 확인할 수 있는 Web UI가 운영 효율성 측면에서 중요하다고 판단하였다.

Jenkins X는 클라우드 네이티브 환경에 최적화된 도구로, 온프레미스 베어메탈 환경에서는 설정 복잡도가 높으며 GitOps 전용 도구로서의 성숙도가 상대적으로 낮다고 판단하여 제외하였다.

ArgoCD는 CNCF Graduated 프로젝트로 안정성이 검증된 GitOps 도구이며, Application 상태, Sync 상태, Health 상태를 대시보드에서 직관적으로 확인할 수 있어 GitOps 운영 복잡도를 낮출 수 있다고 판단하였다.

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

GitHub는 클라우드 기반 플랫폼으로 소스 코드가 외부 서버에 저장되므로 온프레미스 보안 요구사항과 완전히 일치하지 않는다. Gitea는 경량 Self-hosted SCM으로 장점이 있으나 CI/CD와 Container Registry가 기본적으로 통합되어 있지 않기 때문에 Jenkins, Harbor 등의 별도 도구를 추가로 구축하고 연동해야 하는 운영 부담이 존재한다.

GitLab Self-hosted는 코드 저장소, GitLab CI, Container Registry 기능을 하나의 플랫폼에서 통합 제공한다. 이러한 통합 구조 덕분에 인증, 권한 관리, CI/CD 파이프라인 연동을 별도의 복잡한 설정 없이 사용할 수 있었다. 특히 `.gitlab-ci.yml` 파일 하나로 빌드, 테스트, 컨테이너 이미지 생성, Registry 푸시, 배포 트리거까지 GitOps 원칙에 맞춰 코드로 관리할 수 있다는 점이 중요한 선택 이유였다.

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

NodePort는 Kubernetes 기본 기능이지만 30000~32767 범위의 포트로 제한되며, 표준 HTTP(80), HTTPS(443) 포트를 직접 사용할 수 없다. 따라서 사용자가 `http://example.com:30080`과 같이 비표준 포트를 입력해야 하므로 실제 서비스 환경에 적합하지 않다고 판단하였다.

kube-vip은 주로 Control Plane의 고가용성 구성을 위해 사용되는 경우가 많으며, 일반 Service LoadBalancer 용도로 사용할 경우 BGP 라우터 설정이 필요한 상황이 발생할 수 있다. 일반적인 온프레미스 이더넷 환경에서는 즉시 적용하기 어려운 경우가 존재한다.

MetalLB는 L2 모드를 통해 별도의 BGP 라우터 없이 ARP 프로토콜만으로 External IP를 할당할 수 있다. 이러한 특성 덕분에 일반 온프레미스 네트워크 환경에서도 비교적 간단하게 LoadBalancer 기능을 구현할 수 있었다. 또한 CNCF Sandbox 프로젝트로 커뮤니티 활동이 활발하다는 점도 고려하였다.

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

기존에는 Promtail을 통해 로그를 수집하고 Prometheus를 통해 메트릭을 수집하는 구조를 사용하는 경우가 많았다. 그러나 Grafana Labs는 Promtail의 EOL(End-of-Life)을 발표하며 Grafana Alloy로의 통합을 공식적으로 권장하였다.

Grafana Alloy는 Promtail, Grafana Agent, OpenTelemetry Collector의 기능을 하나의 에이전트로 통합한 구성이다. 이를 통해 마이크로서비스 환경에서 메트릭, 로그, 트레이스를 단일 에이전트로 수집할 수 있으며 리소스 효율성을 높일 수 있다.

또한 OpenTelemetry 기반으로 설계되어 향후 관측성 표준과의 호환성이 확보된다는 장점이 있다. 온프레미스 환경에서는 리소스 제약이 존재하므로 여러 개의 에이전트를 별도로 운영하기보다는 Alloy 하나로 관측성 스택을 단순화하는 것이 효율적이라고 판단하였다.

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

Helm은 Chart 기반 패키징 방식으로 재사용성이 높지만 Go Template 문법과 values.yaml 구조를 학습해야 한다. 템플릿 렌더링 결과를 직접 확인해야 하므로 디버깅 과정이 복잡해질 수 있다. Kubernetes 매니페스트 자체에 익숙하지 않은 상태에서 Helm까지 동시에 학습하는 것은 학습 부담을 증가시킬 수 있다고 판단하였다.

Kustomize는 순수 YAML 기반 오버레이 방식을 사용한다. Base 매니페스트를 정의한 뒤 환경별로 Patch를 적용하는 구조이므로 YAML 파일 자체가 최종 배포 형태와 거의 동일하다. 또한 `kubectl apply -k` 명령을 통해 kubectl에 네이티브로 통합되어 별도의 CLI 도구 설치가 필요하지 않다.

따라서 먼저 Kustomize를 활용하여 Kubernetes 매니페스트 구조를 충분히 이해한 뒤, 향후 복잡한 애플리케이션 배포가 필요한 경우 Helm을 도입하는 단계적 학습 전략을 선택하였다.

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

Flannel은 설치가 매우 간단하지만 Network Policy 기능을 지원하지 않는다. 마이크로서비스 환경에서는 서비스 간 트래픽을 명시적으로 허용하거나 차단하는 네트워크 보안 정책이 중요하므로 이러한 기능이 없는 CNI는 운영 환경에 적합하지 않다고 판단하였다.

Cilium은 eBPF 기반 네트워크 기술을 활용하여 매우 높은 성능을 제공하지만 Linux 커널 버전에 대한 요구사항이 존재한다. 온프레미스 환경에서는 다양한 커널 버전이 사용될 수 있으므로 호환성 문제가 발생할 가능성을 고려하였다. 또한 상대적으로 최신 기술이기 때문에 트러블슈팅 자료가 Calico보다 제한적인 경우가 있다.

Calico는 Network Policy를 완전히 지원하며 설치 복잡도가 낮고 온프레미스 환경에서 오랜 기간 안정적으로 사용되어 왔다. NetworkPolicy를 활용하여 서비스별 Ingress 및 Egress 트래픽을 세밀하게 제어할 수 있어 보안 요구사항을 충족하는 동시에 운영 안정성을 확보할 수 있다고 판단하였다.

</details>

---

## 관련 문서

- [시스템 아키텍처 설계](System-Architecture-Design) - 선택한 기술들의 전체 구성도
- [네트워크 설계 (Calico / MetalLB)](Networking-Design) - CNI 및 LoadBalancer 상세 설계
- [통합 모니터링 (Metrics / Logs)](Observability-Design) - Alloy 기반 관측성 스택
- [배포 파이프라인 (CI/CD)](CI-CD-Workflow) - GitLab CI + ArgoCD 통합 구조