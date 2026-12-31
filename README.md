<div align="center">

<img src="docs/hero.jpg" alt="Infralens hero banner" width="100%" />

# Infralens

**Terraform right-sizing, from snapshot to pull request**

[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](#technology-stack)
[![React](https://img.shields.io/badge/React-18-20232A?logo=react&logoColor=61DAFB)](#technology-stack)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](#technology-stack)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)](#technology-stack)
[![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white)](#technology-stack)

</div>

Infralens watches Terraform, reads runtime metrics, and proposes right-sized configuration as a pull request. The operator console streams run progress over WebSocket while the FastAPI backend stores snapshots, runs, and recommendations.

Built at **ConHacks 2026**.

---

## Architecture

```mermaid
flowchart LR
    GH[GitHub repo *.tf] -->|webhook push| API[FastAPI backend]
    UI[React console] -->|REST + WebSocket| API
    API --> DB[(Postgres)]
    API --> Agent[Optimization agent]
    Agent -->|suggested config| API
    API -->|pull request| GH
    TF[terraform/] -->|DATABASE_URL| DB
```

The main path is: detect a Terraform change, store a snapshot, run an optimization pass, stream progress, and open a PR.

---

## What it does

| Capability | Detail |
| --- | --- |
| Terraform ingest | GitHub webhooks snapshot `.tf` trees and fingerprint them by commit SHA |
| Metrics-aware review | Runtime telemetry is stored beside the Terraform snapshot |
| Optimization runs | A run moves through `queued → running → suggestion_ready → pr_opened` |
| Live console | The React UI subscribes to `/ws` for run events |
| PR-native output | Suggested config is opened on the source repository |

---

## Repository layout

```text
Infralens/
├── frontend/          # Vite + React operator console
├── backend/           # FastAPI, SQLAlchemy, Alembic
│   └── README.md      # backend-specific setup
├── terraform/         # DigitalOcean Postgres / Redis for the service itself
└── docs/hero.jpg
```

| Directory | Role |
| --- | --- |
| `frontend/` | Connect, scan, dashboard, Terraform diff, recommendations, and chat |
| `backend/` | Webhooks, jobs, runs, GitHub OAuth, Snowflake helpers, voice routes, WebSocket |
| `terraform/` | Provisions the managed database used by the backend |

---

## Technology stack

- **Frontend:** React, TypeScript, Vite, Tailwind, Radix UI, shadcn/ui, MUI
- **Backend:** Python 3.11+, FastAPI, async SQLAlchemy, asyncpg, Alembic, pydantic-settings
- **Data:** Postgres, optional Redis
- **Infra:** Terraform + DigitalOcean provider

---

## Run locally

### Backend

```bash
cd backend
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

Create a repo-root `.env` (the backend reads `../.env` relative to `backend/app/core`):

```env
DATABASE_URL=postgresql://user:pass@localhost:5432/infralens
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
GITHUB_REDIRECT_URI=http://localhost:8000/auth/github/callback
GITHUB_TOKEN_ENCRYPTION_KEY=
GITHUB_WEBHOOK_SECRET=
INTERNAL_JOB_TOKEN=
MANUAL_TRIGGER_TOKEN=
APP_ENV=local
CORS_ORIGINS=http://localhost:5173
SCHEDULER_ENABLED=false
```

Generate the Fernet key with:

```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

Apply migrations and start the API:

```bash
cd backend
.venv/bin/alembic upgrade head
PYTHONPATH=. .venv/bin/python -m uvicorn app.main:app --reload
```

The API listens on [http://localhost:8000](http://localhost:8000). Health check: `GET /healthz`.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

The Vite app defaults to `http://localhost:8000`. Override with `VITE_API_URL` or `VITE_API_BASE_URL` if needed. Open the URL printed by Vite, usually [http://localhost:5173](http://localhost:5173).

### Optional: provision Postgres with Terraform

```bash
cd terraform/backend
cp terraform.tfvars.example terraform.tfvars
terraform init
terraform apply
terraform output -raw postgres_uri
```

Put that URI in `DATABASE_URL`.

---

## API surface

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/healthz` | Liveness |
| `POST` | `/webhooks/github` | Ingest a Terraform change |
| `POST` | `/jobs/optimize` | Scheduler-triggered run |
| `POST` | `/jobs/optimize/manual` | Operator-triggered run |
| `GET` | `/runs/latest?repo=…` | Latest run for a repo |
| `GET` | `/runs/{id}` | One run |
| `GET` | `/runs?repo=…&limit=…` | Run history |
| `WS` | `/ws` | Live event stream |

The backend also exposes GitHub OAuth, Snowflake, recommendation, and voice routes used by the later product surface. See `backend/README.md` for backend setup details.

---

## Core records

| Record | Meaning |
| --- | --- |
| `TerraformSnapshot` | Immutable `.tf` tree at a commit SHA |
| `MetricsSnapshot` | Runtime telemetry captured for a run |
| `OptimizationRun` | One optimization job and its suggested config |
| `WebhookDelivery` | Idempotency record for GitHub retries |

## License

No license file is currently included.
