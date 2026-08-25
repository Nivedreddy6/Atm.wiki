<p align="left">
  <a href="https://github.com/Nivedreddy6/Atm">
    <img src="https://img.shields.io/badge/🔙_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white" alt="Back to Repository" />
  </a>
  <a href="https://github.com/Nivedreddy6/Atm">
    <img src="https://img.shields.io/badge/▲_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Live App" />
  </a>
</p>

# 🏗️ System Architecture & Design

This document details the architectural blueprint of the **Interactive ATM Simulation & Banking API**, covering high-level architecture, module decomposition, database ER diagrams, and frontend state machine design.

---

## 🏛️ High-Level System Architecture

The application is structured as a decoupled full-stack system consisting of a client-side Single-Page Application (SPA) communicating over RESTful HTTP APIs with a FastAPI asynchronous backend and an embedded SQLite relational database.

```mermaid
graph TB
    subgraph Client [Client-Side Kiosk SPA]
        UI[Physical ATM Kiosk UI & Keypads]
        Audio[Web Audio API Sound Synthesizer]
        State[Client State Machine app.js]
        QuickPanel[Demo Quick Insert & Custom Card Designer]
        AdminUI[Admin Dashboard & Management Console]
    end

    subgraph Server [FastAPI ASGI Backend main.py]
        Auth[Authentication & Session Interceptor]
        Pydantic[Pydantic v2 Schema Validation]
        TxEngine[Transaction & Limit Validation Engine]
        Dispenser[Greedy Bill Denomination Algorithm]
        AdminEngine[Admin Management Engine]
    end

    subgraph Data [Data Layer database.py]
        SQLite[(SQLite3: atm.db)]
        VercelBridge[Serverless /tmp Bridge]
    end

    UI --> State
    QuickPanel --> State
    AdminUI --> State
    State --> Audio
    State -->|HTTP REST Requests + Bearer Token| Auth
    Auth --> Pydantic
    Pydantic --> TxEngine
    TxEngine --> Dispenser
    AdminUI --> AdminEngine
    TxEngine --> SQLite
    AdminEngine --> SQLite
    SQLite -.-> VercelBridge
```

---

## 📁 Workspace Directory Structure

```
Atm/
├── static/                     # Frontend Client-Side Kiosk
│   ├── index.html              # Skeuomorphic ATM enclosure, screens, keypads, slots
│   ├── styles.css              # Custom responsive styling, animations & theme rules
│   └── app.js                  # Kiosk state machine, audio synthesizer & API client
├── main.py                     # FastAPI server, REST routing, Bearer sessions
├── database.py                 # SQLite schema initialization, migrations, seeds
├── schemas.py                  # Pydantic v2 validation models
├── verify_atm.py               # Comprehensive unit and integration test suite
├── unlock_bob.py               # Emergency administrative card unlock utility
├── vercel.json                 # Vercel serverless deployment specification
└── requirements.txt            # Python dependencies (FastAPI, Uvicorn, Pydantic)
```

---

## 🗄️ Relational Database Schema (ERD)

The database schema is managed via SQLite in `database.py`:

```mermaid
erDiagram
    ACCOUNTS ||--o{ CARDS : issues
    ACCOUNTS ||--o{ TRANSACTIONS : logs
    
    ACCOUNTS {
        int id PK
        string account_number UK
        string holder_name
        real balance
    }

    CARDS {
        int id PK
        string card_number UK
        string pin_hash
        string pin_hint
        string card_theme
        int account_id FK
        string status "ACTIVE | LOCKED"
        int attempts "Default: 0"
    }

    TRANSACTIONS {
        int id PK
        int account_id FK
        string type "WITHDRAWAL | DEPOSIT | PIN_CHANGE | BALANCE_INQUIRY"
        real amount
        string timestamp
        string status "SUCCESS | FAILED"
        string details
    }

    ATM_STATE {
        int id PK
        real cash_balance "Default: 5000.0"
        string last_refill
    }
```

---

## 🔄 Client-Side Kiosk State Machine

The client application (`static/app.js`) transitions through deterministic states to mirror real-world ATM operating systems:

```mermaid
stateDiagram-v2
    [*] --> WELCOME : System Init
    WELCOME --> CARD_INSERTED : Card Inserted (Physical or Quick Insert)
    CARD_INSERTED --> PIN_ENTRY : Card Validated
    PIN_ENTRY --> MAIN_MENU : Correct PIN (Session Token Issued)
    PIN_ENTRY --> CARD_LOCKED : 3 Consecutive Incorrect PINs
    CARD_LOCKED --> WELCOME : Auto Eject Card
    
    MAIN_MENU --> FAST_CASH : Select Fast Cash ($20 - $200)
    MAIN_MENU --> WITHDRAW : Select Custom Amount
    MAIN_MENU --> DEPOSIT : Select Deposit
    MAIN_MENU --> BALANCE : Select Balance Inquiry
    MAIN_MENU --> MINI_STATEMENT : Select Statement (Last 10 Tx)
    MAIN_MENU --> CHANGE_PIN : Select PIN Change
    
    FAST_CASH --> DISPENSING : Bill Calculation & Validation
    WITHDRAW --> DISPENSING : Bill Calculation & Validation
    DEPOSIT --> TRANSACTION_SUCCESS : Deposit Processed
    DISPENSING --> TRANSACTION_SUCCESS : Cash Dispensed & Sound Triggered
    
    TRANSACTION_SUCCESS --> RECEIPT_PROMPT : Print Receipt?
    RECEIPT_PROMPT --> MAIN_MENU : Another Transaction?
    RECEIPT_PROMPT --> WELCOME : Session Ended / Card Ejected
```

---

## 🔊 Hardware Emulation Subsystems

1. **Synthesized Web Audio API**: Beeps for keypad presses, dual-tone card insertion chimes, mechanical bill counting/dispensing audio, and motorized receipt printing effects.
2. **Dynamic Cash Dispenser**: Greedily calculates denomination counts ($100, $50, $20, $10) and renders physical stacked bill animations.
3. **Interactive Receipt Drawer**: Generates formatted printable mini-statements with transaction timestamps and masked card numbers.

---
[⬅️ Back to Home](Home) | [Next: Installation & Setup ➡️](Installation-and-Setup)
