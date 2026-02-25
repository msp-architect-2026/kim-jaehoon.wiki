# Infrastructure Architecture

온프레미스 GitOps 플랫폼의 인프라 구성, Kubernetes 노드 역할, 컴포넌트 배치 기준을 설명하는 페이지입니다.

---

## Infrastructure Overview

![Infrastructure Architecture](./docs/images/infrastructure-architecture.png)

---

## 1. Summary

이 프로젝트는 **Platform Server(Mini PC)** 와 **Kubernetes Cluster(kubeadm)** 를 분리하여 운영합니다.

- **Platform Server (Mini PC):** GitLab, Container Registry, GitLab Runner, Grafana
- **Kubernetes Cluster:** Control Plane 1대 + Worker 2대
- **배포 방식:** GitLab CI + Argo CD 기반 GitOps
- **외부 진입:** MetalLB VIP 할당 후 Ingress-NGINX를 통한 라우팅
- **운영 가시성:** Prometheus / Loki / Grafana (Slack Webhook 알림)

이 구조는 제한된 리소스 환경에서 플랫폼/클러스터 역할을 분리하면서, GitOps 배포와 운영 관측성을 안정적으로 연결하기 위한 목적입니다.

---

## 2. Infrastructure Components

### 2.1 Platform Server (Mini PC)

Platform Server는 빌드/배포 파이프라인의 시작점과 운영 가시성 UI/알림 계층을 담당합니다.

구성 요소:
- GitLab (SCM + CI)
- GitLab Container Registry
- GitLab Runner
- Grafana

역할:
- 애플리케이션 소스 코드 저장 및 버전 관리
- CI 파이프라인 실행 (빌드 / 푸시 / GitOps repo 업데이트)
- 컨테이너 이미지 저장소 제공
- 대시보드 시각화 및 운영 상태 확인 (Grafana)
- Grafana Alerting(Webhook) 기반 Slack 알림 전송

배치 이유:
- Kubernetes 클러스터와 분리하여 플랫폼 계층의 운영 책임을 명확히 함
- 클러스터 자원과 빌드 자원의 경쟁을 줄임
- Grafana를 플랫폼 서버에 배치해 대시보드 접근/운영 편의성 확보
- 알림 설정/운영을 Grafana에서 일원화

---

### 2.2 Kubernetes Cluster (kubeadm)

kubeadm 기반으로 구성한 로컬 VM 클러스터입니다.

구성:
- Control Plane x1
- Worker x2

역할:
- 애플리케이션 워크로드 실행
- Argo CD를 통한 GitOps 배포 적용
- 모니터링/로그 수집 계층 운영 (Prometheus / Loki)

---

## 3. Kubernetes Node Roles and Placement

> Kubernetes 노드로 구분되는 대상은 **Control Plane / Worker Node 1 / Worker Node 2**입니다.  
> Platform Server(Mini PC)는 Kubernetes 노드가 아닌 별도 플랫폼 서버입니다.

### 3.1 Control Plane Node (Master)

구성 요소:
- kube-apiserver
- kube-scheduler
- kube-controller-manager
- etcd
- Argo CD (GitOps Controller)

운영 원칙:
- 기본적으로 Control Plane은 클러스터 제어 영역
- 다만 **제한된 리소스 환경에서 워커 노드 자원 분산을 위해 Argo CD를 Control Plane에 배치**

설계 의도:
- GitOps 컨트롤러(Argo CD)를 별도로 배치해 워커 노드의 애플리케이션/관측성 리소스 부담을 줄임
- 리소스가 제한된 홈랩/온프레미스 환경에서 노드 자원 사용을 분산
- 클러스터 제어 + GitOps 운영 흐름을 한 축에서 관리 가능

> 참고: 이 구성은 Control Plane에 워크로드 스케줄링이 가능하도록 설정(taint 처리/허용 정책)한 환경 기준입니다.

---

### 3.2 Worker Node 1 (Application / Ingress Side)

주요 배치 대상:
- MetalLB (VIP 할당 기반 외부 진입 구성)
- Ingress NGINX
- Frontend / Backend Microservices (Online Boutique)

역할:
- 외부 사용자 요청의 진입점 처리
- 애플리케이션 서비스 실행
- Ingress 기반 라우팅 처리

설계 의도:
- 외부 트래픽 처리(Ingress)와 애플리케이션 워크로드를 동일 운영 축으로 관리
- MetalLB VIP → Ingress → Service 흐름을 명확히 유지
- GitOps 적용 결과가 실제 서비스로 반영되는 실행 계층 담당

---

### 3.3 Worker Node 2 (Observability Data Plane)

주요 배치 대상:
- Prometheus
- Loki
- (필요 시 Promtail / Exporter)

역할:
- 메트릭 수집 (Prometheus)
- 로그 수집 및 저장/조회 (Loki)
- Grafana가 조회할 데이터 소스 제공

