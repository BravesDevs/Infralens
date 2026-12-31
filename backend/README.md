# Backend (FastAPI)

This folder contains the FastAPI backend for **Infralens**. The working demo path reads DigitalOcean droplet recommendations from Snowflake, serves them to the React console, and opens GitHub pull requests. A Postgres webhook and optimization-run model is also present, but no in-repo worker advances those queued runs to a suggestion.

## Project info

- **Stack**: Python 3.11+, FastAPI, async SQLAlchemy 2.x + asyncpg, Alembic, pydantic-settings.
- **Layout**: routers under `app/api/routers/`, models under `app/models/`, settings in `app/core/config.py`.
- **Demo entrypoints**: `POST /snowflake/setup`, `POST /api/pipeline/run`, `GET /api/recommendations`, `POST /api/chat`, `POST /github/pull-requests`. The pipeline reads `terraform/sample/main_hardcoded.tf` from the GitHub repo named in the request.
- **Other entrypoints**: `POST /webhooks/github` stores a delivery payload, `POST /jobs/optimize` creates a queued run, `GET /ws` exists but the current UI does not subscribe to it.
- **Database**: managed Postgres can be provisioned by the sibling `terraform/` stack. The connection string from `terraform output -raw postgres_uri` plugs into `DATABASE_URL`. `app/db/session.py` rewrites the `postgresql://` prefix to `postgresql+asyncpg://` automatically.
- **Config file**: settings load the repo-root `.env` next to `backend/`, `frontend/`, and `terraform/`.

## Setup

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

## Configure

Set environment variables in the repo-root `.env`.

### Required for local development

- `DATABASE_URL=postgresql://user:pass@host:5432/dbname` — Postgres connection string. Used by the app and by Alembic.
- `GITHUB_CLIENT_ID=...` — GitHub OAuth App client ID.
- `GITHUB_CLIENT_SECRET=...` — GitHub OAuth App client secret.
- `GITHUB_REDIRECT_URI=http://localhost:8000/github/callback` — OAuth redirect URI registered on the GitHub OAuth App. This must match the callback route in `app/api/routers/github.py`.
- `GITHUB_TOKEN_ENCRYPTION_KEY=...` — Fernet key used to encrypt GitHub access tokens at rest. Generate one with:
  ```bash
  python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
  ```

### Required for the Snowflake recommendation path

- `SNOWFLAKE_ACCOUNT`
- `SNOWFLAKE_USER`
- `SNOWFLAKE_TOKEN` preferred, or `SNOWFLAKE_PASSWORD`
- `SNOWFLAKE_ROLE`
- `SNOWFLAKE_WAREHOUSE`
- `SNOWFLAKE_DATABASE`

### Other settings

- `APP_ENV=local|staging|prod`
- `CORS_ORIGINS=https://...` (comma-separated; optional)
- `GITHUB_WEBHOOK_SECRET=...`
- `INTERNAL_JOB_TOKEN=...` (for `POST /jobs/optimize`)
- `MANUAL_TRIGGER_TOKEN=...` (for `POST /jobs/optimize/manual`)
- `SCHEDULER_ENABLED=true|false`
- `DIGITALOCEAN_TOKEN=...`
- `DIGITALOCEAN_OPENAPI_KEY=...` — required for `POST /api/chat`

## Database migrations

Schema is managed with **Alembic** (config in `alembic.ini`, env in `alembic/env.py`). `DATABASE_URL` must be set. Alembic reads it from the environment (or `.env`) and rewrites the driver to `asyncpg` automatically.

```bash
# Apply all pending migrations
.venv/bin/alembic upgrade head

# Create a new auto-generated migration after editing models in app/models/
.venv/bin/alembic revision --autogenerate -m "describe change"

# Roll back one revision
.venv/bin/alembic downgrade -1

# Show current DB revision / full history
.venv/bin/alembic current
.venv/bin/alembic history
```

Run `alembic upgrade head` once after first checkout, and again whenever you pull new revisions under `alembic/versions/`.

## Run

```bash
PYTHONPATH=. .venv/bin/python -m uvicorn app.main:app --reload
```

The API listens on [http://localhost:8000](http://localhost:8000). Health check: `GET /healthz`.

## API

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/healthz` | Liveness |
| `GET` | `/api/recommendations` | Dashboard recommendations and Terraform diffs |
| `POST` | `/api/chat` | Recommendation chat |
| `POST` | `/api/pipeline/run` | Ingest and analyze for the demo pipeline |
| `POST` | `/snowflake/setup` | One-time Snowflake bootstrap |
| `POST` | `/webhooks/github` | Store a GitHub delivery payload |
| `POST` | `/jobs/optimize` | Create a queued optimization run |
| `GET` | `/github/auth` | Start GitHub OAuth |
| `GET` | `/github/callback` | GitHub OAuth callback |
| `POST` | `/github/pull-requests` | Open a pull request |
| `WS` | `/ws` | Event stream. The current UI does not subscribe to it. |
