# leadflow-ai-crm
**A local-first customer relationship management and sales workflow application with optional LLM-assisted drafting.**

![Python 3.13](https://img.shields.io/badge/Python-3.13-3776AB)
![FastAPI](https://img.shields.io/badge/FastAPI-REST%20API-009688)
![SQLite](https://img.shields.io/badge/SQLite-persistence-07405E)
![Pytest](https://img.shields.io/badge/Pytest-automated%20tests-0A9EDC)
![Docker](https://img.shields.io/badge/Docker-container%20config-2496ED)

LeadFlow brings customer records, sales stages, estimated deal values, follow-up scheduling and message drafting into a single browser-based dashboard. It demonstrates REST API design, relational persistence, input validation, optional external AI integration, and automated quality assurance in a compact application.

The application runs locally with fictional demonstration data and does not require an API key. Live LLM drafting is an optional, explicitly enabled feature.

![LeadFlow dashboard with fictional demonstration data](screenshots/dashboard.png)

## Features

- Create, read, update and delete customer records; search by name, email or company.
- Track five pipeline stages: New, Contacted, Negotiation, Won and Lost.
- Display estimated open pipeline value, won value, conversion rate and due follow-ups.
- Store interaction notes and planned follow-up dates.
- Generate note excerpts and follow-up drafts using deterministic offline templates, or enable optional OpenAI API drafting for a selected customer.
- Explore the documented API using Swagger UI and OpenAPI.
- Validate inputs and reject duplicate email addresses, invalid stages and invalid amounts.
- Persist records in SQLite; store monetary amounts as integer cents to avoid floating-point rounding in storage.

## Technology stack

| Layer | Technology |
|---|---|
| Backend | Python, FastAPI, Pydantic, Uvicorn |
| Persistence | SQLite, SQLAlchemy 2.0 ORM |
| Frontend | HTML, CSS, vanilla JavaScript; no frontend build step |
| Optional AI | OpenAI Chat Completions API via HTTPX |
| QA | Pytest, FastAPI TestClient, pytest-cov; optional Playwright browser smoke test |
| Build automation | Docker, Docker Compose, GitHub Actions workflow |

## Architecture

```mermaid
flowchart TD
    UI[Browser dashboard] -->|JSON over HTTP| API[FastAPI routes and validation]
    API --> CRUD[Customer and analytics services]
    CRUD --> ORM[SQLAlchemy ORM]
    ORM --> DB[(SQLite)]
    API --> AI[Drafting service]
    AI --> Templates[Offline templates]
    AI -->|Explicit opt-in and API key| LLM[OpenAI API]
    Tests[Pytest and browser smoke test] -. validate .-> API
    CI[GitHub Actions configuration] -. runs .-> Tests
```

The browser and REST API are served by one FastAPI process. A separate database/service layer isolates persistence, and a drafting adapter isolates the external provider. The server holds the API key; it is never exposed to the browser.

## Quick start (Windows PowerShell)

Requirements: Python 3.13 and a browser. The following commands assume that Python's Windows launcher (`py`) is available.

```powershell
git clone https://github.com/MoamenHaj/leadflow-ai-crm.git
cd leadflow-ai-crm
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.\.venv\Scripts\python.exe -m backend.seed
.\.venv\Scripts\python.exe -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

If using the downloaded ZIP, extract it and open PowerShell in the extracted `leadflow-ai-crm` folder; skip the clone and `cd` commands. If `py` is unavailable, use an installed Python 3.13 executable.

Open:

- **Dashboard:** http://127.0.0.1:8000/
- **Interactive API:** http://127.0.0.1:8000/docs
- **Health endpoint:** http://127.0.0.1:8000/health

The seed command inserts eight fictional customers and can be rerun safely (existing emails are skipped). Omit it for an empty database. The SQLite file `leadflow.db` is generated locally and excluded from version control. Stop the server with `Ctrl+C`.

### macOS/Linux

```bash
python3.13 -m venv .venv
.venv/bin/python -m pip install -r requirements-dev.txt
.venv/bin/python -m backend.seed
.venv/bin/python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

## Optional live AI

By default, the assistant produces clearly labeled deterministic offline template drafts; it does not call an AI model. To enable live drafting, copy `.env.example` to `.env` and set your own `OPENAI_API_KEY` and an available `OPENAI_MODEL`. Never commit the `.env` file.

```powershell
Copy-Item .env.example .env
# Edit .env locally, then restart the application:
.\.venv\Scripts\python.exe -m uvicorn backend.main:app --host 127.0.0.1 --port 8000 --env-file .env
```

Select a customer, explicitly opt in to external processing, and click **Summarize notes** or **Draft follow-up**. The provider receives the selected customer's name, stage and notes, not their email address as a separate field. Notes may themselves contain sensitive information, so use only fictional or approved data. Outputs are drafts that need review; no messages are sent automatically. Live requests may incur provider charges. An unavailable provider returns a controlled error, rather than silently labeling a template as AI output.

![Drafting assistant in offline template mode](screenshots/assistant.png)

## API reference

| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | Process health |
| GET | `/customers?search=&stage=` | Search/filter customer records |
| GET | `/customers/{id}` | Retrieve one record |
| POST | `/customers` | Create a customer (201) |
| PUT | `/customers/{id}` | Replace customer details |
| DELETE | `/customers/{id}` | Delete a record (204) |
| GET | `/analytics` | Pipeline and follow-up aggregates |
| GET | `/ai/status` | Whether live AI is configured |
| POST | `/ai/summarize` | Generate note summary or excerpt |
| POST | `/ai/follow-up` | Generate follow-up draft |

Example request using Swagger UI, `POST /customers`:

```json
{
  "name": "Alex Example",
  "email": "alex.new@example.com",
  "company": "Example Studio",
  "stage": "New",
  "value_cents": 250000,
  "notes": "Requested a product demo.",
  "follow_up": null
}
```

A drafting request uses `{"customer_id": 1, "allow_external": false}`. `allow_external` defaults to false.

**Analytics definitions:** open pipeline value sums New, Contacted and Negotiation estimates. Won value sums Won estimates. Conversion rate is Won / all customer records × 100 (zero when empty). Due follow-ups are open records with a scheduled date on or before the server's current date. Values are estimates, not actual booked revenue.

## Quality assurance

Run from the project directory:

```powershell
.\.venv\Scripts\python.exe -m pytest -q --cov=backend --cov-report=term-missing
```

Initial local verification on Python 3.13.5: **26 automated tests passed; 99% backend statement coverage**. Tests use isolated temporary/in-memory databases and mocked external provider responses. Coverage is statement coverage of the backend package, not full application, browser or branch coverage.

Test scenarios cover CRUD, duplicate emails, input validation, filtering, persistence, analytics, follow-up scheduling, offline drafting, external AI opt-in and mocked provider error handling.

The optional browser smoke script exercises the real HTML/CSS/JavaScript and FastAPI application via an in-process test transport (not a network end-to-end test). It checks CRUD, search, drafting and mobile overflow, and generates screenshots.

```powershell
.\.venv\Scripts\python.exe -m pip install playwright
.\.venv\Scripts\python.exe -m playwright install chromium
.\.venv\Scripts\python.exe -m scripts.browser_smoke
```

The browser smoke script passed during initial verification. The GitHub Actions workflow is configured to install dependencies, run the backend test suite with coverage, and build the Docker image on pushes and pull requests. Hosted workflow execution and Docker build have not been verified in the development environment.

## Docker (optional)

With Docker Desktop or Docker Engine and Compose installed:

```bash
docker compose up --build -d
docker compose exec leadflow python -m backend.seed
```

Open http://127.0.0.1:8000/. The named volume persists the database. To stop the container without deleting records, run `docker compose down`.

The Compose configuration binds the port to localhost only. Optional AI environment variables can be set in a local `.env`. Docker configuration is included but has not been run in the initial development environment.

## Repository structure

```text
leadflow-ai-crm/
├── backend/                 # FastAPI, schemas, ORM, services, demo seed
├── frontend/                # HTML, CSS, JavaScript dashboard
├── tests/                   # API and AI adapter tests
├── scripts/browser_smoke.py # Optional browser QA
├── screenshots/             # Real UI captures with fictional data
├── .github/workflows/ci.yml # CI configuration
├── .env.example
├── .gitignore
├── .dockerignore
├── Dockerfile
├── compose.yaml
├── requirements.txt
├── requirements-dev.txt
├── pyproject.toml
└── README.md
```

## Scope and next steps

This is a single-user, local portfolio demo, not a production SaaS or a secure multi-tenant CRM. It does not implement login, authorization, rate limiting, email delivery, database migrations or hosted deployment. Do not expose it publicly or store real customer information. A production version should add authenticated access, per-user authorization, migrations, audit logging, secrets management, privacy controls and deployment hardening.
