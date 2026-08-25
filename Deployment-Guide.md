<p align="left">
  <a href="https://github.com/Nivedreddy6/Atm">
    <img src="https://img.shields.io/badge/🔙_BACK_TO-REPOSITORY-181717?style=for-the-badge&logo=github&logoColor=white" alt="Back to Repository" />
  </a>
  <a href="https://github.com/Nivedreddy6/Atm">
    <img src="https://img.shields.io/badge/▲_LIVE_APP-VERCEL-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Live App" />
  </a>
</p>

# 🌐 Cloud & Serverless Deployment Guide

This guide explains how to deploy the ATM application to cloud platforms such as **Vercel** or standard containerized cloud servers.

---

## ⚡ Deploying to Vercel (Serverless)

The project includes a pre-configured `vercel.json` file for single-command serverless deployment.

### 1. Install Vercel CLI
```bash
npm install -g vercel
```

### 2. Deploy
```bash
vercel
```

### 3. Serverless SQLite Architecture (`/tmp` Bridge)
Vercel serverless environments have a read-only root file system. The project dynamically handles this in `database.py`:

```python
# Vercel Serverless Function Support
if os.environ.get("VERCEL"):
    import shutil
    vercel_db_path = "/tmp/atm.db"
    if not os.path.exists(vercel_db_path):
        shutil.copy2(DB_PATH, vercel_db_path)
    DB_PATH = vercel_db_path
```

---

## 🐳 Deploying via Docker (Containerized)

To deploy using Docker on any VPS (AWS EC2, DigitalOcean, GCP Cloud Run):

### Dockerfile
```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

RUN python database.py

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Build and Run
```bash
docker build -t atm-simulation .
docker run -d -p 8000:8000 --name atm_app atm-simulation
```

---
[⬅️ Back to Home](Home)
