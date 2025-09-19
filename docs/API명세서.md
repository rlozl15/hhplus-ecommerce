# API 명세서 (v1)
## 0. 인증
- 인증 방식: Bearer Token
- Header: Authorization: Bearer {token}
## 1. 사용자 관리 API
### 1.1 회원가입
`[POST]` `/users/register`
- Description: 신규 사용자를 등록하고 지갑을 생성
- Request
    ```json
    {
      "email": "example@example.com",
      "password": "password123",
      "address": "서울특별시 강남구"
    }
    ```
- Response
  - `201` `Created` 회원가입 성공
    ```json
    {
      "email": "example@example.com"
    }
    ```
  - `400` `Bad Request` 유효성 검사 실패
    ```json
    {
      "code": "INVALID_INPUT",
      "message": "이메일 형식이 올바르지 않습니다"
    }
    ```
  - `409` `Conflict` 이미 가입된 사용자 (이메일 중복)
    ```json
    {
      "code": "USER_ALREADY_EXISTS",
      "message": "이미 가입된 사용자입니다"
    }
    ```

---
### 1.2 로그인
`[POST]` `/users/login`
- Description: 사용자 인증 후 액세스 토큰 발급
- Request
    ```json
    {
      "email": "example@example.com",
      "password": "password123"
    }
    ```
- Response
  - `200` `OK` 로그인 성공
    ```json
    {
      "token": "Access Token",
      "expiresIn": 3600
    }
    ```

---
### 1.3 로그아웃
`[POST]` `/users/logout`
- Description: 사용자의 세션 만료
- Header: Authorization: Bearer {token}
- Response
    - `204` `No Content` 로그아웃 성공

---
### 1.4 잔액 조회
`[GET]` `/users/me/wallet`
- Description: 사용자의 지갑 잔액을 조회
- Header: Authorization: Bearer {token}
- Response 
  - `200` `OK` 조회 성공 
    ```json
    {
      "balance": "50000.00"
    }
    ```

---
### 1.5 잔액 충전
`[POST]` `/users/me/wallet`
- Description: 사용자의 지갑 잔액을 충전
- Header: 
  - Authorization: Bearer {token}
  - Idempotency-Key: {unique-key}
- Request
    ```json
    {
      "amount": "10000.00"
    }
    ```
- Response
  - `200` `OK` 충전 성공
    ```json
    {
      "transactionType": "CHARGE",
      "amount": "10000.00",
      "balanceAfter": "60000.00"
    }
    ```
  - `400` `Bad Request` 충전 금액 오류
    ```json
    {
      "code": "INVALID_AMOUNT",
      "message": "충전 금액은 양수여야 합니다"
    }
    ```

---
## 2. 상품 API
### 2.1 전체 상품 조회
`[GET]` `/products`
- Description: 전체 상품 목록을 조회
- Response
  - `200` `OK` 조회 성공
    ```json
    [
      {
        "productId": "p1a2b3c4-d5e6-f7g8-h9i0-j1k2l3m4n5o6",
        "name": "상품1",
        "price": "5000.00", 
        "stock": 20
      }
    ]
    ```

---
### 2.2 특정 상품 조회
`[GET]` `/products/{productId}`
- Description: 특정 상품을 조회
- Response
  - `200` `OK` 조회 성공
    ```json
    {
      "productId": "p1a2b3c4-d5e6-f7g8-h9i0-j1k2l3m4n5o6",
      "name": "상품1",
      "price": "5000.00", 
      "stock": 20
    }
    ```
  - `404` `Not Found`
    ```json
    {
      "code": "PRODUCT_NOT_FOUND",
      "message": "상품을 찾을 수 없습니다"
    }    
    ```
    
---
### 2.3 인기 상품 조회
`[GET]` `/products/popular`
- Description: 최근 3일간 가장 많이 팔린 상위 5개 상품 조회
- Response
  - `200` `OK` 조회 성공
    ```json
    [
      {
        "productId": "p1a2b3c4-d5e6-f7g8-h9i0-j1k2l3m4n5o6",
        "name": "상품1",
        "soldCount": 120
      }
    ]
    ```
    
