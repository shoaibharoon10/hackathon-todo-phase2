# Implementation Plan: Backend Task API

**Branch**: `002-backend-task-api` | **Date**: 2026-02-12 | **Spec**: [spec.md](spec.md)
**Input**: Feature specification from `/specs/002-backend-task-api/spec.md`

## Summary

Build a Python FastAPI backend that provides JWT-authenticated CRUD endpoints for tasks, connecting to Neon Serverless PostgreSQL via SQLModel. The backend verifies Better Auth–issued JWTs using a shared HS256 secret, extracts `user_id` from the `sub` claim, and enforces strict user isolation on all database queries. Six REST endpoints under `/api/tasks` handle full task lifecycle with filtering, sorting, and validation.

## Technical Context

**Language/Version**: Python 3.11+
**Primary Dependencies**: FastAPI 0.115+, SQLModel 0.0.22+, PyJWT 2.9+, python-dotenv, uvicorn
**Storage**: Neon Serverless PostgreSQL via `DATABASE_URL` env var (SSL required)
**Testing**: Manual curl tests with JWT tokens from frontend; integration tests via browser
**Target Platform**: Linux/Windows server, localhost:8000
**Project Type**: Web application (backend only — frontend already complete)
**Performance Goals**: <500ms per CRUD operation, <100ms for 401 rejection
**Constraints**: Stateless auth (no session DB calls), user isolation on every query
**Scale/Scope**: Single-user to multi-user hackathon demo, ~100 tasks per user

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Status | Notes |
|-----------|--------|-------|
| I. Spec-First Development | PASS | Spec created first at specs/002-backend-task-api/spec.md |
| II. User Isolation & Security First | PASS | Every query filters by `user_id` from JWT `sub` claim |
| III. Stateless JWT Authentication | PASS | PyJWT HS256 verification, no session DB calls for auth |
| IV. Immutable Technology Stack | PASS | FastAPI + SQLModel + Neon PostgreSQL as specified |
| V. API-First Design | PARTIAL | Endpoints use `/api/tasks` (JWT-only user ID) instead of `/api/{user_id}/tasks`. See Endpoint Contract Note in spec. User explicitly requested this pattern. |
| VI. Quality & Responsiveness | PASS | HTTPException for all errors, filtering/sorting supported |

**Gate Result**: PASS (Principle V deviation documented and justified by user requirement)

## Architecture

### Data Flow

```
Frontend (localhost:3000)
  │
  │  HTTP request with Authorization: Bearer <jwt-token>
  ▼
FastAPI (localhost:8000)
  │
  ├── CORSMiddleware (allow localhost:3000)
  │
  ├── get_current_user dependency
  │     ├── Extract "Bearer <token>" from Authorization header
  │     ├── jwt.decode(token, JWT_SECRET, algorithms=["HS256"])
  │     ├── Verify: iss="taskflow-web", aud="taskflow-api"
  │     ├── Extract payload["sub"] as user_id
  │     └── Return user_id (or raise 401)
  │
  ├── Route handler (e.g., GET /api/tasks)
  │     ├── Depends(get_current_user) → user_id
  │     ├── Depends(get_session) → SQLModel Session
  │     ├── Query: SELECT * FROM task WHERE user_id = :user_id
  │     └── Return JSON response
  │
  ▼
Neon PostgreSQL (DATABASE_URL, SSL)
  └── task table (user_id indexed)
```

### JWT Secret Alignment (CRITICAL)

The frontend JWT plugin uses `process.env.JWT_SECRET_KEY` as the signing secret (see `frontend/src/lib/auth.ts:20`). The user requested the backend use `BETTER_AUTH_SECRET`. **For token verification to succeed, both env vars must contain the identical value.** The backend will use an env var named `BETTER_AUTH_SECRET` as the user requested, but the `.env` documentation will emphasize this must match the frontend's `JWT_SECRET_KEY`.

The frontend JWT config also sets:
- `issuer: "taskflow-web"` — backend must verify this
- `audience: "taskflow-api"` — backend must verify this
- `expirationTime: "30m"` — PyJWT handles expiry automatically

## Project Structure

### Documentation (this feature)

