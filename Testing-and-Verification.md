<p align="left">
  <a href="https://github.com/Nivedreddy6/Atm">
    <img src="https://img.shields.io/badge/🔙_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white" alt="Back to Repository" />
  </a>
  <a href="https://github.com/Nivedreddy6/Atm">
    <img src="https://img.shields.io/badge/▲_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Live App" />
  </a>
</p>

# 🧪 Testing & Quality Assurance

This document describes the automated test suite and test procedures for validating ATM business logic, security constraints, and database transactions.

---

## 🏃 Running Automated Unit Tests

The test suite is implemented using Python's standard `unittest` framework in `verify_atm.py`.

```bash
# Run the complete test suite
python -m unittest verify_atm.py
```

### Verbose Output Mode
```bash
python -m unittest verify_atm.py -v
```

---

## 🧪 Test Coverage & Test Cases

The test suite verifies the following critical behaviors:

| Test Case | Scenario Verified |
| :--- | :--- |
| `test_insert_valid_card` | Validates active card discovery and metadata return. |
| `test_insert_invalid_card` | Verifies rejection of non-existent or malformed card numbers. |
| `test_pin_verification_success` | Tests SHA-256 PIN matching and Bearer token issuance. |
| `test_card_lockout_after_3_attempts` | Simulates 3 incorrect PIN entries and confirms card status transitions to `LOCKED`. |
| `test_withdraw_sufficient_funds` | Verifies account debit, vault debit, and correct greedy bill breakdown. |
| `test_withdraw_insufficient_funds` | Ensures transactions are rejected when balance is too low. |
| `test_withdraw_non_multiple_of_ten` | Verifies rejection of amounts like $25 or $73. |
| `test_daily_withdrawal_limit` | Confirms withdrawals over $1,000 within 24 hours are blocked. |
| `test_deposit_success` | Confirms balance increase and transaction logging. |
| `test_admin_vault_refill` | Tests admin vault restock operations. |
| `test_admin_card_unlock` | Validates unlocking locked cards and resetting attempt counters. |

---
[⬅️ Back to Home](Home) | [Next: Deployment Guide ➡️](Deployment-Guide)
