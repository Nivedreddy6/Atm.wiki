# 🏧 Welcome to the ATM Simulation & Banking API Wiki

Welcome to the central documentation and engineering knowledge base for the **Python Interactive ATM Simulation & Banking API**. This wiki provides architectural specifications, setup procedures, API references, security protocols, and operational guides for developers, evaluators, and system administrators.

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
