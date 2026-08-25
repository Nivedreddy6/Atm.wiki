<p align="left">
  <a href="https://github.com/Nivedreddy6/Atm">
    <img src="https://img.shields.io/badge/🔙_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white" alt="Back to Repository" />
  </a>
  <a href="https://github.com/Nivedreddy6/Atm">
    <img src="https://img.shields.io/badge/▲_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Live App" />
  </a>
</p>

# 🔒 Security & Authentication Model

This document specifies the security policies, cryptographic practices, and access control models enforced in the system.

---

## 🛡️ Core Security Architecture

```mermaid
graph TD
    User([ATM User]) -->|Inputs 4-6 Digit PIN| UI[Client Kiosk]
    UI -->|Plaintext PIN over HTTPS| API[FastAPI Authentication Endpoint]
    API -->|SHA-256 Digest Engine| HashFunc[hash_pin]
    HashFunc -->|Compares Digest| DB[(SQLite Card Table)]
    
    DB -->|Match Success| ResetAttempts[Reset Failed Attempts = 0]
    ResetAttempts --> GenToken[Issue Ephemeral Bearer Session Token]
    GenToken --> ReturnToken[Return Token to Client]
    
    DB -->|Match Failure| IncAttempts[Increment Attempts Count]
    IncAttempts --> CheckCount{Attempts >= 3?}
    CheckCount -->|No| PromptRetry[Prompt User: X Attempts Remaining]
    CheckCount -->|Yes| LockCard[Set Card Status = 'LOCKED']
    LockCard --> RevokeSession[Revoke Active Sessions & Eject Card]
```

---

## 🔑 Cryptographic PIN Storage

PINs are **never** stored in plaintext. When an account or card is provisioned, or when a user updates their PIN:
- The PIN is processed using **SHA-256** (Secure Hash Algorithm 256-bit).
- Comparison is performed strictly against `pin_hash`.

```python
import hashlib

def hash_pin(pin: str) -> str:
    """Hashes a PIN using SHA-256 for secure comparison."""
    return hashlib.sha256(pin.encode('utf-8')).hexdigest()
```

---

## ⛔ 3-Strike Lockout Policy

To prevent brute-force attacks on card PINs:
1. Every card entry tracks failed authentication attempts in the `attempts` column.
2. Upon **3 consecutive incorrect attempts**:
   - The card status immediately transitions from `ACTIVE` to `LOCKED`.
   - The ATM rejects all further transaction requests.
   - Any active session token associated with the card is invalidated.
   - The card cannot be used until unlocked via the Admin Console or direct administrative script (`unlock_bob.py`).

---

## 🎫 Bearer Token Session Lifecycle

1. **Generation**: Upon successful PIN verification, FastAPI generates a high-entropy session token stored in an in-memory session registry mapping tokens to `(account_id, card_number, expires_at)`.
2. **Authorization**: Sensitive endpoints require the `Authorization: Bearer <token>` header.
3. **Revocation**:
   - **Explicit Ejection**: When the user presses "Exit" or ejects the card.
   - **Transaction Timeout**: Inactive sessions expire automatically.
   - **Administrative Action**: Lockout actions instantly purge tokens.

---
[⬅️ Back to Home](Home) | [Next: Banking Rules & Vault ➡️](Banking-Rules-and-Vault)
