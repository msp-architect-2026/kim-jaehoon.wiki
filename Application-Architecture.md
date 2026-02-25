# 📦 Application Architecture

> [!NOTE]
> 본 프로젝트는 11개의 다국어 마이크로서비스로 구성된 **Google Online Boutique**를 기반으로 하며, 각 서비스 간 통신은 고성능 **gRPC**를 사용합니다.

---

## 1. Application Tech Stack
애플리케이션 계층의 핵심 기술 사양 및 운영 모델입니다.

| 항목 | 상세 내용 |
| :--- | :--- |
| **서비스 수** | 11개 Microservices (Polyglot) |
| **통신 프로토콜** | gRPC (Internal), HTTP (External to Frontend) |
| **데이터 저장소** | Redis (Cart Service 임시 세션 저장소) |
| **배포 방식** | Helm Chart 기반 GitOps (Argo CD Sync) |

---

## 2. Microservices Directory
11개 마이크로서비스의 언어별 구현체와 주요 역할 명세입니다.

| 서비스 명칭 | 언어 | 주요 역할 |
| :--- | :---: | :--- |
| **frontend** | Go | 사용자 HTTP 요청 처리 및 웹 UI 렌더링 (진입점) |
| **checkoutservice** | Go | 결제, 배송, 이메일 알림 프로세스 오케스트레이션 |
| **cartservice** | C# | Redis 연동을 통한 장바구니 아이템 저장 및 관리 |
| **productcatalog** | Go | 제품 카탈로그 목록 제공 및 검색 기능 수행 |
| **currencyservice** | Node.js | 환율 변환 로직 처리 (최고 QPS 발생 구간) |
| **paymentservice** | Node.js | 신용카드 결제 정보 검증 및 트랜잭션 처리 (Mock) |
| **shippingservice** | Go | 장바구니 기반 배송비 견적 및 배송지 처리 (Mock) |
| **emailservice** | Python | 주문 완료 안내 이메일 발송 처리 (Mock) |
| **recommendation** | Python | 사용자 장바구니 기반 연관 제품 추천 로직 |
| **adservice** | Java | 서비스 컨텍스트에 따른 텍스트 광고 제공 |
| **loadgenerator** | Python | Locust 기반의 사용자 시나리오 부하 생성 및 테스트 |

---

## 3. (Service Interaction Flow)
> [!NOTE]
> *서비스 간 호출 관계 및 상세 다이어그램 섹션입니다. (작성 중)*
```mermaid
graph TD
    User([User]) --> |HTTP| FE[frontend]
    subgraph "Core Business Logic"
        FE --> CH[checkoutservice]
        FE --> CA[cartservice]
        FE --> PC[productcatalog]
        FE --> CU[currencyservice]
        FE --> RE[recommendation]
        FE --> AD[adservice]
    end

    subgraph "Internal Processing"
        CH --> CA
        CH --> SH[shippingservice]
        CH --> PA[paymentservice]
        CH --> EM[emailservice]
        CH --> CU
        CH --> PC
        RE --> PC
        CA --> RD[(Redis)]
    end

    LG[loadgenerator] -.-> |HTTP| FE

---

## 4. Engineering Design Decisions
시스템의 가용성과 유지보수성을 극대화하기 위한 설계 원칙입니다.

### 🌐 트래픽 경로 보안 및 최적화
* **Unified Entry Point:** 모든 외부 트래픽은 `Ingress-NGINX`를 거쳐 `frontend` 서비스로만 인입되도록 제한하여 보안 접점을 일원화합니다.
* **Secure Internal Comm:** 백엔드 서비스는 클러스터 외부로 노출되지 않으며, gRPC를 통해 오버헤드를 줄인 고속 내부 통신을 수행합니다.

### 🚀 GitOps 기반 운영 자동화
* **Declarative Configuration:** 모든 마이크로서비스의 상태는 Helm 차트로 선언되어 `GitOps Repository`에서 관리됩니다.
* **Automated Sync:** 코드 변경 시 GitLab CI가 트리거되고, Argo CD가 클러스터 상태를 자동으로 동기화하여 배포 일관성을 보장합니다.

### 📊 애플리케이션 관측성 (Observability)
* **Metrics & Logs:** 각 서비스의 상태 메트릭은 Prometheus가, 런타임 로그는 Loki가 실시간으로 수집합니다.
* **Centralized Dashboard:** 플랫폼 서버에 배치된 Grafana를 통해 11개 서비스의 가용성을 통합 모니터링합니다.

---

## 5. Design Principles (FAQ)

<details>
<summary><b>Q1. 왜 다양한 언어를 혼합(Polyglot)하여 사용했나요?</b></summary>

마이크로서비스 아키텍처의 핵심 이점인 '도메인별 최적의 도구 선택'을 실천하기 위함입니다. 예를 들어, 고성능 병렬 처리가 필요한 서비스는 **Go**, 데이터 처리가 빈번한 서비스는 **Python**을 사용하는 등 서비스 특성에 맞춰 효율을 극대화했습니다.
</details>

<details>
<summary><b>Q2. 서비스 간 통신에 gRPC를 선택한 이유는 무엇인가요?</b></summary>

기존 HTTP/JSON 방식 대비 바이너리 기반의 gRPC는 페이로드 크기가 작고 직렬화 속도가 빨라 네트워크 리소스를 절약할 수 있기 때문입니다. 또한 프로토콜 버퍼(Protobuf)를 통해 서비스 간 인터페이스를 명확하게 정의할 수 있어 MSA 환경에 적합합니다.
</details>

---

## 🔗 Related Documents
* [🖥️ Infrastructure Architecture](Infrastructure-Architecture) : 노드 사양 및 배치 전략
* [🌐 Ingress & Traffic Flow](Ingress-Traffic-Flow) : 상세 네트워크 라우팅 정책
* [🔄 GitOps Strategy](GitOps-Repository-Strategy) : 배포 파이프라인 및 브랜치 전략