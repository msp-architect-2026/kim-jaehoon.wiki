# 🖥️ User Interface (UI) & User Flows

**목적:** Online Boutique 기반 애플리케이션의 사용자 화면 구조와 주요 사용자 흐름(User Flow)을 정의하고, 프론트엔드 관점에서 운영/검증 포인트를 문서화합니다.

---

## 1. Summary

- **대상:** 사용자 웹 UI (Frontend)
- **범위:** 화면 구성, 주요 사용자 흐름, UI-백엔드 연계 포인트, 운영 관점 검증 항목
- **비범위:** 상세 디자인 시스템(Figma/스타일가이드) 및 픽셀 단위 UI 명세
- **관련 문서:**
  - [Architecture Index](ArchitectureIndex)
  - [Application Architecture](Application-Architecture)
  - [API Specification](API-Specification)
  - [Operations Runbook](Operations-Runbook)
  - [Troubleshooting Log](Troubleshooting-Log)

---

## 2. UI Design Goals

### 2-1) Functional Demo Clarity
- 마이크로서비스 데모 목적에 맞게 핵심 사용자 시나리오가 명확히 동작해야 함
- 상품 탐색 → 장바구니 → 결제까지 흐름이 끊기지 않아야 함

### 2-2) Operational Verifiability
- UI 이상 징후가 발생했을 때 어떤 백엔드 서비스 문제인지 추적 가능해야 함
- 프론트엔드 오류와 인그레스/백엔드 오류를 구분할 수 있어야 함

### 2-3) Stable Deployment Validation
- 배포 후 UI 접속/핵심 플로우 테스트가 빠르게 가능해야 함
- GitOps 배포 검증 시 UI가 최종 사용자 관점의 확인 지점이 됨

---

## 3. UI Scope & Screens

> 💡 **참고:** 실제 구현 화면 기준으로 아래 목록을 수정/추가하면 됩니다.

### 3-1) Main / Home
- 상품 목록 진입 화면
- 카테고리/추천/대표 상품 표시 (구성에 따라)
- 상품 상세 또는 장바구니 이동 진입점 제공

### 3-2) Product List / Catalog
- 상품 리스트 조회
- 가격/통화 표시
- 상품 선택 → 상세 또는 장바구니 추가

### 3-3) Product Detail (구성 시)
- 상품 상세 정보 표시
- 수량 선택
- 장바구니 추가 액션

### 3-4) Cart
- 장바구니 항목 조회
- 수량/항목 변경 (구현 범위에 따라)
- 결제 단계 이동

### 3-5) Checkout
- 배송 정보 입력
- 결제 정보 입력
- 주문 요청 전송

### 3-6) Order Confirmation
- 주문 결과 표시
- 주문 번호/상태 확인
- 실패 시 오류 메시지 표시

---

## 4. Primary User Flows

### 4-1) Flow A: Browse → Add to Cart
1. 사용자가 메인/상품 목록 화면 접속
2. 상품 선택
3. `Add to Cart` 클릭
4. 장바구니 반영 결과 확인

* **연계 서비스 (예시):** Frontend, Product Catalog, Cart, Currency (가격 변환 사용 시)
* **운영 체크 포인트:**
  - 상품 목록은 뜨는데 장바구니 추가가 실패하면 `Cart Service` 우선 확인
  - 가격/통화 표시 이상 시 `Currency Service` 또는 Frontend 렌더링 확인

### 4-2) Flow B: Cart → Checkout → Order Complete
1. 장바구니 화면 진입
2. 배송 정보 입력
3. 결제 정보 입력
4. `Place Order` 클릭
5. 주문 성공/실패 결과 표시

* **연계 서비스 (예시):** Frontend, Cart, Checkout, Payment, Shipping, Email (구성 시)
* **운영 체크 포인트:**
  - 결제 단계 실패 시 `Checkout Service` 및 하위 의존 서비스 로그 확인
  - 주문 성공 후 화면 미표시 시 Frontend 로그/응답 처리 확인

### 4-3) Flow C: Error / Failure Handling
1. 사용자 요청 중 내부 서비스 실패 발생
2. Frontend에서 오류 페이지/오류 메시지 표시
3. 운영자는 Ingress → Frontend → Backend 순서로 원인 확인

* **운영 체크 포인트:**
  - UI 에러 메시지는 간단히, 상세 원인은 서버 로그에서 확인
  - 민감정보(결제정보/토큰)는 화면 및 로그에 노출 엄격히 금지

---

## 5. Screen-to-Service Mapping

