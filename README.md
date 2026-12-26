# RecoverAI

**An open-source, auditable revenue-recovery agent for failed Razorpay subscription payments.**

[![CI](https://github.com/uddhav05-cyber/Recover.ai/actions/workflows/ci.yml/badge.svg)](https://github.com/uddhav05-cyber/Recover.ai/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688.svg)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/Frontend-React-61DAFB.svg)](https://react.dev/)
[![Postgres](https://img.shields.io/badge/Database-Postgres-336791.svg)](https://www.postgresql.org/)

RecoverAI receives failed-payment webhooks, diagnoses the likely root cause, applies a deterministic recovery policy, and records every decision and execution attempt in a complete audit trail.

It is designed around one principle: **an AI model may explain an action, but it must never bypass the guardrails that authorize it.**

> [!IMPORTANT]
> RecoverAI is a test and learning project. Use Razorpay test-mode credentials only. The demo authentication and simulated batch client are not production security controls or real payment integrations.

## Why RecoverAI

Fixed retry schedules treat every failed payment the same. That wastes retry attempts, may charge a subscription after its mandate is cancelled, and creates little operational visibility.

RecoverAI provides a small, inspectable pipeline:

| Stage | Responsibility |
|---|---|
| Ingest | Verify the Razorpay HMAC signature and deduplicate webhook deliveries |
| Diagnose | Match decline codes to known categories before optional LLM fallback |
| Decide | Map a diagnosis and retry history to an explicit recovery action |
| Guard | Enforce cancellation freezes, retry limits, cooldowns, and audit-before-action |
| Act | Execute bounded actions through the Razorpay test-mode client |
| Observe | Display subscriptions, recovery metrics, exceptions, and audit timelines |

## Dashboard

The React dashboard includes portfolio metrics, a recovery funnel, subscription views, exception filtering, and an ordered audit history.

<p align="center">
  <img src="docs/screenshots/dashboard.png" alt="RecoverAI dashboard overview" width="95%">
</p>

<p align="center">
  <img src="docs/screenshots/exception.pn.png" alt="RecoverAI exceptions table" width="95%">
</p>

<p align="center">
  <img src="docs/screenshots/Audit.png" alt="RecoverAI audit timeline" width="95%">
</p>

## How It Works

```mermaid
flowchart LR
    A[Razorpay webhook] --> B[Verify HMAC]
    B --> C{Unique event ID?}
    C -->|Duplicate| D[Return 200 without reprocessing]
    C -->|New| E[Persist payment event]
    E --> F[Rules-based diagnosis]
    F -->|Ambiguous| G[Optional LLM classifier]
    F --> H[Policy decision]
    G --> H
    H --> I[Deterministic guardrail]
    I -->|Denied| J[Record denial and stop]
    I -->|Allowed| K[Record audit verdict]
    K --> L[Execute bounded action]
    L --> M[Update outcome and audit trail]
    M --> N[React dashboard]
```

### Root-cause categories

- Insufficient funds
- Expired or invalid card
- Bank or gateway error
- Mandate revoked
- Other

The rules engine handles clear Razorpay decline codes first. Ambiguous cases may use Gemini through Vertex AI, but the returned diagnosis is only input to the policy and guardrail. If no LLM is configured, ambiguous cases safely become `other`.

### Deterministic safety boundaries

Every proposed action passes through the guardrail before an external payment call:

- Recovery is frozen after mandate cancellation or subscription cancellation, expiry, or completion.
- Retry actions are limited to a configurable maximum.
- A cooldown is enforced between retry attempts.
- Terminal actions such as manual escalation and mark-dead remain available.
- The guardrail verdict is written to `audit_log` before execution.
- The executor uses the verdict rather than trusting model-generated output.

See [Architecture](docs/ARCHITECTURE.md) for the detailed design.

## Simulated Results

The synthetic runner models 60 realistic failed-payment cases with seed `20260826`. It uses a simulated Razorpay client, so it does not make real or test-mode payment calls.

| Metric | RecoverAI | No-action baseline |
|---|---:|---:|
| Cases processed | 60 | 60 |
| Recovered | 14 (23.3%) | 0 (0.0%) |
| Amount recovered | Rs 10,886.00 | Rs 0.00 |
| Still at risk | Rs 37,354.00 | Rs 48,240.00 |
| Exceptions | 46 | 60 |

These are reproducible demonstration numbers, not a claim about real-world recovery performance.

Run the batch:

```bash
cd backend
python -m scripts.run_synthetic_batch --count 60 --seed 20260826
```

## Quick Start with Docker

### Requirements

- Docker Desktop or Docker Engine with Docker Compose
- Git

From the repository root:

```bash
git clone https://github.com/uddhav05-cyber/Recover.ai.git
cd Recover.ai
docker compose up --build
```

The backend entrypoint applies Alembic migrations before starting the API.

| Service | Address |
|---|---|
| Dashboard | http://localhost:8080 |
| API | http://localhost:8000 |
| Swagger documentation | http://localhost:8000/docs |
| Postgres | localhost:5432 |

Stop the stack:

```bash
docker compose down
```

Remove the local database volume for a clean reset:

```bash
docker compose down -v
```

## Local Development

### Requirements

- Python 3.13
- Node.js 20+
- Postgres 16+ or Docker

### 1. Start Postgres

```bash
docker compose up -d postgres
```

### 2. Configure the backend

```bash
cd backend
cp .env.example .env
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"
```

The default local database URL is:

```dotenv
DATABASE_URL=postgresql+asyncpg://recoverai:recoverai@localhost:5432/recoverai
```

Update `backend/.env` if you use a remote database or different local credentials.

### 3. Run migrations and the API

```bash
alembic upgrade head
uvicorn app.main:app --reload
```

### 4. Start the frontend

In a second terminal:

```bash
cd frontend
npm ci
npm run dev
```

Vite serves the dashboard on the address printed in the terminal, typically `http://localhost:5173`.

### Optional: run the delayed-retry worker

```bash
cd backend
source .venv/bin/activate
python -m app.worker.run
```

The worker polls scheduled recovery actions every 30 seconds and uses `FOR UPDATE SKIP LOCKED` so concurrent workers do not execute the same action twice.

## Environment Configuration

Copy `backend/.env.example` to `backend/.env`.

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | Async Postgres connection string |
| `RAZORPAY_KEY_ID` | Razorpay test-mode key ID |
| `RAZORPAY_KEY_SECRET` | Razorpay test-mode key secret |
| `RAZORPAY_WEBHOOK_SECRET` | Secret used to verify Razorpay webhook signatures |
| `GOOGLE_APPLICATION_CREDENTIALS` | Optional service-account credential path |
| `VERTEX_PROJECT_ID` | Optional Google Cloud project for Gemini |
| `VERTEX_LOCATION` | Vertex AI location |
| `GEMINI_MODEL` | Gemini model name |

Never commit `.env` or real credentials. Razorpay integration features must use test-mode keys.

## API Overview

Interactive API documentation is available at `/docs` when the backend is running.

| Endpoint | Purpose |
|---|---|
| `GET /health` | Application and database liveness |
| `POST /webhooks/razorpay` | Signed, idempotent Razorpay webhook ingestion |
| `GET /api/recovery-metrics` | Funnel and aggregate recovery metrics |
| `GET /api/subscriptions` | Paginated subscriptions |
| `GET /api/exceptions` | Unresolved outcomes with filters |
| `GET /api/exceptions/{outcome_id}/audit` | Ordered audit trail |

### Demo authentication

`POST /api/auth/login` is a deliberately insecure demo stub. It accepts credentials and returns a demo token without verifying an identity. It exists only to exercise the dashboard locally.

Do not expose it as production authentication. Production deployments should use Firebase Auth, merchant scoping, authorization middleware, HTTPS, and secret management.

## Testing

Run the backend suite:

```bash
cd backend
source .venv/bin/activate
pytest -q
```

Run linting and type checks:

```bash
ruff check app tests
mypy app
```

Build the frontend:

```bash
cd frontend
npm ci
npm run build
```

Coverage includes webhook signature verification, duplicate delivery handling, diagnosis rules, policy decisions, guardrail boundaries, executor behavior, delayed retry concurrency, synthetic metrics, and dashboard APIs.

## Repository Structure

```text
backend/
  app/
    agent/          Diagnose, policy, guardrail, and executor
    api/            FastAPI dashboard and webhook routes
    db/             SQLAlchemy models and database session
    integrations/   Razorpay test-mode client
    services/       Webhook ingestion
    worker/         Scheduled retry worker
    synthetic.py    Synthetic scenario and metric generation
  migrations/       Alembic migrations
  tests/            Backend test suite
frontend/
  src/              React and TypeScript dashboard
docs/
  screenshots/      Dashboard screenshots
  ARCHITECTURE.md   Architecture details
scripts/            Repository utilities
```

## Security

Please do not open public issues for sensitive security vulnerabilities.

Report a security concern privately by opening a GitHub Security Advisory for this repository. Include the affected component, reproduction steps, expected behavior, and impact.

Important security boundaries:

- Payment-moving actions require the deterministic guardrail verdict.
- Webhook deliveries are accepted only with a valid HMAC and event ID.
- Webhook redeliveries are deduplicated by the Razorpay event ID.
- The synthetic batch never invokes live payment APIs.
- Production authentication and merchant isolation are not implemented by the demo login stub.

## Contributing

Contributions are welcome. Good starting points include:

- Additional Razorpay decline-code rules
- Guardrail and policy edge-case tests
- Scheduler and concurrency improvements
- Dashboard accessibility and responsive behavior
- Firebase Auth and merchant-level authorization
- Razorpay test fixtures and integration documentation
- Deployment examples for Cloud Run and Cloud SQL

Before submitting a pull request:

1. Create a focused branch.
2. Add or update tests for behavior changes.
3. Run backend linting and tests.
4. Build the frontend.
5. Keep the change small enough to review.
6. Never include credentials, tokens, or private customer data.

Please open an issue for large or architectural changes before implementation.

## Roadmap

- Replace demo authentication with Firebase Auth
- Add merchant-level authorization and isolation
- Wire a deployed Gemini classifier behind the rules engine
- Add recorded Razorpay test-mode fixtures
- Add Cloud Run, Cloud SQL, and managed worker deployment
- Improve audit exports and operational alerting

## License

RecoverAI is licensed under the [MIT License](LICENSE).
