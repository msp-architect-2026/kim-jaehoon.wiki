# 💾 Data Architecture (ERD / Data Model)

**목적:** Online Boutique 기반 애플리케이션의 데이터 저장/캐시 구조와 서비스별 데이터 책임(Ownership), 주요 데이터 흐름, 운영 관점의 검증 포인트를 정의합니다.

---

## 1. Summary

- **대상:** 애플리케이션 데이터 모델(서비스별 저장/캐시), 세션/장바구니/주문 관련 데이터 흐름
- **범위:** 데이터 책임 분리, 논리 데이터 모델, 저장소/캐시 사용 패턴, 운영 체크 포인트
- **비범위:** 프로덕션급 DB 샤딩/복제/백업 자동화 상세 설계
- **관련 문서:**
  - [Architecture Index](ArchitectureIndex)
  - [Application Architecture](Application-Architecture)
  - [API Specification](API-Specification)
  - [Infrastructure Architecture](Infrastructure-Architecture)
  - [Operations Runbook](Operations-Runbook)
  - [Troubleshooting Log](Troubleshooting-Log)

---

## 2. Data Design Principles

### 2-1) Service Ownership
- 데이터는 **서비스 단위로 소유권을 분리**합니다.
- 한 서비스의 내부 저장 구조를 다른 서비스가 직접 참조하지 않습니다.
- 서비스 간 데이터 연계는 API(gRPC/HTTP)로만 수행합니다.

### 2-2) Loose Coupling
- 공통 DB를 직접 공유하기보다, 서비스별 책임 데이터로 분리합니다.
- 장애/변경 영향 범위를 줄이고 배포 독립성을 확보합니다.

### 2-3) Operational Traceability
- 데이터 오류 발생 시 어느 서비스의 데이터 계층 문제인지 추적 가능해야 합니다.
- 로그/메트릭/이벤트를 통해 저장소 연결 실패, 타임아웃, 스키마 불일치 등을 식별할 수 있어야 합니다.

---

## 3. Data Scope (프로젝트 기준)

> 💡 **참고:** Online Boutique는 서비스별로 데이터 책임이 분산된 MSA 데모입니다. 아래는 프로젝트 문서화용 논리 모델이며, 실제 구현 범위에 맞게 조정하세요.

### 3-1) 주요 데이터 도메인
- **Product Data:** 상품 정보, 가격, 설명, 카테고리
- **Cart Data:** 사용자 장바구니 상태, 항목, 수량
- **Order / Checkout Data:** 주문 요청/처리 결과, 주문 상태
- **Payment / Shipping Data:** 결제 처리 결과, 배송 처리/추적 정보
- **Recommendation / Ad Data (구성 시):** 추천 결과/광고 노출 관련 데이터(서비스별 관리)
- **Session / Cache:** 세션, 임시 상태, 캐시 데이터

---

## 4. Logical Data Model (개념 ERD)

> 💡 **참고:** 실제 DB 종류와 무관하게 “논리 관계”를 먼저 정의합니다.

### 4-1) Core Entities (개념)
* **UserSession**
  - `sessionId`
  - `userId` (익명 사용자면 세션 기준)
  - `createdAt`, `updatedAt`
* **Cart**
  - `cartId`
  - `userId` or `sessionId`
  - `status` (ACTIVE / CHECKED_OUT)
  - `updatedAt`
* **CartItem**
  - `cartId`, `productId`, `quantity`, `unitPrice`, `currencyCode`
* **Product**
  - `productId`, `name`, `description`, `price`, `currencyCode`, `category`
* **Order**
  - `orderId`, `userId` or `sessionId`, `orderStatus`, `totalAmount`, `currencyCode`, `createdAt`
* **OrderItem**
  - `orderId`, `productId`, `quantity`, `unitPrice`
* **PaymentTransaction**
  - `paymentId`, `orderId`, `status`, `approvedAt` (또는 실패 사유)
