<div align="center">

<img src="docs/hero.jpg" alt="Infralens hero banner" width="100%" />

# Infralens

**Terraform right-sizing from Snowflake recommendations to a GitHub pull request**

[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](#technology-stack)
[![React](https://img.shields.io/badge/React-18-20232A?logo=react&logoColor=61DAFB)](#technology-stack)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](#technology-stack)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)](#technology-stack)
[![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white)](#technology-stack)

</div>

Infralens is a ConHacks 2026 Terraform right-sizing project. The working demo path loads DigitalOcean droplet recommendations from Snowflake, shows Terraform diffs in the React console, and opens a GitHub pull request. A separate Postgres webhook/run model exists, but that worker path is incomplete.

Built at **ConHacks 2026**.

---

## Architecture

```mermaid
flowchart LR
    UI[React console] -->|PAT + repo| API[FastAPI backend]
    API -->|SQL procedures| SF[(Snowflake)]
    SF -->|COST_RECOMMENDATIONS| API
    API -->|/api/recommendations| UI
    UI -->|file updates + PR| GH[GitHub repo]
    API --> PG[(Postgres)]
    GH -.->|webhook payload| API
```

The demo path is: bootstrap Snowflake, run the pipeline, load recommendations, review the Terraform diff, and open a PR. Webhook ingest stores the delivery payload in Postgres. It does not by itself run the Snowflake pipeline or open a PR.

---

## What it does

| Capability | Detail |
| --- | --- |
| Dashboard recommendations | `GET /api/recommendations` reads Snowflake cost rows and Terraform diffs |
| Pipeline | `POST /api/pipeline/run` ingests DigitalOcean sizes, sample metrics, and `terraform/sample/main_hardcoded.tf`, then runs Snowflake procedures |
| Chat | `POST /api/chat` uses DigitalOcean inference for recommendation explanations |
| PR output | The UI rewrites matching Terraform lines and opens an `infrabott/*` pull request. The current client commits only the first changed file. |
| Postgres run model | Webhooks and `/jobs/optimize` create queued runs. No in-repo worker advances those runs to a suggestion. |
| Scan screen | The scan animation is cosmetic. It does not call the pipeline. |
| Connect form | The UI asks for a GitHub PAT, repo URL, DigitalOcean key, and phone number. Recommendation ingest uses the server `DIGITALOCEAN_TOKEN`. |

---

## Repository layout

```text
Infralens/
├── frontend/              # Vite + React operator console
├── backend/               # FastAPI, SQLAlchemy, Alembic
│   └── README.md          # backend-specific setup
├── terraform/
│   ├── backend/           # DigitalOcean Postgres / Redis for the service itself
│   └── sample/            # Demo Terraform the pipeline reads
└── docs/hero.jpg
```

| Directory | Role |
| --- | --- |
| `frontend/` | Connect, scan, dashboard, Terraform diff, recommendations, and chat |
| `backend/` | Webhooks, jobs, runs, GitHub OAuth, Snowflake helpers, voice routes, WebSocket |
| `terraform/backend/` | Provisions the managed database used by the backend |
| `terraform/sample/` | Demo droplet Terraform. The pipeline fetches `main_hardcoded.tf` from the connected repo. |

---

## Technology stack

- **Frontend:** React, TypeScript, Vite, Tailwind, Radix UI, shadcn/ui, MUI
- **Backend:** Python 3.11+, FastAPI, async SQLAlchemy, asyncpg, Alembic, pydantic-settings
- **Data:** Postgres, Snowflake. `REDIS_URL` is present in settings and unused by the app.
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
GITHUB_REDIRECT_URI=http://localhost:8000/github/callback
GITHUB_TOKEN_ENCRYPTION_KEY=
GITHUB_WEBHOOK_SECRET=
INTERNAL_JOB_TOKEN=
MANUAL_TRIGGER_TOKEN=
APP_ENV=local
CORS_ORIGINS=http://localhost:5173
SCHEDULER_ENABLED=false

SNOWFLAKE_ACCOUNT=
SNOWFLAKE_USER=
SNOWFLAKE_TOKEN=
SNOWFLAKE_PASSWORD=
SNOWFLAKE_ROLE=
SNOWFLAKE_WAREHOUSE=
SNOWFLAKE_DATABASE=

DIGITALOCEAN_TOKEN=
DIGITALOCEAN_OPENAPI_KEY=
```

`SNOWFLAKE_TOKEN` is preferred over `SNOWFLAKE_PASSWORD`. The dashboard recommendation path also needs `SNOWFLAKE_ROLE`, `SNOWFLAKE_WAREHOUSE`, and `SNOWFLAKE_DATABASE`. `DIGITALOCEAN_OPENAPI_KEY` is required for `/api/chat`.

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

Bootstrap Snowflake once, then populate recommendations. The pipeline needs a GitHub token and a repo that contains `terraform/sample/main_hardcoded.tf`:

```bash
curl -X POST http://localhost:8000/snowflake/setup

curl -X POST http://localhost:8000/api/pipeline/run \
  -H "Content-Type: application/json" \
  -d '{"github_token":"<pat>","repo_owner":"<owner>","repo_name":"<repo>","branch":"main"}'
```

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

### Use the console

1. Open the Vite URL and enter a GitHub PAT plus the repo URL.
2. The scan screen plays a timed animation. It does not clone the repo or call `/api/pipeline/run`.
3. The dashboard loads `GET /api/recommendations`. If Snowflake has no `COST_RECOMMENDATIONS` rows yet, run the pipeline first.
4. Create a pull request. The client rewrites matching Terraform lines and currently commits only the first changed file.

---

## API surface

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/healthz` | Liveness |
| `GET` | `/api/recommendations` | Dashboard recommendations and Terraform diffs |
| `POST` | `/api/chat` | Recommendation chat |
| `POST` | `/api/pipeline/run` | Ingest and analyze for the demo pipeline |
| `POST` | `/snowflake/setup` | One-time Snowflake bootstrap |
| `POST` | `/webhooks/github` | Store a GitHub delivery payload |
| `POST` | `/jobs/optimize` | Create a queued optimization run |
| `GET` | `/github/callback` | GitHub OAuth callback |
| `POST` | `/github/pull-requests` | Open a pull request |
| `WS` | `/ws` | Event stream. The current UI does not subscribe to it. |

See `backend/README.md` for backend setup details. The OAuth callback in code is `/github/callback`.

---

## Core records

| Record | Meaning |
| --- | --- |
| `TerraformSnapshot` | Stored webhook payload for a delivery |
| `OptimizationRun` | Queued Postgres run record. The worker that fills `suggested_config` is not implemented. |
| `WebhookDelivery` | Idempotency record for GitHub retries |
| Snowflake `COST_RECOMMENDATIONS` | Droplet downsize rows shown on the dashboard |

## License

No license file is currently included.
