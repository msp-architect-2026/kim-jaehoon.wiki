# 문제 정의 및 환경 분석

## 개요
본 문서는 프로젝트 착수 배경, 온프레미스 환경에서 발생하는 운영 문제, 하드웨어 구성 및 제약 조건을 기록합니다. 어떤 문제를 해결하고자 했는지, 그 출발점을 명확히 합니다.

## 문제 정의
온프레미스 환경에서 마이크로서비스를 운영할 때, 자동화 설계 없이는 다음 영역이 모두 수동 개입 대상이 됩니다.

<details>
<summary><b>1. 배포 프로세스의 수동성</b></summary>

자동화 설계 없이는 매 배포마다 수작업이 발생합니다.

| 항목 | 수동 운영 시 | 자동화 목표 |
| :--- | :--- | :--- |
| **이미지 빌드** | 개발자가 직접 `docker build` 실행 | 코드 푸시 시 파이프라인 자동 트리거 |
| **이미지 푸시** | 레지스트리 주소 직접 지정 후 `push` | GitLab CI가 Registry로 자동 `push` |
| **클러스터 반영** | `kubectl apply` 수동 실행 | Argo CD가 Git 상태 감지 후 자동 Sync |

</details>

<details>
<summary><b>2. 인프라 변경 추적 불가</b></summary>

`kubectl`로 직접 리소스를 수정하면 변경 이력이 남지 않습니다.
누가, 언제, 무엇을 바꿨는지 파악이 불가능하며, 이전 상태로 되돌릴 기준점이 없습니다.
**GitOps 원칙**을 적용하면 모든 인프라 변경이 Git commit으로 기록되며, 롤백은 Git revert로 처리됩니다.

</details>

<details>
<summary><b>3. 장애 감지의 지연</b></summary>

별도 관측성 스택이 없으면 Pod 비정상 상태를 `kubectl get pods`로 직접 확인해야 합니다.
장애 인지 시점이 수동 확인에 의존하게 됩니다.
메트릭·로그를 통합 수집하고 대시보드로 가시화하면, 이상 징후를 능동적으로 탐지할 수 있습니다.

</details>

<details>
<summary><b>4. 인프라 레이어 직접 구현 필요</b></summary>

온프레미스 환경에서는 LoadBalancer, Container Registry, Ingress, 모니터링 스택을 모두 직접 구축해야 합니다.

| 기능 영역 | 선택 구현체 |
| :--- | :--- |
| **LoadBalancer** | MetalLB (L2 모드) |
| **Container Registry** | GitLab Registry (Self-hosted) |
| **Ingress / 트래픽 제어** | Ingress-NGINX |
| **메트릭·로그 수집 및 시각화** | Grafana Alloy + Prometheus + Loki + Grafana |
| **CI/CD** | GitLab CI + Argo CD |

</details>

---

## 환경 분석



### 하드웨어 구성
| 구분 | 역할 | OS | CPU | RAM | Disk |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Management Server** | GitLab, Grafana, GitLab Runner | Rocky Linux 9 | 6코어 | 12GB | 100GB |
| **Control Plane** | kube-apiserver, Argo CD, MetalLB Controller, Calico | Ubuntu 22.04 LTS | 4코어 | 6GB | 30GB |
| **Worker Node 1** | Online Boutique 서비스, Alloy | Ubuntu 22.04 LTS | 3코어 | 4GB | 30GB |
| **Worker Node 2** | Online Boutique 서비스, Alloy | Ubuntu 22.04 LTS | 3코어 | 4GB | 30GB |

### 네트워크 구성
| 항목 | 값 |
| :--- | :--- |
| **클러스터 네트워크 대역** | `192.168.x.x/24` |
| **GitLab 서버 IP** | `192.168.x.x` |
| **GitLab Registry** | `192.168.x.x:5050` |
| **MetalLB VIP (Ingress 진입점)** | `192.168.x.x` |
| **클러스터 내부 통신** | Calico CNI (Network Policy 적용) |

### 서비스 대상
* **Google microservices-demo (Online Boutique)**를 애플리케이션 소스로 사용합니다.
* 총 10개 마이크로서비스로 구성된 e-commerce 데모 애플리케이션이며, Helm을 통해 클러스터에 배포됩니다.
* 본 프로젝트에서는 upstream 소스를 직접 수정하지 않고, **Helm의 사용자 정의 values.yaml을 활용하여 프라이빗 레지스트리 경로 및 환경 설정을 주입(Override)**합니다.

### 제약 조건

<details>
<summary><b>리소스 제약</b></summary>

* Worker Node 각 4GB RAM 환경에서 10개 서비스를 운영하므로, 각 서비스의 `resource request/limit` 설정이 중요합니다.
* Control Plane 6GB 구성에서 Argo CD, MetalLB, Calico가 동시에 동작하는 점도 고려 대상입니다.

</details>

<details>
<summary><b>네트워크 제약</b></summary>

* BGP 라우터가 없는 일반 이더넷 환경이므로 MetalLB는 **L2 모드**로만 운영됩니다.
* MetalLB IP 풀 크기가 제한적이므로, LoadBalancer 타입 서비스를 최소화하고 **Ingress**로 트래픽을 집중하는 구조를 채택했습니다.

</details>

<details>
<summary><b>레지스트리 접근 제약</b></summary>

* 외부 퍼블릭 레지스트리(GCR 등)에 대한 접근을 최소화하고, 모든 이미지는 Self-hosted GitLab Registry에서 pull하도록 Kustomize overlay에 이미지 경로를 재정의합니다.

</details>

---

## 설계 목표



| 목표 | 구현 수단 |
| :--- | :--- |
| **배포 자동화** | GitLab CI → GitLab Registry → Argo CD Sync |
| **인프라 변경 추적** | GitOps (모든 변경을 Git commit으로 관리) |
| **장애 가시화** | Grafana Alloy → Prometheus + Loki → Grafana 대시보드 |
| **인프라 레이어 자체 구축** | MetalLB, GitLab Registry, Ingress-NGINX 직접 설치 및 운영 |