* **Shipment**
  - `shipmentId`, `orderId`, `status`, `trackingId`

---

## 5. Service-to-Data Ownership Map

| 서비스 | 소유 데이터 (예시) | 저장 특성 | 비고 |
| --- | --- | --- | --- |
| **Frontend** | (직접 영구 저장 없음) | Stateless 권장 | 백엔드 API 조합 |
| **Product Catalog Service** | Product | 읽기 중심 | 정적/샘플 데이터 가능 |
| **Cart Service** | Cart, CartItem, Session 상태 | 읽기/쓰기 빈번 | Redis 사용 가능 |
| **Checkout Service** | Order, OrderItem (논리적) | 트랜잭션성 | 하위 서비스 오케스트레이션 |
| **Payment Service** | PaymentTransaction | 민감정보 주의 | 실제 카드정보 저장 금지 |
| **Shipping Service** | Shipment | 상태 전이 | trackingId 관리 |
| **Currency Service** | 환율/통화 정보(캐시) | 읽기 중심 | 캐시성 데이터 |
| **Recommendation Service** | 추천 결과(캐시/임시) | 읽기 중심 | 구현 범위 따라 다름 |

> 💡 **참고:** 실제 구현에서 저장소가 없거나 외부 의존만 있는 서비스는 “직접 저장 없음”으로 명시해도 됩니다.

---

## 6. Storage Pattern (프로젝트 관점)

### 6-1) Stateless + Backing Service
- 대부분 애플리케이션 컨테이너는 **Stateless**로 운영
- 상태는 별도 저장소/캐시(예: Redis) 또는 서비스 내부 메모리/샘플 데이터에서 관리

### 6-2) Cache-First (Cart/Session 중심)
- 장바구니/세션은 빠른 응답을 위해 캐시형 저장소 사용 가능
- 데이터 유실 허용 범위(데모 환경 기준) 명시 필요

### 6-3) Derived Data / Transient Data
- 추천 결과, 광고 결과 등은 재계산 가능한 임시 데이터로 취급 가능
- 영구 저장 필요 여부를 서비스별로 명시

---

## 7. Data Flow (주요 시나리오)

### 7-1) Flow A: 상품 조회
1. Frontend가 Product Catalog Service 호출
2. Product 데이터 조회
3. Currency 서비스(필요 시)로 가격 포맷/환율 정보 반영
4. UI 렌더링
* **운영 포인트:** 상품 조회 실패 시 Product/Currency 서비스 로그 확인. 데이터 자체 문제인지 API 통신 문제인지 분리 확인.

### 7-2) Flow B: 장바구니 추가
1. Frontend → Cart Service 요청
2. Cart Service가 `Cart` / `CartItem` 상태 업데이트
3. 응답 반환 후 UI 갱신
* **운영 포인트:** `Cart Service` 저장소 연결 실패 시 Add-to-Cart 장애 발생. `quantity`, `productId` 검증 실패를 오류 코드로 식별 가능해야 함.

### 7-3) Flow C: 주문/결제
1. Frontend → Checkout Service 요청
2. Checkout Service가 Cart 상태 조회
3. Payment / Shipping 서비스 호출
4. Order 결과 생성 및 응답
5. UI에서 주문 완료 화면 표시
* **운영 포인트:** 다중 서비스 의존으로 장애 전파 가능성 높음. 결제 성공/배송 실패 같은 부분 실패 시 상태 기록 정책 필요. 주문 처리 로그에 `orderId` 단위 추적 가능해야 함.

---

## 8. Data Validation Rules (초안)

### 8-1) Cart / CartItem
- `quantity >= 1`
- `productId` 유효성 확인
- `cartId` 또는 `sessionId` 필수

### 8-2) Order
- 주문 생성 시 최소 1개 이상의 `OrderItem`
- `totalAmount`는 서버 측 계산 기준으로 검증
- 클라이언트 전달 값 그대로 신뢰하지 않음

