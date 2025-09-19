# ERD 설계 문서

## 1. 핵심 설계 원칙
이 ERD는 안정적인 서비스 운영을 위해 다음과 같은 설계 원칙과 패턴을 적용함
- **분산 트랜잭션 (Choreography Saga & Outbox 패턴)**
  - **목표**: 주문, 결제, 재고 차감 등 여러 서비스에 걸친 트랜잭션의 데이터 정합성 유지
  - **구현**: 
    - `ORDER`의 상태(status)를 변경하는 트랜잭션 내에서 `OUTBOX` 테이블에 이벤트를 함께 저장
    - 이를 통해 상태 변경과 이벤트 발행이 원자적으로(atomically) 보장
- **동시성 제어 (Optimistic Lock)**
  - **목표**: 여러 사용자가 동시에 공유 자원(재고)에 접근할 때 발생하는 동시성 문제 방지
  - **구현**: 
    - `PRODUCT`와 `WALLET` 테이블에 version 컬럼 추가 
    - 데이터를 수정 시 version을 함께 검사하여 충돌 감지 및 처리
- **멱등성 보장 (Idempotency)**
  - **목표**: 네트워크 오류 등으로 인해 동일한 요청이나 이벤트가 여러 번 처리되는 것을 방지
  - **구현**:
    - `WALLET_HISTORY`, `ORDER` 등에는 idempotency_key를 두어 중복된 요청 방지
    - `PROCESSED_EVENTS` 테이블은 서비스가 동일한 이벤트를 중복 처리하지 않도록 보장

## 2. ERD 개요
### 2.1 주요 도메인
- **User(사용자)**: 고객 정보, 인증, 지갑 관리
- **Product(상품)**: 판매 상품의 정보와 재고 관리
- **Coupon(쿠폰)**: 할인 쿠폰 발급 및 사용 관리
- **Order(주문)**: 상품 주문과 결제 과정 관리
- **Event(이벤트)**: 시스템의 안정적 동작과 데이터 정합성 지원

### 2.2 핵심 관계
- `User` 1-1 `Wallet` : 각 사용자는 하나의 지갑을 가짐
- `Wallet` 1-N `Wallet History` : 거래 내역 기록
- `User` 1-N `Order` 1-N `Order Item` N:1 `Product` : 상품 주문의 흐름
- `Coupon` 1:N `User Coupon` 1:N `Order` : 쿠폰 발급 및 사용 과정 추적

## 3. ERD
```mermaid
---
config:
  theme: forest
  layout: dagre
---
erDiagram
    USER {
        uuid id PK
        varchar email
        varchar password
        varchar address
    }
    WALLET {
        uuid id PK
        uuid user_id FK
        decimal balance
        bigint version "Optimistic Lock"
        datetime created_at
        datetime updated_at
    }
    WALLET_HISTORY {
        uuid id PK
        uuid wallet_id FK
        varchar transaction_type "CHARGE, DEBIT, REFUND"
        decimal amount
        decimal balance_after
        uuid order_id FK "Nullable"
        uuid idempotency_key "UNIQUE"
        datetime created_at
    }
    COUPON {
        uuid id PK
        varchar name
        int discount_percentage
        bigint total_quantity
        bigint issued_count
        datetime valid_from
        datetime valid_to
        datetime created_at
    }
    USER_COUPON {
        uuid id PK
        uuid coupon_id FK
        uuid user_id FK
        varchar status "AVAILABLE, USED, EXPIRED"
        uuid idempotency_key "UNIQUE"
        datetime issued_at
        datetime used_at
    }
    ORDER {
        uuid id PK
        uuid user_id FK
        uuid user_coupon_id FK "Nullable"
        decimal total_amount
        decimal discount_amount
        decimal final_payment_amount
        varchar status "PENDING, PAID, CANCELLED, FAILED"
        uuid idempotency_key "UNIQUE"
        datetime created_at
    }
    ORDER_ITEM {
        uuid id PK
        uuid order_id FK
        uuid product_id FK
        int quantity
        decimal unit_price
        decimal amount
    }
    PRODUCT {
        uuid id PK
        varchar name
        decimal price
        int stock
        bigint version "Optimistic Lock"
        datetime created_at
        datetime updated_at
    }
    OUTBOX {
        uuid id PK 
        varchar aggregate_type
        uuid aggregate_id 
        varchar event_type 
        json payload 
        varchar status "UNPROCESSED, PROCESSED, FAILED"
        datetime created_at
    }
    PROCESSED_EVENTS {
        uuid event_id PK 
        varchar consumer_name 
        datetime processed_at 
    }

    USER ||--|| WALLET : "has"
    WALLET ||--o{ WALLET_HISTORY : "has"
    USER ||--o{ ORDER : "places"
    ORDER ||--o{ ORDER_ITEM : "contains"
    PRODUCT ||--o{ ORDER_ITEM : "is"
    ORDER }o--|| USER_COUPON : "uses"
    COUPON ||--o{ USER_COUPON : "is issued as"
    USER ||--o{ USER_COUPON : "owns"
```

## 4. 도메인별 엔티티 상세
### 4.1 User
- `USER`: 사용자 정보 저장 (이메일, 비밀번호, 주소)
- `WALLET`: 사용자의 잔액 관리, version으로 동시적인 입출금 요청을 안전하게 처리
- `WALLET_HISTORY`: 충전/차감/환불 내역 기록, Idempotency Key로 중복 방지
### 4.2 Product
- `PRODUCT`: 판매 상품의 정보와 재고 관리
  - 주문 시 재고 차감, 결제 실패 시 재고 복구 필요
### 4.3 Coupon
- `COUPON`: 발급 가능한 쿠폰 정의 (유효기간, 총 수량 등)
- `USER_COUPON`: 사용자가 실제로 받은 쿠폰 (상태: AVAILABLE / USED / EXPIRED)
### 4.4 Order
- `ORDER`: 주문 단위, 상태(PENDING, PAID, CANCELLED, FAILED) 관리
- `ORDER_ITEM`: 주문 내 상품 상세 (수량, 가격, 금액)
- 주문 시 결제/쿠폰/재고가 함께 동작 → Saga 패턴으로 보상 트랜잭션 처리
### 4.5 Event
- `OUTBOX`: 서비스에서 발생한 이벤트 저장
  - 상태: UNPROCESSED, PROCESSED, FAILED
- `PROCESSED_EVENTS`: 이미 처리된 이벤트 기록 (중복 방지)