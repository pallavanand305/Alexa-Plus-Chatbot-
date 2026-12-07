# Alexa Plus Chatbot (Care Home Management System)

A multi-component project for a care-home call/assistance system, combining an Alexa-oriented backend, a FastAPI service, and a web dashboard.

## What it does

- Contains backend code under `src/` (including FastAPI app components) for handling care-home workflows/events.
- Includes a dashboard frontend under `src/dashboard/` (Node.js project).
- Includes deployment/infrastructure assets (Dockerfiles, docker-compose, AWS/serverless-related files such as `serverless.yml`, `samconfig.toml`, scripts).
- Includes demo materials under `demo/` and extensive project documentation files.

## Tech stack

- Python (FastAPI/backend components, dependencies in `requirements.txt`)
- Node.js (dashboard)
- Docker / Docker Compose
- AWS/serverless deployment artifacts (e.g., `serverless.yml`, `template.yaml`)

## Project layout

- `src/` – backend and dashboard source
- `demo/` – demo assets
- `scripts/` – helper scripts
- `infrastructure/` / `config/` / templates – deployment/config assets
- `docker-compose.yml`, `Dockerfile*` – container setup
- `requirements.txt` – Python dependencies

## Setup

### Prerequisites

- Python 3.11+ (recommended by repo docs)
- Node.js 18+ (for dashboard)
- Docker (optional)

### Backend (local)

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Run the FastAPI app (path used by repo docs):

```bash
cd src/fastapi
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Dashboard (local)

```bash
cd src/dashboard
npm install
npm run dev
```

## Usage example

- Dashboard: `http://localhost:3000`
- API docs: `http://localhost:8000/docs`

(Exact credentials/routes depend on the current app configuration and seed data.)

## Notes

This README is a codebase-level summary. For detailed deployment/demo flows, see the repo's existing guides (e.g., deployment/demo markdown files).
