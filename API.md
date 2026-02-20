# API 명세서
# API Specification

본 프로젝트는 마이크로서비스 간 통신(gRPC/REST)을 사용합니다. 아래는 Frontend와 통신하는 핵심 서비스들의 주요 API 명세입니다.

| 호출 주체 | 대상 서비스 | 엔드포인트 / 메서드 | 기능 설명 |
|---|---|---|---|
| `Frontend` | `ProductCatalog` | `GET /ListProducts` | 전체 상품 목록을 가져옵니다. |
| `Frontend` | `ProductCatalog` | `GET /GetProduct` | 특정 상품의 상세 정보를 가져옵니다. |
| `Frontend` | `Cart` | `POST /AddItem` | 장바구니에 새로운 상품을 추가합니다. |
| `Frontend` | `Checkout` | `POST /PlaceOrder` | 배송 정보와 함께 결제를 진행하고 주문을 생성합니다. |