# 문제 정의 및 환경 분석

## 개요
본 문서는 프로젝트 착수 배경, 온프레미스 환경에서 발생하는 운영 문제, 하드웨어 구성 및 제약 조건을 기록한 것이다. 어떤 문제를 해결하고자 하였는지 그 출발점을 명확히 하는 것을 목적으로 한다.

## 문제 정의
온프레미스 환경에서 마이크로서비스를 운영할 때 자동화 설계가 존재하지 않으면 다음 영역이 모두 수동 개입 대상이 된다.

<details>
<summary><b>1. 배포 프로세스의 수동성</b></summary>

자동화 설계가 존재하지 않으면 매 배포마다 수작업이 발생한다.

| 항목 | 수동 운영 시 | 자동화 목표 |
| :--- | :--- | :--- |
| **이미지 빌드** | 개발자가 직접 `docker build` 실행 | 코드 푸시 시 파이프라인 자동 트리거 |
| **이미지 푸시** | 레지스트리 주소 직접 지정 후 `push` | GitLab CI가 Registry로 자동 `push` |
| **클러스터 반영** | `kubectl apply` 수동 실행 | Argo CD가 Git 상태 감지 후 자동 Sync |

</details>

<details>
<summary><b>2. 인프라 변경 추적 불가</b></summary>

`kubectl` 명령을 통해 직접 리소스를 수정할 경우 변경 이력이 기록되지 않는다.  
누가 언제 무엇을 변경하였는지 파악하기 어려우며, 이전 상태로 되돌릴 기준점도 존재하지 않는다.  
**GitOps 원칙**을 적용하면 모든 인프라 변경 사항이 Git commit으로 기록되며, 롤백은 Git revert를 통해 수행된다.

</details>

<details>
<summary><b>3. 장애 감지의 지연</b></summary>

별도의 관측성 스택이 존재하지 않을 경우 Pod의 비정상 상태를 `kubectl get pods` 명령으로 직접 확인해야 한다.  
이 경우 장애 인지 시점이 수동 확인에 의존하게 된다.  
메트릭과 로그를 통합 수집하고 대시보드를 통해 시각화하면 이상 징후를 보다 능동적으로 탐지할 수 있다.

</details>

<details>
<summary><b>4. 인프라 레이어 직접 구현 필요</b></summary>

온프레미스 환경에서는 LoadBalancer, Container Registry, Ingress, 모니터링 스택을 모두 직접 구축해야 한다.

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
| **Management Server** | GitLab, Grafana, GitLab Runner | Rocky Linux 9 | 8코어 | 16GB | 100GB |
| **Control Plane** | kube-apiserver, Argo CD, MetalLB Controller, Calico | Ubuntu 22.04 LTS | 4코어 | 6GB | 30GB |
| **Worker Node 1** | Online Boutique 서비스, Alloy | Ubuntu 22.04 LTS | 2코어 | 4GB | 30GB |
| **Worker Node 2** | Online Boutique 서비스, Alloy | Ubuntu 22.04 LTS | 2코어 | 4GB | 30GB |

### 네트워크 구성
| 항목 | 값 |
| :--- | :--- |
| **클러스터 네트워크 대역** | `192.168.x.x/24` |
| **GitLab 서버 IP** | `192.168.x.x` |
| **GitLab Registry** | `192.168.x.x:5050` |
| **MetalLB VIP (Ingress 진입점)** | `192.168.x.x` |
| **클러스터 내부 통신** | Calico CNI (Network Policy 적용) |

### 서비스 대상
* Google microservices-demo (Online Boutique)를 애플리케이션 소스로 사용하였다.  
* 해당 애플리케이션은 총 10개의 마이크로서비스로 구성된 e-commerce 데모 애플리케이션이며 Helm을 통해 클러스터에 배포된다.  
* 본 프로젝트에서는 upstream 소스를 직접 수정하지 않았으며 Helm의 사용자 정의 `values.yaml`을 활용하여 프라이빗 레지스트리 경로와 환경 설정을 주입(Override)하였다.

### 제약 조건

<details>
<summary><b>리소스 제약</b></summary>

* Worker Node 각각 4GB RAM 환경에서 10개 서비스를 운영하므로 각 서비스의 `resource request/limit` 설정이 중요하였다.
* Control Plane 6GB 환경에서 Argo CD, MetalLB, Calico가 동시에 동작하는 점 또한 고려 대상이었다.

</details>

<details>
<summary><b>네트워크 제약</b></summary>

* BGP 라우터가 존재하지 않는 일반 이더넷 환경이므로 MetalLB는 **L2 모드**로 운영하였다.
* MetalLB IP 풀 크기가 제한적이므로 LoadBalancer 타입 서비스 사용을 최소화하고 **Ingress**로 트래픽을 집중시키는 구조를 채택하였다.

</details>

<details>
<summary><b>레지스트리 접근 제약</b></summary>

* 외부 퍼블릭 레지스트리(GCR 등)에 대한 접근을 최소화하고 모든 이미지는 Self-hosted GitLab Registry에서 pull하도록 `values.yaml`에서 이미지 경로를 재정의하였다.

</details>

---

## 설계 목표

| 목표 | 구현 수단 |
| :--- | :--- |
| **배포 자동화** | GitLab CI → GitLab Registry → Argo CD Sync |
| **인프라 변경 추적** | GitOps (모든 변경을 Git commit으로 관리) |
| **장애 가시화** | Grafana Alloy → Prometheus + Loki → Grafana 대시보드 |
| **인프라 레이어 자체 구축** | MetalLB, GitLab Registry, Ingress-NGINX 직접 설치 및 운영 |