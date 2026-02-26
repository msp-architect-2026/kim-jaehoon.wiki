
# 📊 Technology Decision Records

> [!NOTE]
> 본 문서는 플랫폼 구축 과정에서 주요 기술을 선택할 때 검토한 대안들과 최종 선택 근거를 기록합니다. 단순 채택이 아닌 각 기술의 장단점을 비교하여 온프레미스 베어메탈 환경에 최적화된 스택을 선정했습니다.

---

## 1. GitOps CD 도구 — Argo CD 선택

| 항목 | **Argo CD** ✅ | Flux CD | Jenkins X |
| :--- | :--- | :--- | :--- |
| **UI 대시보드** | ✅ 풍부한 Web UI | ❌ CLI 중심 | ⚠️ 제한적 |
| **Self-Healing** | ✅ 자동 복구 | ✅ 자동 복구 | ⚠️ 설정 복잡 |
| **리소스 소비** | ⚠️ 중간 (Redis 포함) | ✅ 경량 | ❌ 무거움 |
| **학습 난이도** | ✅ 낮음 | ⚠️ 중간 | ❌ 높음 |
| **GitOps 성숙도** | ✅ CNCF Graduated | ✅ CNCF Graduated | ⚠️ 성숙도 낮음 |
| **멀티 클러스터** | ✅ 지원 | ✅ 지원 | ⚠️ 제한적 |

**선택 근거:** Flux CD가 리소스 소비 면에서 유리하지만, 온프레미스 환경에서 Sync 상태·Diff·Rollback을 시각적으로 확인하고 운영하기 위해 Web UI가 필수적이었습니다. Jenkins X는 클라우드 네이티브 환경에 최적화되어 있어 온프레미스 베어메탈에는 적합하지 않았습니다.

---

## 2. CNI (Container Network Interface) — Calico 선택

| 항목 | **Calico** ✅ | Flannel | Cilium |
| :--- | :--- | :--- | :--- |
| **Network Policy** | ✅ 완전 지원 | ❌ 미지원 | ✅ 완전 지원 |
| **성능** | ✅ 높음 (eBPF 선택적) | ⚠️ 중간 | ✅ 매우 높음 (eBPF) |
| **설치 복잡도** | ✅ 낮음 | ✅ 매우 낮음 | ⚠️ 높음 |
| **온프레미스 적합성** | ✅ 높음 | ✅ 높음 | ⚠️ 커널 요구사항 있음 |
| **BGP 라우팅** | ✅ 지원 | ❌ 미지원 | ✅ 지원 |
| **운영 성숙도** | ✅ 매우 높음 | ✅ 높음 | ⚠️ 상대적으로 낮음 |

**선택 근거:** Flannel은 설치가 단순하지만 Network Policy를 지원하지 않아 보안 격리 설계가 불가능합니다. Cilium은 eBPF 기반의 고성능 CNI이지만 커널 버전 요구사항이 높아 온프레미스 환경에서 호환성 리스크가 있었습니다. Calico는 Network Policy 완전 지원, 온프레미스 안정성, 낮은 설치 복잡도를 모두 충족했습니다.

---

## 3. 온프레미스 로드밸런서 — MetalLB 선택

| 항목 | **MetalLB** ✅ | kube-vip | NodePort 직접 사용 |
| :--- | :--- | :--- | :--- |
| **LoadBalancer 타입 지원** | ✅ 지원 | ✅ 지원 | ❌ 미지원 |
| **설치 복잡도** | ✅ 낮음 | ⚠️ 중간 | ✅ 없음 |
| **L2/BGP 모드** | ✅ 둘 다 지원 | ⚠️ BGP 중심 | ❌ 해당 없음 |
| **일반 이더넷 환경** | ✅ L2 모드로 즉시 사용 | ⚠️ 추가 설정 필요 | ✅ 바로 사용 가능 |
| **포트 제약** | ❌ 없음 | ❌ 없음 | ⚠️ 30000-32767 제한 |
| **운영 성숙도** | ✅ CNCF Sandbox | ⚠️ 상대적으로 낮음 | ✅ Kubernetes 기본 기능 |

**선택 근거:** NodePort는 30000-32767 포트 범위 제약으로 표준 HTTP/HTTPS 포트(80/443) 사용이 불가능합니다. kube-vip은 Control Plane HA에 주로 사용되며 일반 이더넷 환경에서 추가 설정 부담이 있었습니다. MetalLB는 학원/사무실 수준의 일반 이더넷 환경에서 별도 BGP 라우터 없이 L2 모드로 즉시 동작하는 가장 현실적인 선택이었습니다.

---

## 4. 로그 수집 스택 — Loki + Promtail 선택

