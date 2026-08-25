<p align="left">
  <a href="https://github.com/Nivedreddy6/Atm">
    <img src="https://img.shields.io/badge/🔙_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white" alt="Back to Repository" />
  </a>
  <a href="https://github.com/Nivedreddy6/Atm">
    <img src="https://img.shields.io/badge/▲_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Live App" />
  </a>
</p>

# 🛠️ Admin Console & Management Operations

The application features a built-in **Admin Management Dashboard** to monitor hardware status, manage vault cash, unlock cards, and provision new accounts.

---

## 🖥️ Accessing the Admin Console

1. Open the ATM application at [http://127.0.0.1:8000](http://127.0.0.1:8000).
2. Click the **"⚙️ Admin Console"** tab in the top navigation bar.

---

## 🎯 Key Admin Capabilities

```mermaid
graph LR
    Admin[Administrator] --> Vault[Vault Cash Management]
    Admin --> Unlock[Card Lockout Management]
    Admin --> Provision[Account & Card Provisioning]
    Admin --> Audit[System Audit Trails]
```

### 1. Vault Cash Reserve & Refills
- **Live Inventory**: Displays the current total cash inside the ATM machine.
- **Cash Refill**: Instantly add funds (e.g., +$5,000 or custom amounts) to restock an empty ATM.

### 2. Card Unlock & Attempt Reset
- Displays all cards currently in `LOCKED` status.
- Clicking **"Unlock Card"** resets `attempts = 0` and sets `status = 'ACTIVE'`.

### 3. Account Provisioning & Card Issuance
- Creates a new bank customer with auto-generated or custom account numbers.
- Issues a linked 16-digit debit card with a custom PIN.
- Supports card theme styling (custom colors, gradients, and names).

### 4. Live Audit Logs
- Inspect the complete chronological log of all withdrawals, deposits, balance inquiries, and failed PIN attempts across all accounts.

---
[⬅️ Back to Home](Home) | [Next: Testing & Verification ➡️](Testing-and-Verification)
