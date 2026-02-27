# 📊 Technology Decision Records

> [!NOTE]
> 본 문서는 플랫폼 구축 과정에서 주요 기술을 선택할 때 검토한 대안들과 최종 선택 근거를 기록합니다. 각 기술의 장단점을 온프레미스 베어메탈 환경 기준으로 비교하여 스택을 선정했습니다.

---

## Index

| # | 결정 항목 | 선택 |
| :---: | :--- | :--- |
| 1 | GitOps CD 도구 | Argo CD |
| 2 | CNI (Container Network Interface) | Calico |
| 3 | 온프레미스 로드밸런서 | MetalLB |
| 4 | Ingress Controller | Ingress-NGINX |
| 5 | 로그 수집 스택 | Loki + Promtail |
| 6 | Repository 서버 | GitLab (Self-hosted) |
| 7 | Container Registry | GitLab Registry |
| 8 | CI 도구 및 Runner | GitLab CI + GitLab Runner |
| 9 | 컨테이너 런타임 | containerd |
| 10 | 플랫폼 서버 OS | Rocky Linux 9 |
| 11 | K8s 노드 OS | Ubuntu 22.04 LTS |

---

## 1. GitOps CD 도구 — Argo CD

| 항목 | Argo CD | Flux CD | Jenkins X |
| :--- | :---: | :---: | :---: |
| Web UI 대시보드 | 지원 | 미지원 (CLI 중심) | 제한적 |
| Self-Healing | 지원 | 지원 | 설정 복잡 |
| 리소스 소비 | 중간 (Redis 포함) | 경량 | 높음 |
| 학습 난이도 | 낮음 | 중간 | 높음 |
| GitOps 성숙도 | CNCF Graduated | CNCF Graduated | 낮음 |
| 온프레미스 적합성 | 높음 | 높음 | 낮음 |

**선택: Argo CD**

Flux CD가 리소스 소비 면에서 유리하지만, Sync 상태·Diff·Rollback을 시각적으로 확인하고 운영하기 위해 Web UI가 필수적이었습니다. Jenkins X는 클라우드 네이티브 환경에 최적화되어 있어 온프레미스 베어메탈 환경에는 적합하지 않았습니다.

---

## 2. CNI (Container Network Interface) — Calico

| 항목 | Calico | Flannel | Cilium |
| :--- | :---: | :---: | :---: |
| Network Policy | 완전 지원 | 미지원 | 완전 지원 |
| 성능 | 높음 | 중간 | 매우 높음 (eBPF) |
| 설치 복잡도 | 낮음 | 매우 낮음 | 높음 |
| 온프레미스 적합성 | 높음 | 높음 | 커널 요구사항 있음 |
| BGP 라우팅 | 지원 | 미지원 | 지원 |
| 운영 성숙도 | 매우 높음 | 높음 | 상대적으로 낮음 |

**선택: Calico**

Flannel은 설치가 단순하지만 Network Policy를 지원하지 않아 보안 격리 설계가 불가능합니다. Cilium은 eBPF 기반의 고성능 CNI이지만 커널 버전 요구사항이 높아 온프레미스 환경에서 호환성 리스크가 있었습니다. Calico는 Network Policy 완전 지원, 온프레미스 안정성, 낮은 설치 복잡도를 모두 충족했습니다.

---

## 3. 온프레미스 로드밸런서 — MetalLB

| 항목 | MetalLB | kube-vip | NodePort 직접 사용 |
| :--- | :---: | :---: | :---: |
| LoadBalancer 타입 지원 | 지원 | 지원 | 미지원 |
| 설치 복잡도 | 낮음 | 중간 | 없음 |
| L2/BGP 모드 | 둘 다 지원 | BGP 중심 | 해당 없음 |
| 일반 이더넷 환경 | L2 모드로 즉시 사용 | 추가 설정 필요 | 바로 사용 가능 |
| 포트 제약 | 없음 | 없음 | 30000-32767 제한 |
| 운영 성숙도 | CNCF Sandbox | 상대적으로 낮음 | Kubernetes 기본 기능 |

**선택: MetalLB (L2 모드)**

NodePort는 30000-32767 포트 범위 제약으로 표준 HTTP/HTTPS 포트(80/443) 사용이 불가능합니다. kube-vip은 Control Plane HA에 주로 사용되며 일반 이더넷 환경에서 추가 설정 부담이 있었습니다. MetalLB는 별도의 BGP 라우터 없이 L2 모드로 즉시 동작하는 가장 현실적인 선택이었습니다.

---

## 4. Ingress Controller — Ingress-NGINX

| 항목 | Ingress-NGINX | Traefik | HAProxy Ingress |
| :--- | :---: | :---: | :---: |
| Kubernetes 공식 지원 | 공식 프로젝트 | 서드파티 | 서드파티 |
| 설정 방식 | Annotation + ConfigMap | CRD (IngressRoute) | ConfigMap |
| TLS 처리 | 지원 | 지원 | 지원 |
| 학습 난이도 | 낮음 | 중간 | 높음 |
| 문서 및 커뮤니티 | 매우 풍부 | 풍부 | 상대적으로 적음 |
| 온프레미스 적합성 | 높음 | 높음 | 높음 |

