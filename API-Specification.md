# 🔌 API Specification

**목적:** 애플리케이션(Online Boutique 기반)에서 사용하는 서비스 간 API(HTTP/gRPC) 인터페이스를 문서화하고, 변경 시 영향 범위를 추적할 수 있도록 표준 형식으로 관리합니다.

---

## 1. Summary

- **대상:** Frontend ↔ Backend 서비스, 서비스 간 내부 API
- **범위:** 엔드포인트/메서드, 요청/응답 구조, 에러 처리, 운영 체크 포인트
- **비범위:** 외부 공개 API 게이트웨이 정책(추후 확장)
- **관련 문서:**
  - [Architecture Index](ArchitectureIndex)
  - [Application Architecture](Application-Architecture)
  - [Infrastructure Architecture](Infrastructure-Architecture)
  - [Operations Runbook](Operations-Runbook)
  - [Troubleshooting Log](Troubleshooting-Log)

---

## 2. API Design Principles

### 2-1) Contract First
- 서비스 간 통신 규격을 먼저 정의하고 구현합니다.
- 요청/응답 필드 변경 시 하위 호환성(backward compatibility)을 고려합니다.

### 2-2) Explicit Error Handling
- 오류는 애매한 메시지 대신 **의미 있는 코드/사유**를 남깁니다.
- 운영 시 로그에서 원인 추적 가능해야 합니다.

### 2-3) Observability-Friendly
- 요청 실패 지점이 로그/메트릭에서 식별 가능해야 합니다.
- 타임아웃/의존 서비스 오류를 구분해서 기록합니다.

---

## 3. Service API Map (개요)

> 💡 **참고:** 아래는 문서 구조 예시입니다. 실제 구현 범위에 맞춰 서비스명을 수정하세요.

### 3-1) Frontend
- **역할:** 사용자 요청 진입점 / 내부 서비스 호출 오케스트레이션
- **외부 진입:** Ingress → Frontend
- **내부 호출 대상:** Product / Cart / Checkout / Currency / Recommendation 등

### 3-2) Domain Services (예시)
- Product Catalog Service
- Cart Service
- Checkout Service
- Currency Service
- Recommendation Service
- Shipping Service
- Payment Service
- Email Service (구성에 따라)
- Ad Service (구성에 따라)

---

## 4. Protocol & Conventions

### 4-1) Transport
- **외부 진입:** HTTP (Ingress → Frontend)
- **내부 통신:** gRPC 또는 HTTP (구현 기준에 맞춰 명시)

### 4-2) Naming Convention
- 엔드포인트/메서드 이름은 동사+대상 기준으로 일관성 유지
- **예시:**
  - HTTP: `GET /products`, `POST /cart/items`
  - gRPC: `ListProducts`, `GetCart`, `PlaceOrder`

### 4-3) Versioning
- 초기 단계에서는 `v1` 기준으로 문서화
- Breaking Change 발생 시 버전 분리 고려 (`/v2` 또는 proto package version)

### 4-4) Timeouts / Retries
- 서비스 간 호출 시 타임아웃 설정 필수
- 재시도(retry)는 idempotent 요청에만 제한적으로 적용
- 결제/주문 계열은 중복 처리 방지 고려

---

## 5. API Catalog (HTTP 서비스별 명세)

> 💡 **작성 가이드:** 아래 템플릿을 서비스별로 반복해서 작성합니다. 우선 핵심 서비스(Frontend, Cart, Checkout)부터 채우는 것을 권장합니다.

### 5-A. Frontend API (External Entry)
* **Endpoint:** `GET /`
* **Description:** 사용자 메인 화면 렌더링 (초기 진입)
* **Request:**
  * Headers: `Host`, `X-Forwarded-For` (필요 시)
  * Query Params: 없음
* **Response:**
  * `200 OK`: HTML 응답 또는 Frontend 렌더링 결과
  * `5xx`: 내부 서비스 호출 실패 시 오류 페이지/응답
* **Dependencies:** Product, Currency, Recommendation 등 내부 서비스
* **Operational Notes:** 외부 사용자 영향이 가장 큰 엔드포인트. Ingress 5xx 증가 시 최우선 확인 대상.

### 5-B. Cart Service API (예시)
* **Endpoint:** `POST /cart/items`
* **Description:** 장바구니에 상품 추가
* **Request:**
  * Headers: `Content-Type: application/json`
  * Body:
    ```json
    {
      "userId": "user-001",
      "productId": "SKU-123",
      "quantity": 1
    }
    ```
* **Response:**
  * `200 OK`:
    ```json
    {
      "success": true,
      "cartId": "cart-001"
    }
    ```
  * `400 Bad Request`: 필수 필드 누락/형식 오류
  * `500 Internal Server Error`: 저장소/의존 서비스 오류
* **Validation Rules:** `quantity >= 1`, `productId` 필수, `userId` 식별 가능해야 함
* **Operational Notes:** Cart 장애는 Checkout 전 단계 전체에 영향. 오류 시 kubectl logs와 앱 로그를 함께 확인.