---
## 3. 쿠폰 API
### 3.1 보유 쿠폰 목록 조회
`[GET]` `/users/me/coupons`
- Description: 사용자가 보유한 쿠폰 목록을 조회
- Header: Authorization: Bearer {token}
- Response
  - `200` `OK` 보유 쿠폰 조회 성공
    ```json
    [
      {
        "userCouponId": "uc1a2b3c-d4e5-f6g7-h8i9-j0k1l2m3n4o5",
        "name": "신규가입 10% 할인쿠폰",
        "discountPercentage": 10,
        "status": "AVAILABLE",
        "validTo": "2025-09-30T23:59:59Z",
        "issuedAt": "2025-09-10T05:10:00Z"
      }
    ]
    ```
   
---
### 3.2 발급 가능한 쿠폰 목록 조회
`[GET]` `/coupons`
- Description: 현재 발급 가능한 모든 쿠폰의 정보를 조회
- Response
    - `200` `OK` 발급 가능 쿠폰 조회 성공
      ```json
      [
        {
          "couponId": "c1a2b3c4-d5e6-f7g8-h9i0-j1k2l3m4n5o6",
          "name": "신규가입 10% 할인쿠폰",
          "discountPercentage": 10,
          "totalQuantity": 1000,
          "issuedCount": 450,
          "validFrom": "2025-09-01T00:00:00Z",
          "validTo": "2025-09-30T23:59:59Z"
        }
      ]
      ```

---
### 3.3 선착순 쿠폰 발급
`[POST]` `/coupons/{couponId}/issue`
- Description: 선착순 쿠폰을 발급 받는다.
- Header: 
  - Authorization: Bearer {token}
  - Idempotency-Key: {unique-key}
- Response
  - `201` `Created` 쿠폰 발급 성공
    ```json
    {
      "userCouponId": "uc1a2b3c-d4e5-f6g7-h8i9-j0k1l2m3n4o5",
      "name": "신규가입 10% 할인쿠폰",
      "status": "AVAILABLE",
      "issuedAt": "2025-09-10T05:10:00Z"
    }
    ```
  - `409` `Conflict` 이미 발급받은 쿠폰
    ```json
    {
      "code": "COUPON_ALREADY_ISSUED",
      "message": "이미 발급받은 쿠폰이 있습니다"
    }
    ```
  - `409` `Conflict` 쿠폰 소진
    ```json
    {
      "code": "COUPON_SOLD_OUT",
      "message": "쿠폰이 모두 소진되었습니다"
    }
    ```

---
## 4. 주문 API
### 4.1 상품 주문
`[POST]` `/orders`
- Description: 상품을 주문하고 결제를 요청
- Header: 
  - Authorization: Bearer {token}
  - Idempotency-Key: {unique-key}
- Request
    ```json
    {
      "items": [
        {"productId": "p1a2b3c4-d5e6-f7g8-h9i0-j1k2l3m4n5o6", "quantity": 2}
      ],
      "userCouponId": "uc1a2b3c-d4e5-f6g7-h8i9-j0k1l2m3n4o5"
    }
    ```
- Response
  - `201` `Created` 주문 성공
    ```json
    {
      "orderId": "o1a2b3c4-d5e6-f7g8-h9i0-j1k2l3m4n5o6",
      "status": "PAID",
      "totalAmount": "10000.00",
      "discountAmount": "1000.00",
      "finalPaymentAmount": "9000.00"
    }
    ```
  - `402` `Payment Required` 잔액 부족
    ```json
    {
      "code": "INSUFFICIENT_BALANCE",
      "message": "잔액이 부족합니다"
    }
    ```
  - `404` `Not Found` 상품 없음
    ```json
    {
      "code": "PRODUCT_NOT_FOUND",
      "message": "상품이 존재하지 않습니다"
    }
    ```
  - `409` `Conflict` 재고 부족
    ```json
    {
      "code": "OUT_OF_STOCK",
      "message": "상품 재고가 부족합니다"
    }
    ```
## 공통 에러
- `401` `Unauthorized`
    ```json
    {
      "code": "Unauthorized",
      "message": "인증 실패 또는 토큰 만료"
    }
    ```
- `500` `Internal Server Error`
    ```json
    {
      "code": "Internal Server Error",
      "message": "서버 오류"
    }
    ```