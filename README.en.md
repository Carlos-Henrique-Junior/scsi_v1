# SCSI — Insurance Brokerage Management System

Management system for an insurance brokerage, written in Django. The repository contains
the full application, the product document that serves as the single source of truth
(`PRD.md`) and the technical documentation under `docs/`.

## Stack

- Python 3.13 and Django 6
- PostgreSQL
- Celery with RabbitMQ
- LangChain and LangGraph for the AI agents
- Docker and Docker Compose

The stack is declared in `PRD.md`; this README adds nothing to it.

## Structure

```
scsi_v1/
├── PRD.md                 # single source of truth for the product
├── docs/                  # architecture, domain model, deploy, env vars, backup
├── manage.py
├── Dockerfile
├── docker-compose.yml
├── accounts/              # users, roles and brokerages
├── ai_agents/             # AI agents
├── base/                  # shared models and utilities
├── claims/                # claims
├── clients/               # clients
├── commissions/           # commissions
├── core/                  # core rules
├── crm/                   # relationship management
├── dashboard/             # dashboards
├── design_system/         # interface components
├── documents/             # documents and attachments
├── insurance/             # policies
├── insurers/              # insurers
├── monitoring/            # application observability
├── notifications/         # notices and messaging
├── partners/              # partners
├── reports/               # reports
└── scripts/               # auxiliary routines
```

Each application folder follows the Django pattern: `models.py`, `views.py`, `forms.py`,
`admin.py`, `urls.py`, `migrations/` and `tests.py`.

## Running it

With Docker Compose:

```bash
cp .env.example .env      # fill in the variables
docker compose up --build
```

Without Docker:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

## Documentation

| File | Content |
|---|---|
| `PRD.md` | product, scope, personas, journeys, architecture and acceptance criteria |
| `docs/architecture.md` | application architecture |
| `docs/domain-model.md` | domain model |
| `docs/ai-agents.md` | AI agents |
| `docs/celery-tasks.md` | asynchronous tasks |
| `docs/env-vars.md` | environment variables |
| `docs/deploy.md` | deployment |
| `docs/backup.md` | backup |

## Tests

Tests live in `tests.py` inside each application, with 15 test files in the repository.
Run them with:

```bash
python manage.py test
```