| 항목 | **Loki + Promtail** ✅ | ELK Stack | EFK Stack |
| :--- | :--- | :--- | :--- |
| **리소스 소비** | ✅ 매우 낮음 | ❌ 매우 높음 | ⚠️ 높음 |
| **Grafana 통합** | ✅ 네이티브 통합 | ⚠️ 별도 설정 | ⚠️ 별도 설정 |
| **로그 인덱싱** | ⚠️ 라벨 기반 (제한적) | ✅ 전문 검색 | ✅ 전문 검색 |
| **설치 복잡도** | ✅ 낮음 | ❌ 높음 | ⚠️ 중간 |
| **온프레미스 적합성** | ✅ 높음 | ⚠️ 리소스 부담 큼 | ⚠️ 리소스 부담 있음 |
| **메트릭 통합** | ✅ Prometheus와 동일 UI | ⚠️ 별도 도구 필요 | ⚠️ 별도 도구 필요 |

**선택 근거:** ELK/EFK는 전문 검색 기능이 뛰어나지만 Elasticsearch의 리소스 소비(최소 2GB+ RAM)가 온프레미스 제한 환경에서 부담이었습니다. Loki는 로그를 인덱싱하지 않고 라벨 기반으로 저장하여 리소스 소비가 훨씬 적으며, 이미 도입한 Grafana와 네이티브로 통합되어 메트릭과 로그를 단일 대시보드에서 확인할 수 있었습니다.

---

## 5. CI 도구 — GitLab CI 선택

| 항목 | **GitLab CI** ✅ | Jenkins | GitHub Actions |
| :--- | :--- | :--- | :--- |
| **온프레미스 운영** | ✅ Self-hosted 완전 지원 | ✅ Self-hosted | ⚠️ 클라우드 중심 |
| **SCM 통합** | ✅ GitLab과 네이티브 통합 | ⚠️ 별도 설정 필요 | ✅ GitHub과 네이티브 통합 |
| **Runner 구성** | ✅ Docker Runner 간단 | ⚠️ Agent 설정 복잡 | ⚠️ Self-hosted Runner 별도 |
| **설정 방식** | ✅ `.gitlab-ci.yml` 코드 기반 | ⚠️ UI + Groovy 혼재 | ✅ YAML 코드 기반 |
| **레지스트리 통합** | ✅ Container Registry 내장 | ❌ 별도 구성 필요 | ⚠️ GitHub Packages |
| **학습 난이도** | ✅ 낮음 | ❌ 높음 | ✅ 낮음 |

**선택 근거:** GitHub Actions는 클라우드 중심 설계로 완전한 온프레미스 운영에 제약이 있습니다. Jenkins는 풍부한 플러그인 생태계가 있지만 설정이 복잡하고 UI 중심의 파이프라인 관리가 GitOps 원칙(코드로 관리)과 맞지 않았습니다. GitLab CI는 SCM·Registry·CI가 단일 플랫폼에 통합되어 있어 온프레미스 환경에서 가장 심플한 구성이 가능했습니다.

---

## 6. 컨테이너 런타임 — containerd 선택

| 항목 | **containerd** ✅ | CRI-O | Docker Engine |
| :--- | :--- | :--- | :--- |
| **Kubernetes CRI 지원** | ✅ 네이티브 | ✅ 네이티브 | ⚠️ dockershim 제거됨 (v1.24+) |
| **리소스 소비** | ✅ 경량 | ✅ 경량 | ❌ 상대적으로 무거움 |
| **kubeadm 기본 권장** | ✅ 공식 권장 | ⚠️ 지원 | ❌ v1.24부터 미지원 |
| **이미지 호환성** | ✅ OCI 표준 | ✅ OCI 표준 | ✅ OCI 표준 |
| **운영 성숙도** | ✅ CNCF Graduated | ✅ CNCF Graduated | ✅ 높음 (K8s 외 환경) |
| **디버깅 도구** | ✅ crictl, nerdctl | ⚠️ crictl | ✅ docker CLI |

**선택 근거:** Docker Engine은 Kubernetes v1.24부터 dockershim이 제거되어 직접 사용이 불가능합니다. CRI-O는 Kubernetes 전용으로 설계되어 경량이지만 범용 컨테이너 워크로드 지원이 containerd보다 제한적입니다. containerd는 kubeadm 공식 권장 런타임이며 Docker와 동일한 이미지 포맷(OCI)을 사용하여 기존 워크플로우와의 호환성이 높았습니다.

---

## 🔗 Related Documents

* [🗺️ Architecture Hub](Architecture)
* [🖥️ Infrastructure Architecture](Infrastructure-Architecture)
* [🌐 Ingress & Traffic Flow](Ingress-Traffic-Flow)
