# TrustMesh-AI

**Identity, organizations and role-based access for a multi-tenant FastAPI backend.**

TrustMesh-AI is the access-control foundation for a planned AI knowledge platform. Before an AI system can search an organization's documents, something has to answer "who is asking, and what may they see?" That is the part built here.

> **There are no AI features in this repository yet.** Retrieval, RAG and agents are planned, not implemented.

**Stack:** Python 3.11 · FastAPI · PostgreSQL 17 · SQLAlchemy 2 (async) · Alembic · PyJWT · Argon2 · pytest

## What it does

- **Authentication:** registration and login, Argon2 password hashing, and JWT access tokens. Expired, tampered and wrongly signed tokens are rejected.
- **Organizations:** the creator becomes the owner automatically, and duplicate memberships are refused.
- **Roles:** `owner`, `admin`, `member` and `viewer`, enforced by reusable FastAPI dependencies.

```mermaid
flowchart LR
    R["Request"] --> T{"Valid JWT?"}
    T -->|"no"| E1["401"]
    T -->|"yes"| M{"Member of the<br/>organization?"}
    M -->|"no"| E2["403"]
    M -->|"yes"| P{"Role allowed?"}
    P -->|"no"| E3["403"]
    P -->|"yes"| S["Service"] --> Repo["Repository"] --> DB[("PostgreSQL")]
```

Routes declare the permission they need instead of checking it inline:

```python
admin_or_owner_dependency = Depends(
    require_organization_role(
        OrganizationRole.OWNER,
        OrganizationRole.ADMIN,
    )
)
```

## API

All routes are under `/api/v1`, except `/health`. Interactive docs are at `/docs`.

| Method | Route | Who can call it |
|---|---|---|
| `POST` | `/users` | Anyone (registration) |
| `POST` | `/auth/login` | Anyone |
| `GET` | `/users/me` | Signed-in user |
| `GET` | `/users/{id}`, `/users/by-email/{email}` | Anyone ⚠️ see [limitations](#limitations) |
| `POST` | `/organizations` | Signed-in user |
| `GET` | `/organizations/{id}` | Any signed-in user |
| `POST` | `/organizations/{id}/members` | Owner or admin |
| `GET` | `/organizations/{id}/members`, `/members/{user_id}` | Members |

## Run it locally

You need Python 3.11 or 3.12, and Docker.

```bash
git clone https://github.com/arifxlab/TrustMesh-AI.git
cd TrustMesh-AI
python -m venv .venv
```

**Windows (PowerShell)**

```powershell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt argon2-cffi PyJWT email-validator
Copy-Item .env.example .env
```

**Linux and macOS.** `requirements.txt` was exported on Windows as UTF-16 and includes `pywin32`, so convert it first:

```bash
source .venv/bin/activate
iconv -f utf-16 -t utf-8 requirements.txt | grep -vi pywin32 > /tmp/requirements.txt
pip install -r /tmp/requirements.txt argon2-cffi PyJWT email-validator
cp .env.example .env
```

`argon2-cffi`, `PyJWT` and `email-validator` are listed explicitly because the requirements file does not include them.

**Then, on any platform**, set `JWT_SECRET_KEY` in `.env` and start the service:

```bash
python -c "import secrets; print(secrets.token_hex(32))"   # paste into JWT_SECRET_KEY
docker compose up -d
alembic upgrade head
uvicorn app.main:app --reload
```

| Variable | Notes |
|---|---|
| `JWT_SECRET_KEY` | **Required.** It has no usable default |
| `JWT_ACCESS_TOKEN_EXPIRE_MINUTES` | Defaults to `30` |
| `DATABASE_URL` | Matches the Compose service |
| `REDIS_URL`, `QDRANT_URL`, `QDRANT_COLLECTION` | Reserved for planned features; not used by the code yet |

## Tests

```bash
pytest                 # needs PostgreSQL running, with migrations applied
ruff check .
mypy app
```

Last verified December 2026 from a clean checkout in a Linux container: 81 passed, Ruff clean, mypy strict clean.

## Project layout

```text
app/
├── api/             Routes
├── authorization/   Role definitions
├── dependencies/    Current user, membership and role checks
├── services/        Business logic
├── repositories/    Database access
├── models/          SQLAlchemy models
├── schemas/         Request and response models
└── security.py      Password hashing and tokens
```

## Limitations

- `GET /users/{id}` and `GET /users/by-email/{email}` do not require a token and return the user's email. They need protecting before any real deployment.
- `GET /organizations/{id}` checks for a valid token but not for membership.
- There are no refresh tokens, token revocation, email verification or rate limiting.

## Roadmap

1. Close the access gaps above.
2. Organization-scoped document ingestion with background processing.
3. Vector search and RAG that respects membership and roles.
