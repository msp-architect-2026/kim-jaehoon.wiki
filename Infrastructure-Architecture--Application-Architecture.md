# 📦 Application Architecture

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=for-the-badge&logo=grpc&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

> [!NOTE]
> 본 프로젝트는 11개의 다국어 마이크로서비스로 구성된 **Google Online Boutique**를 기반으로 하며, 각 서비스 간 통신은 고성능 **gRPC**를 사용합니다.

---

## 1. Application Architecture & Flow

사용자 트래픽이 인입되었을 때, 11개의 마이크로서비스가 서로 어떻게 협업하는지 보여주는 전체 상호작용도입니다.

> [!TIP]
> `frontend`를 제외한 모든 내부 백엔드 서비스 간 통신은 **gRPC**로 이루어져 네트워크 오버헤드를 최소화합니다.

[![Online Boutique Microservices Interaction Diagram](https://raw.githubusercontent.com/msp-architect-2026/kim-jaehoon/main/docs/images/architecture-diagram.png)](https://raw.githubusercontent.com/msp-architect-2026/kim-jaehoon/main/docs/images/architecture-diagram.png)

> 그림 1: Google Online Boutique 마이크로서비스 호출 흐름도 *(추후 직접 제작한 다이어그램으로 교체 예정)*

---

## 2. Application Tech Stack

애플리케이션 계층의 핵심 기술 사양 및 운영 모델 요약입니다.

| 항목 | 상세 내용 |
| :--- | :--- |
| **서비스 수** | 11개 Microservices (Polyglot 구조) |
| **통신 프로토콜** | ![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=for-the-badge&logo=grpc&logoColor=white) (Internal), HTTP (External to Frontend) |
| **데이터 저장소** | ![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white) (Cart Service 임시 세션 저장소) |
| **배포 방식** | ![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white) 기반 GitOps 배포 (Argo CD Sync) |

---

## 3. Microservices Directory

11개 마이크로서비스의 구현 언어와 핵심 역할 명세입니다.

| 서비스 명칭 | 개발 언어 | 주요 역할 |
| :--- | :--- | :--- |
| **frontend** | ![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white) | 사용자 HTTP 요청 처리 및 웹 UI 렌더링 (진입점) |
| **checkoutservice** | ![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white) | 결제, 배송, 이메일 알림 프로세스 오케스트레이션 |
| **cartservice** | ![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white) | Redis 연동을 통한 장바구니 아이템 저장 및 관리 |
| **productcatalog** | ![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white) | 제품 카탈로그 목록 제공 및 검색 기능 수행 |
| **currencyservice** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white) | 환율 변환 로직 처리 |
| **paymentservice** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white) | 신용카드 결제 정보 검증 및 트랜잭션 처리 (Mock) |
| **shippingservice** | ![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white) | 장바구니 기반 배송비 견적 및 배송지 처리 (Mock) |
| **emailservice** | ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) | 주문 완료 안내 이메일 발송 처리 (Mock) |
| **recommendation** | ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) | 사용자 장바구니 기반 연관 제품 추천 로직 |
| **adservice** | ![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) | 서비스 컨텍스트에 따른 텍스트 광고 제공 |
| **loadgenerator** | ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) | Locust 기반의 사용자 시나리오 부하 생성 및 테스트 |

---

## 4. Engineering Design Decisions

### 🌐 트래픽 경로 보안 및 최적화

* **Unified Entry Point:** 모든 외부 트래픽은 `Ingress-NGINX`를 거쳐 `frontend` 서비스로만 인입되도록 제한하여 보안 접점을 일원화합니다.
* **Secure Internal Comm:** 백엔드 서비스는 클러스터 외부로 노출되지 않으며, gRPC를 통해 오버헤드를 줄인 고속 내부 통신을 수행합니다.

### 🚀 GitOps 기반 운영 자동화

* **Declarative Configuration:** 모든 마이크로서비스의 상태는 Helm 차트로 선언되어 `GitOps Repository`에서 관리됩니다.
* **Automated Sync:** 코드 변경 시 GitLab CI가 트리거되고, Argo CD가 클러스터 상태를 자동으로 동기화하여 배포 일관성을 보장합니다.

### 📊 애플리케이션 관측성 (Observability)

* **Metrics & Logs:** 각 서비스의 상태 메트릭은 Prometheus가, 런타임 로그는 Loki가 실시간으로 수집합니다.
* **Centralized Dashboard:** 플랫폼 서버에 배치된 Grafana를 통해 11개 서비스의 트래픽과 에러율을 통합 모니터링합니다.

---

## 5. Design Principles (FAQ)

<details>
<summary><b>Q1. 왜 다양한 언어를 혼합(Polyglot)하여 사용했나요?</b></summary>

Google Online Boutique의 Polyglot 구조를 그대로 채택했습니다. 본 프로젝트의 목적 중 하나는 언어별 컨테이너 이미지 빌드 파이프라인의 차이와 런타임 리소스 소비 패턴의 차이를 직접 운영하며 학습하는 것입니다. Go, Python, Java, Node.js, C# 등 다양한 런타임이 동일한 클러스터에서 동작할 때 발생하는 리소스 관리 이슈를 실제로 경험하는 것 자체가 이 프로젝트의 학습 목표입니다.
</details>

<details>
<summary><b>Q2. 서비스 간 통신에 gRPC를 선택한 이유는 무엇인가요?</b></summary>

기존 HTTP/JSON 방식 대비 바이너리 기반의 gRPC는 페이로드 크기가 작고 직렬화 속도가 빨라 네트워크 리소스를 절약할 수 있기 때문입니다. 또한 프로토콜 버퍼(Protobuf)를 통해 서비스 간 인터페이스를 명확하게 정의할 수 있어 MSA 환경에 적합합니다.
</details>

---

## 🔗 Related Documents

* [🖥️ Infrastructure Architecture](Infrastructure-Architecture)
* [🌐 Ingress & Traffic Flow](Ingress-Traffic-Flow)
* [🔄 GitOps Strategy](GitOps-Repository-Strategy)