| UI 화면/기능 | 주요 호출 대상 서비스 | 장애 시 체감 증상 |
| --- | --- | --- |
| **Home / Product List** | Frontend, Product, Currency, Recommendation | 상품 목록 미표시, 가격 이상 |
| **Add to Cart** | Frontend, Cart | 장바구니 추가 실패 |
| **Cart View** | Frontend, Cart | 장바구니 비정상/빈 화면 |
| **Checkout** | Frontend, Checkout, Payment, Shipping | 결제/주문 실패 |
| **Confirmation** | Frontend, Checkout/Order Result | 주문 완료 화면 미표시 |

> 💡 **참고:** 위 표는 프로젝트 구현 범위에 맞게 실제 서비스명으로 업데이트하세요.

---

## 6. UI State & Error Handling Guidelines

### 6-1) Loading State
- API 응답 대기 중 로딩 표시
- 너무 긴 대기 시간은 타임아웃/재시도 UX 고려

### 6-2) Empty State
- 장바구니 비어 있음
- 상품 없음/추천 없음
- 검색 결과 없음 (검색 기능 있을 경우)

### 6-3) Error State
- **사용자용 메시지:** 이해 가능한 짧은 문장 (예: `주문 처리 중 문제가 발생했습니다. 잠시 후 다시 시도해주세요.`)
- **운영용 원인:** 서버 로그/메트릭/trace에서 실제 에러 코드 및 의존 서비스 실패 원인 기록

### 6-4) Validation State
- 필수 입력값 미입력 또는 잘못된 형식 (이메일, 우편번호 등)
- 서버 검증 실패 시 필드 수준 메시지 표시 (가능하면)

---

## 7. UI Observability & Operations

### 7-1) Deployment Verification (UI 기준)
배포 후 최소 확인 항목:
- [ ] 메인 화면 접속 가능
- [ ] 상품 목록 표시 정상
- [ ] 장바구니 추가 가능
- [ ] 체크아웃 진입 가능
- [ ] 주문 성공/실패 응답 확인 가능

### 7-2) Runtime Checks
```bash
kubectl -n boutique get pods
kubectl -n boutique get svc,ingress
kubectl -n boutique logs deploy/frontend --tail=100
kubectl -n ingress-nginx get svc
```

### 7-3) 장애 시 확인 순서 (UI 관점)
1. Ingress 접근 가능 여부 확인
2. Frontend Pod 상태/로그 확인
3. 호출 대상 Backend 서비스 상태 확인
4. 최근 Argo CD sync/배포 변경 내역 확인
5. Troubleshooting Log에 기록

---

## 8. UX / UI Notes (프로젝트 문서용)

### 8-1) Demo Readiness
- 강의/발표용 데모 시 핵심 플로우 1~2개를 기준 시나리오로 고정
- 실패 시 대체 시나리오(예: 상품 조회까지만) 준비

### 8-2) Documentation Assets (추가 예정)
- 화면 캡처
- 주요 흐름 다이어그램
- 에러 화면 예시
- 배포 전/후 비교 캡처

### 8-3) Accessibility / Readability (선택)
- 버튼/텍스트 가독성 유지
- 오류 메시지 시각적 구분
- 입력 필드 라벨 명확화

---

## 9. Validation Checklist

### 9-1) Functional
- [ ] 홈 화면 진입 확인
- [ ] 상품 조회 확인
- [ ] 장바구니 추가 확인
- [ ] 체크아웃 요청 확인
- [ ] 결과 화면 표시 확인

### 9-2) Integration
- [ ] Frontend ↔ Backend 호출 정상 여부
- [ ] 오류 시 사용자 메시지 정상 표시 여부
- [ ] 로그에서 원인 추적 가능 여부

### 9-3) Operations
- [ ] 배포 후 UI smoke test 절차 문서화 완료
- [ ] UI 장애 대응 절차가 Runbook과 연결됨
- [ ] 주요 장애 사례를 Troubleshooting Log에 기록 중

---

## 10. TODO (프로젝트 맞춤화)
- [ ] 실제 UI 화면 캡처 추가
- [ ] 사용자 흐름 다이어그램 추가 (Browse / Checkout)
- [ ] 실제 서비스명 기준 Screen-to-Service Mapping 보정
- [ ] 에러 메시지 정책 표준화
- [ ] 데모 시나리오(발표용) 별도 섹션 추가

---

## 11. References
* [Application Architecture](Application-Architecture)
* [API Specification](API-Specification)
* [Infrastructure Architecture](Infrastructure-Architecture)
* [Operations Runbook](Operations-Runbook)
* [Troubleshooting Log](Troubleshooting-Log)

> **Status:** Draft  
> **Last Updated:** 2026-02-21  
> **Owner:** MSP Architect 2026