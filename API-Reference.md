<p align="left">
  <a href="https://github.com/Nivedreddy6/Atm">
    <img src="https://img.shields.io/badge/🔙_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white" alt="Back to Repository" />
  </a>
  <a href="https://github.com/Nivedreddy6/Atm">
    <img src="https://img.shields.io/badge/▲_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Live App" />
  </a>
</p>

# 📡 REST API Reference

The ATM API provides endpoints for authentication, transactions, account queries, and administrative controls.

---

## 🔐 Authentication & Session Endpoints

### 1. Insert Card
- **Endpoint**: `POST /api/auth/insert-card`
- **Description**: Validates that a 16-digit card exists and is active.
- **Request Body**:
```json
{
  "card_number": "1234567890123456"
}
```
- **Response (`200 OK`)**:
```json
{
  "status": "VALID",
  "holder_name": "Alice Smith",
  "card_number": "1234567890123456",
  "pin_hint": "1234",
  "card_theme": null
}
```

### 2. Verify PIN
- **Endpoint**: `POST /api/auth/verify-pin`
- **Description**: Verifies the PIN. On success, returns an ephemeral Bearer token. On 3 consecutive failures, the card is locked.
- **Request Body**:
```json
{
  "card_number": "1234567890123456",
  "pin": "1234"
}
```
- **Response (`200 OK`)**:
```json
{
  "status": "AUTHENTICATED",
  "token": "a1b2c3d4e5f6...session_token",
  "holder_name": "Alice Smith",
  "account_number": "ACC-774921"
}
```

### 3. Eject Card / Terminate Session
- **Endpoint**: `POST /api/auth/eject-card`
- **Headers**: `Authorization: Bearer <session_token>`
- **Response (`200 OK`)**:
```json
{
  "status": "EJECTED",
  "message": "Card ejected successfully."
}
```

---

## 💳 Account & Banking Endpoints
*All endpoints in this section require the header: `Authorization: Bearer <session_token>`*

### 1. Balance Inquiry
- **Endpoint**: `GET /api/account/balance`
- **Response (`200 OK`)**:
```json
{
  "holder_name": "Alice Smith",
  "account_number": "ACC-774921",
  "balance": 1500.00,
  "daily_withdrawn_today": 0.00,
  "daily_limit_remaining": 1000.00
}
```

### 2. Cash Withdrawal
- **Endpoint**: `POST /api/account/withdraw`
- **Request Body**:
```json
{
  "amount": 280.00
}
```
- **Response (`200 OK`)**:
```json
{
  "status": "SUCCESS",
  "withdrawn_amount": 280.00,
  "new_balance": 1220.00,
  "denominations": {
    "100": 2,
    "50": 1,
    "20": 1,
    "10": 1
  },
  "timestamp": "2026-08-25T12:00:00.000000"
}
```

### 3. Cash Deposit
- **Endpoint**: `POST /api/account/deposit`
- **Request Body**:
```json
{
  "amount": 500.00
}
```
- **Response (`200 OK`)**:
```json
{
  "status": "SUCCESS",
  "deposited_amount": 500.00,
  "new_balance": 1720.00,
  "timestamp": "2026-08-25T12:05:00.000000"
}
```

### 4. Change PIN
- **Endpoint**: `POST /api/account/change-pin`
- **Request Body**:
```json
{
  "old_pin": "1234",
  "new_pin": "5678"
}
```
- **Response (`200 OK`)**:
```json
{
  "status": "SUCCESS",
  "message": "PIN updated successfully."
}
```

### 5. Mini Statement (Recent Transactions)
- **Endpoint**: `GET /api/account/transactions`
- **Response (`200 OK`)**:
```json
{
  "transactions": [
    {
      "id": 14,
      "type": "WITHDRAWAL",
      "amount": 280.00,
      "timestamp": "2026-08-25T12:00:00",
      "status": "SUCCESS",
      "details": "Dispensed bills: $100x2, $50x1, $20x1, $10x1"
    }
  ]
}
```

---

## 🛠️ Admin Management Endpoints

### 1. System Status & Audit Log
- **Endpoint**: `GET /api/admin/status`
- **Response (`200 OK`)**: Returns total vault cash, registered users, card lock statuses, and system audit logs.

### 2. Refill Vault
- **Endpoint**: `POST /api/admin/refill`
- **Request Body**: `{"amount": 10000.0}`

### 3. Unlock Card
- **Endpoint**: `POST /api/admin/unlock-card`
- **Request Body**: `{"card_number": "9876543210987654"}`

### 4. Create User & Provision Card
- **Endpoint**: `POST /api/admin/create-user`
- **Request Body**:
```json
{
  "holder_name": "Diana Prince",
  "card_number": "5555666677778888",
  "pin": "7777",
  "initial_balance": 3500.0,
  "card_theme": "{\"gradient\": \"linear-gradient(135deg, #f093fb 0%, #f5576c 100%)\"}"
}
```

---
[⬅️ Back to Home](Home) | [Next: Security & Authentication ➡️](Security-and-Authentication)