**선택: Ingress-NGINX**

Traefik은 CRD 기반의 IngressRoute를 사용하여 Kubernetes 표준 Ingress 스펙과 다릅니다. 이는 이식성을 낮추고 학습 부담을 높입니다. HAProxy는 고성능이지만 설정이 복잡하고 커뮤니티 자료가 상대적으로 적습니다. Ingress-NGINX는 Kubernetes 공식 프로젝트로 표준 Ingress 스펙을 따르며, 문서와 트러블슈팅 자료가 가장 풍부했습니다.

---

## 5. 로그 수집 스택 — Loki + Promtail

| 항목 | Loki + Promtail | ELK Stack | EFK Stack |
| :--- | :---: | :---: | :---: |
| 리소스 소비 | 매우 낮음 | 매우 높음 | 높음 |
| Grafana 통합 | 네이티브 통합 | 별도 설정 | 별도 설정 |
| 로그 인덱싱 | 라벨 기반 (제한적) | 전문 검색 | 전문 검색 |
| 설치 복잡도 | 낮음 | 높음 | 중간 |
| 온프레미스 적합성 | 높음 | 리소스 부담 큼 | 리소스 부담 있음 |
| 메트릭·로그 통합 UI | 단일 Grafana | 별도 도구 필요 | 별도 도구 필요 |

**선택: Loki + Promtail**

ELK/EFK는 전문 검색 기능이 뛰어나지만 Elasticsearch의 리소스 소비(최소 2GB+ RAM)가 온프레미스 제한 환경에서 부담이었습니다. Loki는 로그를 인덱싱하지 않고 라벨 기반으로 저장하여 리소스 소비가 훨씬 적으며, 이미 도입한 Grafana와 네이티브로 통합되어 메트릭과 로그를 단일 대시보드에서 확인할 수 있었습니다.

---

## 6. Repository 서버 — GitLab (Self-hosted)

| 항목 | GitLab Self-hosted | GitHub | Gitea |
| :--- | :---: | :---: | :---: |
| 온프레미스 완전 운영 | 지원 | 미지원 (클라우드 기반) | 지원 |
| 코드 보안 (외부 유출) | 완전 차단 | 외부 서버 저장 | 완전 차단 |
| CI/CD 통합 | 네이티브 (GitLab CI) | GitHub Actions | 제한적 |
| Container Registry 내장 | 지원 | GitHub Packages | 미지원 |
| 학습 난이도 | 중간 | 낮음 | 낮음 |
| 엔터프라이즈 기능 | 풍부 | 풍부 | 제한적 |

**선택: GitLab Self-hosted**

GitHub는 클라우드 기반으로 코드가 외부 서버에 저장되어 온프레미스 보안 정책과 맞지 않습니다. Gitea는 경량 Self-hosted SCM이지만 CI/CD 통합과 Container Registry가 취약하여 별도 도구를 추가해야 합니다. GitLab Self-hosted는 코드·Registry·CI가 단일 플랫폼에서 온프레미스로 완전히 통합 운영 가능한 유일한 선택이었습니다.

---

## 7. Container Registry — GitLab Registry

| 항목 | GitLab Registry | Docker Hub | Harbor |
| :--- | :---: | :---: | :---: |
| 온프레미스 운영 | 지원 (GitLab 내장) | 미지원 (클라우드) | 지원 (별도 설치) |
| 프라이빗 이미지 보안 | 완전 차단 | 기본값 퍼블릭 | 완전 차단 |
| GitLab CI 통합 | 네이티브 | 별도 인증 설정 | 별도 인증 설정 |
| Pull Rate Limit | 없음 | 무료 플랜 제한 있음 | 없음 |
| 설치/운영 복잡도 | GitLab에 내장 | 없음 (외부 서비스) | 별도 설치 필요 |
| 접근 제어 | GitLab 권한 연동 | 별도 설정 | 별도 설정 |

**선택: GitLab Registry**

Docker Hub는 기본값이 퍼블릭이라 프라이빗 이미지 보안이 취약하고, 무료 플랜에서 Pull Rate Limit으로 CI 파이프라인이 제한될 수 있습니다. Harbor는 기능이 풍부하지만 별도 설치 및 운영 비용이 추가됩니다. GitLab Registry는 GitLab에 내장되어 있어 추가 설치 없이 GitLab CI 파이프라인과 네이티브로 통합되며, GitLab 계정 권한이 그대로 Registry 접근 제어에 연동됩니다.

---

## 8. CI 도구 및 Runner — GitLab CI + GitLab Runner

| 항목 | GitLab CI + Runner | Jenkins | GitHub Actions |
| :--- | :---: | :---: | :---: |
| 온프레미스 운영 | 완전 지원 | 완전 지원 | 클라우드 중심 |
| SCM·Registry 통합 | 네이티브 통합 | 플러그인 필요 | GitHub 전용 |
| 설정 방식 | YAML 코드 기반 | UI + Groovy 혼재 | YAML 코드 기반 |
| Runner 구성 복잡도 | 낮음 | 높음 (Agent 설정) | 중간 |
| GitLab 연동 | 네이티브 | 플러그인 필요 | 미지원 |
| GitOps 적합성 | 높음 | 중간 | 중간 |