```text
specs/002-backend-task-api/
├── plan.md              # This file
├── research.md          # Technology decisions
├── data-model.md        # SQLModel schema definition
├── quickstart.md        # Backend setup guide
├── contracts/
│   └── api-endpoints.md # REST API contract
└── tasks.md             # Task breakdown (created by /sp.tasks)
```

### Source Code

```text
backend/
├── main.py              # FastAPI app, CORS, router mounting, startup events
├── db.py                # SQLModel engine, get_session dependency
├── models.py            # Task SQLModel class, Pydantic request/response schemas
├── auth.py              # JWT verification dependency (get_current_user)
├── routes/
│   ├── __init__.py      # Package init
│   └── tasks.py         # APIRouter with all 6 task endpoints
├── .env                 # Environment variables (gitignored)
├── .env.example         # Template with placeholder values
├── requirements.txt     # Python dependencies
└── .gitignore           # Python-specific ignores
```

**Structure Decision**: Flat module structure under `backend/` with a single `routes/` package. No deep nesting — the backend is small enough that a single router file handles all endpoints. Models and Pydantic schemas coexist in `models.py` to avoid unnecessary file proliferation.

## Design Decisions

### D1: Flat models.py (SQLModel + Pydantic in one file)

SQLModel classes serve as both ORM models and Pydantic schemas. Request/response models (TaskCreate, TaskUpdate, TaskRead) are Pydantic `BaseModel` subclasses in the same file. This avoids import cycles and keeps the codebase under 10 files.

### D2: No FK constraint to Better Auth users table

Better Auth manages its own `user` table with a schema that may differ across versions. The `task.user_id` column stores the Better Auth user ID as a string without a database-level foreign key constraint. User isolation is enforced at the application layer by always filtering `WHERE user_id = <jwt_sub>`.

### D3: pool_pre_ping for Neon Serverless

Neon Serverless PostgreSQL may close idle connections. The SQLAlchemy engine is configured with `pool_pre_ping=True` to detect stale connections before use, preventing `connection closed` errors.

### D4: Toggle endpoint uses PATCH semantics

`PATCH /api/tasks/{task_id}/complete` toggles the `completed` field (flips true↔false). This matches the frontend's `toggleTask` API call. The toggle is idempotent per call — calling it twice returns the task to its original state.

### D5: 404 for unauthorized task access (no 403)

When User A tries to access User B's task, the response is 404 (not 403). This prevents information leakage — the attacker cannot distinguish between "task doesn't exist" and "task exists but you don't own it."

## Risk Mitigation

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| JWT secret mismatch between frontend and backend | Medium | High (all auth fails) | Document alignment requirement; verify with test token on first run |
| Neon connection drops (serverless cold start) | Medium | Medium (request fails) | `pool_pre_ping=True`, connection pool settings |
| CORS blocking frontend requests | Low | High (app broken) | Explicit CORSMiddleware with `http://localhost:3000` |
| Better Auth JWT payload structure differs from expected | Low | High (auth fails) | Verify `sub` claim exists; log decoded payload on first test |
| SQLModel `create_all` conflicts with existing Better Auth tables | Low | Medium (startup fails) | Only create `task` table; don't touch Better Auth tables |

## Dependencies & Setup

### Python Packages (requirements.txt)

```
fastapi>=0.115.0
uvicorn[standard]>=0.32.0
sqlmodel>=0.0.22
pyjwt>=2.9.0
python-dotenv>=1.0.0
psycopg2-binary>=2.9.0
```

Note: `psycopg2-binary` is the PostgreSQL driver needed by SQLAlchemy/SQLModel for Neon connections.

### Environment Variables (.env)

```
DATABASE_URL=postgresql://neondb_owner:npg_Jp6cChuN2zOX@ep-broad-silence-adxknzek-pooler.c-2.us-east-1.aws.neon.tech/neondb?sslmode=require
BETTER_AUTH_SECRET=eRhgsA9YInDX40cJkfnaOSQ8tnukNfNv
```

**CRITICAL**: `BETTER_AUTH_SECRET` MUST match the frontend's `JWT_SECRET_KEY` value for token verification to work.

## Complexity Tracking

No constitution violations requiring justification. The Principle V deviation (API path) is documented in the spec's Endpoint Contract Note and accepted per user request.
