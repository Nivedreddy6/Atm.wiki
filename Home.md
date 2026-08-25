<p align="left">
  <a href="https://github.com/Nivedreddy6/Atm">
    <img src="https://img.shields.io/badge/🔙_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white" alt="Back to Repository" />
  </a>
  <a href="https://github.com/Nivedreddy6/Atm">
    <img src="https://img.shields.io/badge/▲_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Live App" />
  </a>
</p>

# 🏧 Welcome to the ATM Simulation & Banking API Wiki

Welcome to the central documentation and knowledge base for the **Python Interactive ATM Simulation & Banking API**! This wiki provides a comprehensive reference for developers, contributors, and users to understand the architecture, design, security models, and workflows of the application.

---

## 🧭 Documentation Portal & Sitemap

Explore the complete system documentation through the specialized sections below:

| Page | Topic | Description |
| :--- | :--- | :--- |
| 🏗️ **[System Architecture](System-Architecture)** | **System Design & Core Engine** | Architectural overview, directory structure, data layer, frontend state machine, and hardware emulation. |
| 🚀 **[Installation & Setup](Installation-and-Setup)** | **Developer Quickstart** | Environment setup, Python virtual environment, package dependencies, and local Uvicorn startup. |
| 📡 **[REST API Reference](API-Reference)** | **Endpoints & Specifications** | Comprehensive endpoint documentation, Pydantic schemas, request/response models, and status codes. |
| 🔒 **[Security & Authentication](Security-and-Authentication)** | **Safety & Access Control** | SHA-256 PIN hashing, 3-strike lockout policy, and Bearer token session lifecycle. |
| 💵 **[Banking Rules & Vault](Banking-Rules-and-Vault)** | **Transactions & Dispensing** | Greedy bill denomination algorithm ($100, $50, $20, $10), daily withdrawal limits ($1,000), and vault management. |
| 🛠️ **[Admin Console Guide](Admin-Console-Guide)** | **Operations & Management** | Vault cash refills, card lockout overrides, account provisioning, and live transaction audit trails. |
| 🧪 **[Testing & Verification](Testing-and-Verification)** | **QA & Test Suite** | Running automated unit tests (`verify_atm.py`) and simulated edge-case test suites. |
| 🌐 **[Deployment Guide](Deployment-Guide)** | **Cloud & Serverless** | Deploying to Vercel Serverless with ephemeral `/tmp` SQLite database storage. |

---

## 🌟 Executive System Overview

The **Interactive ATM Simulation** is a full-stack, stateful banking kiosk simulator built with **FastAPI**, **SQLite**, and modern **vanilla ES6+ / CSS3**. It emulates both physical hardware kiosk operations and standard core-banking REST protocols.

```mermaid
graph TD
    A[ATM Kiosk UI / JavaScript State Machine] -->|JSON REST over HTTP| B[FastAPI Application Layer]
    B -->|Bearer Token Verification| C[Session Manager]
    B -->|Pydantic v2 Models| D[Request Validation]
    B -->|Transaction Engine & Greedy Dispenser| E[Banking Business Logic]
    E -->|ACID Queries & Row Locking| F[(SQLite Database: atm.db)]
```

### Key Highlights
- **Skeuomorphic Hardware Emulation**: Interactive card slots, animated cash dispenser with dynamic bill breakdown, receipt printer animations, keypad inputs, and Web Audio API synthesized sound cues.
- **Resilient Core Banking Engine**: Atomic debit/credit operations, daily limit tracking, cash denomination greedy dispensing algorithm, and real-time cash vault inventory.
- **Fail-Safe Security**: Triple-attempt card lock mechanism, SHA-256 PIN cryptography, and isolated session token invalidation.
- **Zero-Dependency Lightweight Frontend**: High-performance Vanilla JS and CSS3 without bulky frontend frameworks.

---

## 👥 Seed Demo Accounts

The database comes pre-populated with demo accounts for instant evaluation:

| Account Holder | 16-Digit Card Number | Default PIN | Starting Balance | Tier |
| :--- | :--- | :---: | :---: | :--- |
| **Alice Smith** | `1234567890123456` | `1234` | **$1,500.00** | Standard Checking |
| **Bob Jones** | `9876543210987654` | `4321` | **$450.50** | Savings |
| **Charlie Brown** | `1111222233334444` | `9999` | **$12,500.00** | Premier Wealth |

> 💡 **Tip**: Use the **Quick Insert** panel in the bottom-left of the web UI to instantly load any test card, or navigate to the **Admin Tab** to provision custom cards on demand.

---

## ⚡ Quick Start (30-Second Setup)

```bash
# 1. Clone the repository
git clone https://github.com/Nivedreddy6/Atm.git
cd Atm

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch ASGI Server
uvicorn main:app --reload --port 8000
```
Open **`http://127.0.0.1:8000`** in your browser to start using the ATM simulation.

---

## 📖 Support & Contribution

If you experience issues, notice an edge case, or wish to propose a new feature:
1. Open an issue on [GitHub Issues](https://github.com/Nivedreddy6/Atm/issues).
2. Refer to the **[Testing & Verification](Testing-and-Verification)** page before submitting a Pull Request.
