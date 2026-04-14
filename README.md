# Job Application Tracker API

A clean, solo-built FastAPI + PostgreSQL backend for tracking job applications through their lifecycle — companies, applications, statuses, interviews, and notes.

**100% my work.** Python backend, designed schema, built API.

## Tech Stack
- **Python 3.11**
- **FastAPI** (async, auto OpenAPI docs)
- **SQLAlchemy 2** (ORM)
- **PostgreSQL 15+**
- **Pydantic v2** (validation)
- **Alembic** (migrations)
- **Docker + docker-compose** (local dev)

## What I Built
- FastAPI service with modular routers (applications, companies, interviews)
- PostgreSQL schema (Application, Company, Interview tables with relationships)
- SQLAlchemy 2 models and Pydantic v2 schemas
- CRUD endpoints with filtering (by status, company, date range)
- Alembic migration setup
- Dockerfile + docker-compose for one-command local setup

## Key Features
- Track applications: company, role, status (applied, interviewing, offer, rejected, accepted), applied date, notes
- Manage companies and multiple applications per company
- Record interview rounds per application with date, type, and notes
- Filter applications by status, company, and date
- Interactive API docs at `/docs` (Swagger) and `/redoc`

## API Endpoints
| Method | Path | Description |
|--------|------|-------------|
| GET    | `/health` | Health check |
| POST   | `/companies` | Create a company |
| GET    | `/companies` | List companies |
| GET    | `/companies/{id}` | Get a company |
| POST   | `/applications` | Create an application |
| GET    | `/applications` | List applications (filters: `status`, `company_id`) |
| GET    | `/applications/{id}` | Get an application |
| PATCH  | `/applications/{id}` | Update status or fields |
| DELETE | `/applications/{id}` | Delete an application |
| POST   | `/applications/{id}/interviews` | Add interview to an application |
| GET    | `/applications/{id}/interviews` | List interviews for an application |

## How to Run

### Option 1 — Docker (recommended)
```bash
docker compose up --build
```
API: http://localhost:8000 · Docs: http://localhost:8000/docs

### Option 2 — Local
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export DATABASE_URL=postgresql+psycopg://postgres:postgres@localhost:5432/jobtracker
alembic upgrade head
uvicorn app.main:app --reload
```

## Project Structure
```
app/
  main.py          FastAPI app + router registration
  database.py      SQLAlchemy engine + session
  models.py        SQLAlchemy models (Company, Application, Interview)
  schemas.py       Pydantic v2 schemas
  routers/
    companies.py
    applications.py
    interviews.py
alembic/           Migrations
docker-compose.yml
Dockerfile
requirements.txt
```

## License
MIT