**선택: GitLab CI + GitLab Runner**

GitHub Actions는 클라우드 중심 설계로 완전한 온프레미스 운영에 제약이 있습니다. Jenkins는 풍부한 플러그인 생태계가 있지만 UI 중심의 파이프라인 관리가 GitOps 원칙(코드로 관리)과 맞지 않으며, GitLab 연동에도 별도 플러그인이 필요합니다. GitLab Runner는 GitLab CI와 네이티브로 통합되어 `.gitlab-ci.yml` 한 파일로 빌드·테스트·배포 파이프라인을 코드로 완전히 관리할 수 있었습니다.

---

## 9. 컨테이너 런타임 — containerd

| 항목 | containerd | CRI-O | Docker Engine |
| :--- | :---: | :---: | :---: |
| Kubernetes CRI 지원 | 네이티브 | 네이티브 | v1.24부터 미지원 |
| 리소스 소비 | 경량 | 경량 | 상대적으로 높음 |
| kubeadm 공식 권장 | 권장 | 지원 | 미지원 |
| OCI 이미지 호환성 | 지원 | 지원 | 지원 |
| 디버깅 도구 | crictl, nerdctl | crictl | docker CLI |
| 운영 성숙도 | CNCF Graduated | CNCF Graduated | K8s 외 환경에서 높음 |

**선택: containerd**

Docker Engine은 Kubernetes v1.24부터 dockershim이 제거되어 직접 사용이 불가능합니다. CRI-O는 Kubernetes 전용으로 설계되어 경량이지만 범용 컨테이너 워크로드 지원이 containerd보다 제한적입니다. containerd는 kubeadm 공식 권장 런타임이며 Docker와 동일한 OCI 이미지 포맷을 사용하여 기존 워크플로우와의 호환성이 높았습니다.

---

## 10. 플랫폼 서버 OS — Rocky Linux 9

| 항목 | Rocky Linux 9 | CentOS 7 | Debian 12 |
| :--- | :---: | :---: | :---: |
| 지원 기간 | 2032년까지 | 2024년 EOL | 2028년까지 |
| RHEL 완전 호환 | 지원 | 지원 | 미지원 |
| 엔터프라이즈 표준 | 높음 | 낮음 (EOL) | 중간 |
| SELinux 기본 설정 | 활성화 | 활성화 | 미활성화 |
| 장기 운영 안정성 | 높음 | 낮음 (EOL) | 높음 |
| 패키지 생태계 | dnf / RPM | yum / RPM | apt / DEB |

**선택: Rocky Linux 9**

CentOS 7은 2024년 EOL로 보안 업데이트가 중단되어 장기 운영 서버로 부적합합니다. Debian은 안정적이지만 엔터프라이즈 환경 표준인 RHEL 계열과의 호환성이 없습니다. Rocky Linux 9는 RHEL 완전 호환으로 엔터프라이즈 안정성을 제공하며 2032년까지 장기 지원이 보장됩니다. GitLab처럼 장기 운영이 필요한 플랫폼 서비스에 적합한 선택입니다.

---

## 11. K8s 노드 OS — Ubuntu 22.04 LTS

| 항목 | Ubuntu 22.04 LTS | Ubuntu 24.04 LTS | Ubuntu 20.04 LTS |
| :--- | :---: | :---: | :---: |
| Standard Support 종료 | 2027년 | 2029년 | 2025년 |
| ESM(Extended) 지원 종료 | 2032년 | 2034년 | 2030년 |
| Kubernetes 공식 문서 기준 | 기준 | 최신 (자료 적음) | 구버전 |
| 클라우드 네이티브 도구 호환성 | 매우 높음 | 높음 (검증 중) | 높음 |
| 트러블슈팅 커뮤니티 자료 | 매우 풍부 | 상대적으로 적음 | 풍부 |
| 안정성 (출시 후 경과) | 검증 완료 | 초기 버전 리스크 | 검증 완료 |

**선택: Ubuntu 22.04 LTS**

Ubuntu 20.04는 2025년 Standard Support 종료로 노드 OS로 채택하기에 수명이 짧습니다. Ubuntu 24.04는 최신 LTS이지만 출시 초기 단계로 패키지 호환성 이슈와 예상치 못한 버그가 존재할 수 있습니다. 안정성이 검증된 버전을 선택하는 것은 실무에서도 일반적인 접근입니다. Ubuntu 22.04는 ESM 포함 시 2032년까지 지원이 보장되며, kubeadm 공식 가이드 기준 OS로 트러블슈팅 자료가 가장 풍부하여 문제 발생 시 빠른 해결이 가능합니다.

---

## 🔗 Related Documents

* [🗺️ Architecture Hub](Architecture)
* [🖥️ Infrastructure Architecture](Infrastructure-Architecture)
* [🌐 Ingress & Traffic Flow](Ingress-Traffic-Flow)