### 5-C. Checkout Service API (예시)
* **Endpoint:** `POST /checkout`
* **Description:** 주문/결제 처리 실행
* **Request:**
  * Headers: `Content-Type: application/json`
  * Body:
    ```json
    {
      "userId": "user-001",
      "email": "user@example.com",
      "address": {
        "street": "Sample St",
        "city": "Seoul",
        "zipCode": "00000",
        "country": "KR"
      },
      "payment": {
        "cardNumber": "****",
        "cvv": "***",
        "expMonth": 12,
        "expYear": 2030
      }
    }
    ```
* **Response:**
  * `200 OK`:
    ```json
    {
      "orderId": "order-20260001",
      "status": "CONFIRMED"
    }
    ```
  * `400 Bad Request`: 요청값 검증 실패
  * `409 Conflict`: 중복 요청/처리 충돌
  * `500 Internal Server Error`: 결제/배송/이메일 연동 실패
* **Dependencies:** Payment, Shipping, Email, Cart Service
* **Operational Notes:** 다중 의존 서비스 호출 구간이라 장애 전파 가능성 높음. 타임아웃/재시도 정책 문서화 필요.

---

## 6. gRPC API Template (내부 서비스용)

> 💡 **작성 가이드:** 내부 서비스가 gRPC라면 아래 형식으로 정리하세요.

### 6-A. CheckoutService
* **Proto Package:** `checkout.v1`
* **RPC Method:** `PlaceOrder`
* **Description:** 주문 생성 및 결제 처리
* **Request Message:**
  ```protobuf
  message PlaceOrderRequest {
    string user_id = 1;
    string currency_code = 2;
    repeated CartItem items = 3;
  }
  ```
* **Response Message:**
  ```protobuf
  message PlaceOrderResponse {
    string order_id = 1;
    string tracking_id = 2;
  }
  ```
* **Error Semantics:** `INVALID_ARGUMENT`, `FAILED_PRECONDITION`, `UNAVAILABLE`, `DEADLINE_EXCEEDED`
* **Operational Notes:** gRPC 상태코드와 애플리케이션 오류 로그를 함께 확인. 타임아웃 초과 시 호출 체인 추적.

---

## 7. Error Model

### 7-1) HTTP Error Format (권장 예시)
```json
{
  "error": {
    "code": "CART_ITEM_INVALID",
    "message": "quantity must be greater than 0",
    "traceId": "trace-abc123"
  }
}
```

### 7-2) Error Handling Rules
- 사용자 노출 메시지와 내부 로그 메시지 분리
- 민감정보(토큰/카드 전체번호 등) 로그 출력 엄격히 금지
- `traceId` 또는 요청 식별자 포함 권장

---

## 8. Security Considerations

### 8-1) Sensitive Data
- 결제 정보/토큰/시크릿은 로그에 평문 저장 금지
- 샘플 데이터는 마스킹 처리 (`****`)

### 8-2) Internal Service Trust
- 내부 서비스 통신은 클러스터 네트워크 기준으로 제한
- 향후 NetworkPolicy / mTLS 확장 검토

### 8-3) Input Validation
- 모든 입력값 서버 측 검증 (타입/범위/필수값 체크)
- 예상치 못한 필드는 무시 또는 거부 정책 정의

---

## 9. Operational Validation

### 9-1) API Health Check (예시)
```bash
kubectl -n boutique get pods
kubectl -n boutique get svc
kubectl -n boutique logs deploy/frontend --tail=100
```

### 9-2) Ingress / Frontend 확인
```bash
kubectl -n ingress-nginx get svc
kubectl -n boutique get ingress
```

### 9-3) 장애 시 확인 순서
1. Ingress 응답 여부 확인
2. Frontend Pod/로그 확인
3. 대상 Backend 서비스 Pod/로그 확인
4. 최근 배포/Argo Sync 변경 내역 확인
5. Troubleshooting Log에 기록

---

## 10. Change Management

### 10-1) 변경 시 체크리스트
- [ ] 요청/응답 스키마 변경 여부 확인
- [ ] 하위 호환성 영향 검토
- [ ] 관련 서비스/Frontend 영향 범위 확인
- [ ] CI 테스트/배포 검증 완료
- [ ] 문서(API 페이지) 업데이트 반영

### 10-2) Breaking Change 정책 (초안)
- 사전 문서화 필수
- 관련 서비스 동시 배포 필요 여부 명시
- 롤백 전략 준비

---

## 11. TODO (프로젝트 맞춤화)
- [ ] 실제 서비스 목록 확정 후 API Catalog 상세화
- [ ] HTTP vs gRPC 사용 구간 명확히 문서화
- [ ] 요청/응답 샘플을 실제 구현 기준으로 업데이트
- [ ] 에러 코드 표준표 작성 (Error Code Matrix)
- [ ] proto 파일/Swagger 링크 추가 (해당 시)

---

## 12. References
* [Application Architecture](Application-Architecture)
* [Infrastructure Architecture](Infrastructure-Architecture)
* [Operations Runbook](Operations-Runbook)
* [Troubleshooting Log](Troubleshooting-Log)
* [Data Architecture](Data-Architecture)
* [User Interface](User-Interface)

> **Status:** Draft  
> **Last Updated:** 2026-02-21  
> **Owner:** MSP Architect 2026