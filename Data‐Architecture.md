# ERD (데이터베이스 구조)
# Data Architecture (ERD)

본 프로젝트는 단일 관계형 DB(RDBMS)를 사용하지 않고, 각 마이크로서비스의 특성에 맞는 **독립적인 데이터 저장소**를 사용합니다.

## 서비스별 데이터 저장소
| 서비스명 | 데이터 저장소 타입 | 관리하는 주요 데이터 |
|---|---|---|
| **Cart Service** | `Redis` (In-memory) | 사용자 세션별 장바구니에 담긴 상품 목록 |
| **ProductCatalog** | `JSON File` (Read-only) | 상품 ID, 이름, 설명, 가격, 이미지 URL |
| **CurrencyService** | `JSON File` | 국가별 환율 변환 데이터 |

## 핵심 논리적 데이터 관계도
```mermaid
erDiagram
    USER ||--o{ CART : "has"
    CART ||--|{ CART_ITEM : "contains"
    CART_ITEM }|--|| PRODUCT : "references"

    CART {
        string user_id
    }
    CART_ITEM {
        string product_id
        int quantity
    }
    PRODUCT {
        string id
        string name
        float price
    }