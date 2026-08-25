<p align="left">
  <a href="https://github.com/Nivedreddy6/Atm">
    <img src="https://img.shields.io/badge/🔙_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white" alt="Back to Repository" />
  </a>
  <a href="https://github.com/Nivedreddy6/Atm">
    <img src="https://img.shields.io/badge/▲_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Live App" />
  </a>
</p>

# 💵 Banking Rules & Cash Vault Engine

This document details the transaction rules, daily limits, cash vault invariants, and the bill dispensing algorithm.

---

## 🏧 Cash Dispensing Rules & Denominations

The ATM supports standard global banking denominations: **$100, $50, $20, and $10**.

### Validation Rules
1. **Multiple of $10**: Withdrawals must be evenly divisible by 10 (`amount % 10 == 0`).
2. **Per-Transaction Limit**: Maximum **$1,000** per individual withdrawal.
3. **Daily Limit Enforced**: Cumulative successful withdrawals within a 24-hour window cannot exceed **$1,000.00**.
4. **Account Balance Check**: The user's balance must be greater than or equal to the requested amount.
5. **ATM Vault Inventory Check**: The physical ATM vault reserve must have sufficient funds.

---

## 🧮 Greedy Bill Denomination Algorithm

When dispensing cash, the ATM computes the minimum number of physical bills required:

```python
def calculate_bill_breakdown(amount: int) -> dict:
    denominations = [100, 50, 20, 10]
    breakdown = {}
    remaining = amount
    
    for bill in denominations:
        if remaining >= bill:
            count = remaining // bill
            breakdown[bill] = count
            remaining %= bill
            
    return breakdown
```

### Example Calculation ($280 Withdrawal)
- **$100 Bills**: `280 // 100 = 2` ($200 remaining: $80)
- **$50 Bills**: `80 // 50 = 1` ($50 remaining: $30)
- **$20 Bills**: `30 // 20 = 1` ($20 remaining: $10)
- **$10 Bills**: `10 // 10 = 1` ($10 remaining: $0)
- **Total Bills Dispensed**: 5 bills (`$100x2, $50x1, $20x1, $10x1`)

---

## 📥 Cash Deposit Processing

- **Minimum Deposit**: $10.00
- **Maximum Per Transaction**: $5,000.00
- **Atomic Execution**: On confirmation, the user's account balance and the ATM vault cash balance increase simultaneously within a single ACID transaction.

---
[⬅️ Back to Home](Home) | [Next: Admin Console Guide ➡️](Admin-Console-Guide)