설계 의도:
- 관측성 데이터 수집/저장 계층을 애플리케이션 워크로드와 분리하여 운영 가시성 확보
- 장애 분석 시 모니터링 계층을 독립적으로 확인 가능
- 리소스 성격이 다른 워크로드(앱 vs 관측성 데이터 수집) 분리

> Grafana는 Worker Node가 아니라 **Platform Server(Mini PC)** 에 배치합니다.  
> Slack 알림은 Alertmanager가 아니라 **Grafana Alerting(Webhook)** 을 사용합니다.

---

## 4. Infrastructure Flow (Operational Perspective)

인프라 관점의 전체 흐름은 아래와 같습니다.

1. 개발자가 소스를 GitLab에 Push
2. GitLab Runner가 CI 파이프라인 실행
3. 빌드된 이미지를 Container Registry에 Push
4. GitOps Repository의 배포 선언 상태 업데이트
5. Argo CD(Control Plane 배치)가 변경 사항 Sync
6. Kubernetes 클러스터(주로 Worker Node)의 워크로드 반영
7. Prometheus / Loki가 클러스터 상태와 로그를 수집
8. Grafana(Platform Server)가 Prometheus / Loki 데이터를 조회
9. Grafana Alerting이 Webhook을 통해 Slack으로 알림 전송

이 흐름에서 Platform Server는 **배포 파이프라인의 시작점 + 시각화/알림 계층**, Kubernetes Cluster는 **실행 및 관측 데이터 수집 계층**으로 분리됩니다.

---

## 5. Network and Access Boundaries (Summary)

이 페이지에서는 인프라 배치 기준 중심으로 설명하며, 세부 라우팅 규칙은 별도 문서에서 다룹니다.

핵심 경계:
- **External → MetalLB VIP:** 외부 접근 진입점
- **MetalLB VIP → Ingress NGINX:** Ingress 라우팅 시작
- **Ingress → Services:** Frontend 및 내부 서비스 연결
- **Platform Server → Cluster:** CI/CD 및 GitOps 동기화 경로
- **Cluster Internal:** 서비스 간 통신, 메트릭/로그 수집 경로
- **Grafana → Slack(Webhook):** 운영 알림 전달 경로

상세 내용:
- Ingress / Service 라우팅: `Ingress & Traffic Flow`
- 인증/비밀정보 정책: `Security Notes`

---

## 6. Design Decisions

### 6.1 Why Platform Server and Cluster Are Separated

플랫폼 서버(Mini PC)에 GitLab/Registry/Runner/Grafana를 두고, Kubernetes 클러스터에는 실행 워크로드와 관측성 데이터 수집 계층을 두는 구조를 선택했습니다.

이유:
- 책임 범위 분리 (Platform vs Runtime)
- 트러블슈팅 단순화
- 빌드 자원과 서비스 자원 분리
- 운영 문서화/설명 용이성 향상
- Grafana 접근성과 운영 편의성 확보

---

### 6.2 Why Argo CD Is Placed on the Control Plane

Argo CD는 Control Plane(Master) 노드에 배치했습니다.

이유:
- 제한된 리소스 환경에서 워커 노드 자원 부담 분산
- 워커 노드는 애플리케이션/관측성 데이터 수집 워크로드에 집중
- GitOps 컨트롤러를 별도 축으로 배치해 운영 구조 명확화

주의점:
- Control Plane에 워크로드를 배치하는 만큼, 리소스 사용량 모니터링 필요
- 운영 환경 규모가 커지면 Argo CD 배치 전략 재검토 가능

---

### 6.3 Why Grafana Handles Alerting (Instead of Alertmanager)

이 프로젝트는 Slack 알림을 **Grafana Alerting(Webhook)** 으로 구성했습니다.

구성 방식:
- Grafana가 Prometheus(메트릭)와 Loki(로그)를 데이터 소스로 조회
- Grafana Alert Rule 평가
- Webhook으로 Slack 알림 전송

이유:
- 대시보드/알림 구성을 Grafana에서 일원화 가능
- 홈랩/학습 환경에서 운영 구성이 단순해짐
- 메트릭/로그 기반 알림 흐름을 한 UI에서 관리 가능

---

## 7. Current Scope and Limitations

현재 범위:
- 로컬/온프레미스 환경 기반 kubeadm 클러스터
- GitOps 기반 배포 자동화
- MetalLB + Ingress 기반 외부 진입
- Prometheus / Loki / Grafana 기반 관측성
- Grafana Webhook 기반 Slack 알림 연동

제한 사항 / 향후 확장:
- 고가용성(HA) Control Plane 미구성
- 네트워크 정책/보안 정책 상세화 진행 예정
- 부하 테스트 및 HPA 검증은 별도 Validation 문서에서 확장 예정

---

## 8. Related Documents

- [Architecture](Architecture)
- [Application Architecture](Application-Architecture)
- [GitOps Repository Strategy](GitOps-Repository-Strategy)
- [Ingress & Traffic Flow](Ingress-Traffic-Flow)
- [Security Notes](Security-Notes)