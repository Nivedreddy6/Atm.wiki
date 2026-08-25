<p align="left">
  <a href="https://github.com/Nivedreddy6/Atm">
    <img src="https://img.shields.io/badge/🔙_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white" alt="Back to Repository" />
  </a>
  <a href="https://github.com/Nivedreddy6/Atm">
    <img src="https://img.shields.io/badge/▲_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Live App" />
  </a>
</p>

# 🚀 Installation & Local Development Setup

This guide provides step-by-step instructions to clone, configure, run, and develop the **Interactive ATM Simulation** locally.

---

## 📋 Prerequisites

Ensure your development environment meets the following requirements:
- **Python**: Version `3.9` or higher (`python --version` to check).
- **Pip**: Python package manager.
- **Git**: For version control.
- Modern Web Browser: Chrome, Firefox, Safari, or Edge.

---

## 🛠️ Step-by-Step Local Setup

### 1. Clone the Repository
```bash
git clone https://github.com/Nivedreddy6/Atm.git
cd Atm
```

### 2. Create and Activate a Virtual Environment

**On Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**On macOS / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

The core dependencies installed are:
- `fastapi`: High-performance asynchronous web framework.
- `uvicorn[standard]`: ASGI production server.
- `pydantic`: Type annotations and request/response validation.

### 4. Database Initialization
The database initializes automatically when the application starts. If you wish to manually initialize or reset the database:
```bash
python database.py
```
This generates `atm.db` seeded with 3 default accounts, cards, and a $5,000 vault reserve.

---

## 🌐 Launching the Application

Start the local development server with auto-reload:
```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Once running:
- **ATM Web Interface**: Navigate to [http://127.0.0.1:8000](http://127.0.0.1:8000)
- **Interactive Swagger Docs**: Navigate to [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
- **ReDoc API Documentation**: Navigate to [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc)

---

## 🔧 Environment Variables

No third-party cloud API keys are required. For Vercel or cloud environments:
| Variable | Description | Default |
| :--- | :--- | :--- |
| `VERCEL` | When set to `1`, automatically switches SQLite DB storage to `/tmp/atm.db` for ephemeral write access. | *None* |

---
[⬅️ Back to Home](Home) | [Next: API Reference ➡️](API-Reference)