### 8-3) Payment / Shipping
- 민감정보 마스킹 처리
- 실패 사유는 내부 로그에 남기되, 사용자 노출 메시지는 단순화
- 재시도 정책/중복 처리 정책 문서화 필요

---

## 9. Data Security Considerations

### 9-1) Sensitive Data Handling
- 카드번호/CVV 전체값 저장 금지
- 토큰/비밀번호/시크릿 문서 기록 금지
- 샘플 값은 반드시 마스킹 (`****`) 처리

### 9-2) Secret Separation
- 애플리케이션 설정과 시크릿 분리
- `ConfigMap` / `Secret` 역할 구분
- Git 저장소에 민감값 커밋 금지

### 9-3) Data Access Scope
- 서비스 간 직접 DB 접근 금지 (원칙)
- 내부 API 통해서만 접근
- 향후 NetworkPolicy 적용 시 데이터 계층 통신 범위도 검토

---

## 10. Operational Considerations

### 10-1) 장애 유형 (데이터 관점)
- 저장소 연결 실패 (예: Redis 연결 오류)
- 데이터 검증 실패 (잘못된 입력)
- 타임아웃/의존 서비스 응답 지연
- 데이터 불일치 (Cart ↔ Checkout 상태 불일치)

### 10-2) 확인 명령어 (예시)
```bash
kubectl -n boutique get pods
kubectl -n boutique logs deploy/frontend --tail=100
kubectl -n boutique logs deploy/cartservice --tail=100
kubectl -n boutique logs deploy/checkoutservice --tail=100
```

### 10-3) 트러블슈팅 기록 원칙
- **증상:** 무엇이 안 됐는지
- **원인:** 저장소/검증/연계 실패
- **해결:** 설정/코드/배포 수정
- **검증:** 명령어/캡처
- **재발 방지:** 문서/체크리스트 반영

---

## 11. ERD / Diagram Section (작성 예정)

### 11-1) Logical ERD (추가 예정)
- [ ] Cart / CartItem / Product / Order 관계도
- [ ] 서비스-데이터 소유권 다이어그램

### 11-2) Data Flow Diagram (추가 예정)
- [ ] Browse Flow
- [ ] Add to Cart Flow
- [ ] Checkout Flow

> 💡 **참고:** 현재는 텍스트 기반 논리 모델로 문서화하고, 이후 다이어그램을 추가합니다.

---

## 12. Validation Checklist

### 12-1) Data Model Validation
- [ ] 서비스별 데이터 소유권 정의 완료
- [ ] 공용 DB 직접 접근 없음 (원칙 기준)
- [ ] 필수 검증 규칙 문서화

### 12-2) Runtime Validation
- [ ] 장바구니 추가/조회 정상
- [ ] 체크아웃/주문 생성 정상
- [ ] 데이터 오류 시 로그에서 원인 추적 가능

### 12-3) Documentation Validation
- [ ] 실제 구현 기준 서비스명 반영
- [ ] 샘플 요청/응답과 API 문서 일치
- [ ] 민감정보 마스킹 확인

---

## 13. TODO (프로젝트 맞춤화)
- [ ] 실제 저장소(예: Redis) 구성 상세 반영
- [ ] 서비스별 데이터 구조를 실제 코드 기준으로 업데이트
- [ ] 주문/결제 상태 전이(State Transition) 표 추가
- [ ] ERD 이미지/다이어그램 첨부
- [ ] 데이터 장애 사례를 Troubleshooting Log에 연결

---

## 14. References
* [Application Architecture](Application-Architecture)
* [API Specification](API-Specification)
* [User Interface](User-Interface)
* [Infrastructure Architecture](Infrastructure-Architecture)
* [Operations Runbook](Operations-Runbook)
* [Troubleshooting Log](Troubleshooting-Log)

> **Status:** Draft  
> **Last Updated:** 2026-02-21  
> **Owner:** MSP Architect 2026