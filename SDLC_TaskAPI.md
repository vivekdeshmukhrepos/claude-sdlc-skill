# Task Management REST API — Multi-Agent SDLC Report

> **Team:** Product Manager · System Architect · Developer · QA Engineer (pending) · DevOps Engineer (pending)
> **Date:** 2026-02-27 · **Project:** Greenfield REST API — Task Management

---

# Phase 1 — Product Manager: Requirements Document

**Version:** 1.0 | **Status:** Complete

---

## 1. Project Overview


The Task Management API is a RESTful backend service that enables individuals and small teams to organize, track, and collaborate on work items. The API provides a structured way to create and manage tasks within projects, assign due dates and priorities, and filter work by various attributes. It is designed to serve as the backbone for web and mobile client applications, third-party integrations, and automation workflows. The v1 API focuses on single-user and small-team use cases, delivering core CRUD operations, project-based organization, JWT-secured authentication, and robust filtering and pagination.

---

## 2. Goals and Non-Goals

### Goals

| # | Goal | Success Metric |
|---|------|----------------|
| G-01 | Fully authenticated, secure API behind JWT-based access control | Zero unauthenticated endpoints (except register/login) pass security review |
| G-02 | Complete task lifecycle management with project-based organization | All task CRUD operations function correctly with ownership enforcement |
| G-03 | Expressive filtering, sorting, and cursor-based pagination | Handles 10,000+ tasks per user without degraded response times |
| G-04 | Strict input validation with consistent, machine-readable error responses | 100% of error responses conform to defined error schema |
| G-05 | Stable, versioned, documented API | Ships with OpenAPI 3.1 spec and Postman collection |

### Non-Goals (v1 Out of Scope)

| # | Non-Goal | Rationale |
|---|----------|-----------|
| NG-01 | Real-time collaboration (WebSockets, live presence) | Deferred to v2 |
| NG-02 | File and attachment storage | Requires blob storage infrastructure beyond v1 scope |
| NG-03 | Role-based access control (RBAC) within teams | Ownership-based auth sufficient for v1 |

---

## 3. User Stories

| ID | Story | Priority |
|----|-------|----------|
| US-01 | As a new user, I want to register with email and password so I can securely access my tasks. | Must Have |
| US-02 | As a registered user, I want to log in and receive an access token so I can authenticate subsequent requests. | Must Have |
| US-03 | As an authenticated user, I want to create a project with a name and description to group related tasks. | Must Have |
| US-04 | As an authenticated user, I want to create a task inside a project with title, description, due date, and priority. | Must Have |
| US-05 | As an authenticated user, I want to update any field on a task I own. | Must Have |
| US-06 | As an authenticated user, I want to mark a task as complete to track progress. | Must Have |
| US-07 | As an authenticated user, I want to filter tasks by project, priority, status, and due date range. | Must Have |
| US-08 | As an authenticated user, I want paginated task responses for client performance. | Must Have |
| US-09 | As an authenticated user, I want to update my display name and change my password. | Should Have |
| US-10 | As an authenticated user, I want to delete a project and cascade-delete all its tasks. | Must Have |

---

## 4. Functional Requirements

### Authentication (FR-01 – FR-06)

- **FR-01** — `POST /auth/register`: accepts email + password, validates, creates user, returns user object (no password hash).
- **FR-02** — `POST /auth/login`: verifies credentials, returns signed JWT access token + refresh token.
- **FR-03** — Access tokens expire after 15 minutes. `POST /auth/refresh` accepts a valid refresh token and issues a new access token.
- **FR-04** — `POST /auth/logout` invalidates the caller's refresh token server-side.
- **FR-05** — All endpoints outside `/auth/register` and `/auth/login` require a valid JWT `Bearer` token. Invalid → `401 Unauthorized`.
- **FR-06** — Users can only access resources they own. Cross-user access → `403 Forbidden`.

### Task Management (FR-07 – FR-14)

- **FR-07** — `POST /tasks`: fields: `title` (required, 1-255 chars), `description` (optional, max 5000), `project_id` (required UUID), `due_date` (ISO 8601), `priority` (low/medium/high/urgent, default medium).
- **FR-08** — `GET /tasks/:id`: returns all fields including computed `is_overdue` and `created_at`.
- **FR-09** — `PATCH /tasks/:id`: all fields individually patchable. Owner only.
- **FR-10** — `PATCH /tasks/:id/complete`: toggles completion. Sets `completed_at` to UTC now on complete, `null` on reopen.
- **FR-11** — `DELETE /tasks/:id`: soft delete via `deleted_at` timestamp. Soft-deleted tasks excluded from all queries.
- **FR-12** — `GET /tasks`: filter params: `project_id`, `priority`, `status` (open/completed/overdue), `due_before`, `due_after`, `q` (text search).
- **FR-13** — Sorting via `sort_by` (due_date, priority, created_at, title) + `sort_order` (asc/desc). Default: `created_at desc`.
- **FR-14** — Cursor-based pagination: `limit` (max 100, default 20) + `cursor`. Response includes `next_cursor` (null when no more pages).

### Project Management (FR-15 – FR-19)

- **FR-15** — `POST /projects`: `name` (required, 1-100 chars), `description` (optional, max 1000 chars).
- **FR-16** — `GET /projects`: lists caller's projects with `task_count` (open tasks only).
- **FR-17** — `PATCH /projects/:id`: update `name` and `description`.
- **FR-18** — `DELETE /projects/:id`: cascades to soft-delete all tasks. Response includes count of tasks affected.
- **FR-19** — Project name unique per user. Duplicate → `409 Conflict`.

### User Account (FR-20 – FR-22)

- **FR-20** — `GET /users/me`: returns `id`, `email`, `display_name`, `created_at`.
- **FR-21** — `PATCH /users/me`: update `display_name`.
- **FR-22** — `PATCH /users/me/password`: requires current password + new password (min 8 chars, 1 uppercase, 1 digit, 1 special char).

---

## 5. Non-Functional Requirements

| ID | Requirement |
|----|-------------|
| NFR-01 | p95 response time < 200ms (reads), < 400ms (writes) at 100 concurrent users |
| NFR-02 | 99.9% monthly uptime target |
| NFR-03 | RS256 JWT signing. Tokens include `sub`, `iat`, `exp`, `jti`. Private keys never in code. |
| NFR-04 | Rate limiting: 10 req/min/IP (unauth), 300 req/min/user (auth). Headers: `X-RateLimit-Limit/Remaining/Reset`. Exceeded → `429`. |
| NFR-05 | All input validated before any DB operation. Validation errors → `400` with per-field details. |
| NFR-06 | Multi-record writes (cascade delete) execute in a single DB transaction. |
| NFR-07 | Stateless API — no server-side session state. Horizontally scalable. |
| NFR-08 | Consistent error schema: `{ error: { code, message, details?, request_id } }` |
| NFR-09 | URL versioning: all endpoints under `/v1/`. Breaking changes under new version prefix. |
| NFR-10 | Structured JSON logs to stdout: timestamp, method, path, status, response_time_ms, user_id, request_id. |

---

## 6. API Scope Summary

### v1 Endpoint Inventory

```
POST    /v1/auth/register
POST    /v1/auth/login
POST    /v1/auth/refresh
POST    /v1/auth/logout

GET     /v1/tasks
POST    /v1/tasks
GET     /v1/tasks/{id}
PATCH   /v1/tasks/{id}
DELETE  /v1/tasks/{id}
PATCH   /v1/tasks/{id}/complete

GET     /v1/projects
POST    /v1/projects
GET     /v1/projects/{id}
PATCH   /v1/projects/{id}
DELETE  /v1/projects/{id}

GET     /v1/users/me
PATCH   /v1/users/me
PATCH   /v1/users/me/password
```

### v1 vs Future Scope

| Capability | v1 | v2+ |
|------------|-----|-----|
| JWT authentication | ✅ | — |
| Task and project CRUD | ✅ | — |
| Filtering and pagination | ✅ | — |
| User profile management | ✅ | — |
| File attachments | ❌ | v2 |
| Task comments / activity feed | ❌ | v2 |
| Team membership + RBAC | ❌ | v2 |
| Real-time updates (WebSocket) | ❌ | v2 |
| Recurring tasks | ❌ | v2 |
| Third-party OAuth | ❌ | v2 |
| Webhook subscriptions | ❌ | v3 |

---

## 7. Acceptance Criteria

### Authentication

| ID | Criterion |
|----|-----------|
| AC-AUTH-01 | Register with valid unique email → `201`. Same email again → `409`. |
| AC-AUTH-02 | Valid login → access token (expires in 15 min) + refresh token. Expired access token → `401`. |
| AC-AUTH-03 | After logout, refresh token invalidated. Subsequent refresh → `401`. |

### Task Management

| ID | Criterion |
|----|-----------|
| AC-TASK-01 | Create task with valid project_id → `201` with all fields + `is_overdue: false`. Foreign project → `403`. |
| AC-TASK-02 | `GET /tasks?status=overdue` returns only past-due, incomplete tasks. |
| AC-TASK-03 | Complete toggle: open → sets `completed_at`; second call → clears `completed_at`. |

### Project Management

| ID | Criterion |
|----|-----------|
| AC-PROJ-01 | Delete project → `200` with `tasks_deleted: N`. Tasks absent from `GET /tasks`. |
| AC-PROJ-02 | Duplicate project name (same user) → `409`. Same name (different user) → `201`. |
| AC-PROJ-03 | `GET /projects` includes `task_count` (open tasks only). |

### Filtering and Pagination

| ID | Criterion |
|----|-----------|
| AC-PAGE-01 | `limit=5` returns 5 tasks + non-null `next_cursor` if more exist. Following cursor returns next page with no duplicates. |
| AC-PAGE-02 | Combining `project_id`, `priority=high`, `due_before` returns only tasks matching all three. |
| AC-PAGE-03 | `q=meeting` case-insensitively matches title and description; excludes soft-deleted tasks. |

### Non-Functional

| ID | Criterion |
|----|-----------|
| AC-NFR-01 | p95 < 200ms for `GET /tasks` at 100 concurrent users (k6 load test). |
| AC-NFR-02 | Exceeded rate limit → `429` with all three `X-RateLimit-*` headers. |
| AC-NFR-03 | All error responses contain `error.code`, `error.message`, `error.request_id`. No stack traces in responses. |

---

---

# Phase 2 — System Architect: Technical Architecture

---

## 1. Tech Stack

| Layer | Technology | Version | Justification |
|---|---|---|---|
| Runtime / Language | Node.js (TypeScript) | Node 22 LTS / TS 5.4 | LTS stability, excellent async I/O, TypeScript eliminates runtime type errors |
| Web Framework | Fastify | 4.x | Schema-first design, native Zod integration, ~2x Express throughput |
| ORM / Query Builder | Drizzle ORM | 0.30.x | TypeScript-first, zero runtime overhead, generates raw SQL, schema = migration source |
| Database | PostgreSQL | 16.x | Full-text search, partial indexes, cursor pagination via keyset ordering |
| Cache / Rate Limit Store | Redis (Valkey 7.x) | 7.x | Atomic Lua scripts for rate limiting, sub-ms JTI blocklist, TTL for token expiry |
| Auth | jose | 5.x | RS256 with WebCrypto API, maintained by OpenID Foundation |
| Validation | Zod | 3.x | Parse + validate simultaneously, shared between routes and OpenAPI generation |
| Testing | Vitest + Supertest | Vitest 1.x / Supertest 6.x | Native TypeScript, no transpilation overhead, HTTP-layer integration tests |
| API Documentation | @fastify/swagger + swagger-ui | 8.x / 4.x | Auto-generates OpenAPI 3.1 from Fastify route schemas |
| Containerization | Docker + Docker Compose | Docker 25.x / Compose v2 | Multi-stage builds (~150MB images), full dev environment in one Compose file |
| Process Manager | Docker (prod) / tsx (dev) | tsx 4.x | Docker restart policy in prod; tsx --watch for hot-reload in dev |

---

## 2. Project Directory Structure

```
task-api/
├── .github/
│   └── workflows/
│       ├── ci.yml                  # lint, type-check, test on PR
│       └── deploy.yml              # build & push Docker image on main
├── docker/
│   ├── Dockerfile                  # multi-stage production build
│   └── Dockerfile.dev              # development image with tsx watch
├── docker-compose.yml              # local dev: app + postgres + redis
├── docker-compose.test.yml         # isolated test environment
├── .env.example
├── package.json
├── tsconfig.json
├── vitest.config.ts
├── drizzle.config.ts
│
├── keys/                           # gitignored RSA key pair (dev only)
│   ├── private.pem
│   └── public.pem
│
├── src/
│   ├── main.ts
│   ├── app.ts
│   ├── config/
│   │   └── env.ts
│   ├── plugins/
│   │   ├── sensible.ts
│   │   ├── cors.ts
│   │   ├── jwt.ts
│   │   ├── redis.ts
│   │   ├── postgres.ts
│   │   ├── rate-limit.ts
│   │   ├── request-id.ts
│   │   └── swagger.ts
│   ├── middleware/
│   │   ├── authenticate.ts
│   │   └── error-handler.ts
│   ├── modules/
│   │   ├── auth/
│   │   │   ├── auth.routes.ts
│   │   │   ├── auth.controller.ts
│   │   │   ├── auth.service.ts
│   │   │   ├── auth.repository.ts
│   │   │   └── auth.schema.ts
│   │   ├── tasks/
│   │   │   ├── tasks.routes.ts
│   │   │   ├── tasks.controller.ts
│   │   │   ├── tasks.service.ts
│   │   │   ├── tasks.repository.ts
│   │   │   └── tasks.schema.ts
│   │   ├── projects/
│   │   │   ├── projects.routes.ts
│   │   │   ├── projects.controller.ts
│   │   │   ├── projects.service.ts
│   │   │   ├── projects.repository.ts
│   │   │   └── projects.schema.ts
│   │   └── users/
│   │       ├── users.routes.ts
│   │       ├── users.controller.ts
│   │       ├── users.service.ts
│   │       ├── users.repository.ts
│   │       └── users.schema.ts
│   ├── db/
│   │   ├── schema/
│   │   │   ├── index.ts
│   │   │   ├── users.ts
│   │   │   ├── refresh-tokens.ts
│   │   │   ├── projects.ts
│   │   │   └── tasks.ts
│   │   ├── migrations/
│   │   │   └── 0001_initial.sql
│   │   └── client.ts
│   ├── lib/
│   │   ├── cursor.ts
│   │   ├── password.ts
│   │   ├── logger.ts
│   │   └── errors.ts
│   └── types/
│       ├── fastify.d.ts
│       └── common.ts
│
└── tests/
    ├── integration/
    │   ├── auth.test.ts
    │   ├── tasks.test.ts
    │   ├── projects.test.ts
    │   └── users.test.ts
    ├── unit/
    │   ├── cursor.test.ts
    │   ├── password.test.ts
    │   └── rate-limit.test.ts
    └── helpers/
        ├── setup.ts
        └── factories.ts
```

---

## 3. Database Schema (DDL)

```sql
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
CREATE EXTENSION IF NOT EXISTS "pg_trgm";

CREATE TYPE task_priority AS ENUM ('low', 'medium', 'high', 'urgent');
CREATE TYPE task_status   AS ENUM ('todo', 'in_progress', 'done', 'cancelled');

-- USERS
CREATE TABLE users (
    id              UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    email           TEXT        NOT NULL,
    email_verified  BOOLEAN     NOT NULL DEFAULT false,
    password_hash   TEXT        NOT NULL,
    display_name    TEXT        NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT users_email_length CHECK (char_length(email) <= 254),
    CONSTRAINT users_name_length  CHECK (char_length(display_name) BETWEEN 1 AND 100)
);
CREATE UNIQUE INDEX idx_users_email ON users (lower(email));
CREATE INDEX idx_users_created_at ON users (created_at DESC);

-- REFRESH TOKENS
CREATE TABLE refresh_tokens (
    id          UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     UUID        NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    token_hash  TEXT        NOT NULL,               -- SHA-256 of raw token
    family      UUID        NOT NULL DEFAULT gen_random_uuid(),
    expires_at  TIMESTAMPTZ NOT NULL,
    revoked_at  TIMESTAMPTZ,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    replaced_by UUID        REFERENCES refresh_tokens (id),
    user_agent  TEXT,
    ip_address  INET,
    CONSTRAINT refresh_tokens_hash_length CHECK (char_length(token_hash) = 64)
);
CREATE UNIQUE INDEX idx_refresh_tokens_hash   ON refresh_tokens (token_hash);
CREATE INDEX idx_refresh_tokens_user_id       ON refresh_tokens (user_id);
CREATE INDEX idx_refresh_tokens_active        ON refresh_tokens (user_id, expires_at)
    WHERE revoked_at IS NULL;

-- PROJECTS
CREATE TABLE projects (
    id          UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    owner_id    UUID        NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    name        TEXT        NOT NULL,
    description TEXT,
    color       CHAR(7),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT projects_name_length  CHECK (char_length(name) BETWEEN 1 AND 120),
    CONSTRAINT projects_color_format CHECK (color ~ '^#[0-9A-Fa-f]{6}$')
);
CREATE INDEX idx_projects_owner_created ON projects (owner_id, created_at DESC);

-- TASKS
CREATE TABLE tasks (
    id              UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    owner_id        UUID            NOT NULL REFERENCES users (id) ON DELETE CASCADE,
    project_id      UUID            REFERENCES projects (id) ON DELETE SET NULL,
    title           TEXT            NOT NULL,
    description     TEXT,
    status          task_status     NOT NULL DEFAULT 'todo',
    priority        task_priority   NOT NULL DEFAULT 'medium',
    due_date        DATE,
    completed_at    TIMESTAMPTZ,
    deleted_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ     NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ     NOT NULL DEFAULT now(),
    search_vector   TSVECTOR,
    CONSTRAINT tasks_title_length    CHECK (char_length(title) BETWEEN 1 AND 255),
    CONSTRAINT tasks_completed_logic CHECK (
        (status = 'done' AND completed_at IS NOT NULL) OR
        (status <> 'done' AND completed_at IS NULL)
    )
);

-- Indexes
CREATE INDEX idx_tasks_owner_active    ON tasks (owner_id, created_at DESC)        WHERE deleted_at IS NULL;
CREATE INDEX idx_tasks_project_active  ON tasks (project_id, created_at DESC)      WHERE deleted_at IS NULL AND project_id IS NOT NULL;
CREATE INDEX idx_tasks_project_id      ON tasks (project_id)                       WHERE deleted_at IS NULL;
CREATE INDEX idx_tasks_status_priority ON tasks (owner_id, status, priority, created_at DESC) WHERE deleted_at IS NULL;
CREATE INDEX idx_tasks_due_date        ON tasks (owner_id, due_date)               WHERE deleted_at IS NULL AND due_date IS NOT NULL;
CREATE INDEX idx_tasks_search          ON tasks USING GIN (search_vector);

-- Search vector trigger
CREATE OR REPLACE FUNCTION tasks_search_vector_update() RETURNS trigger AS $$
BEGIN
    NEW.search_vector :=
        setweight(to_tsvector('english', coalesce(NEW.title, '')), 'A') ||
        setweight(to_tsvector('english', coalesce(NEW.description, '')), 'B');
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_tasks_search_vector
    BEFORE INSERT OR UPDATE OF title, description ON tasks
    FOR EACH ROW EXECUTE FUNCTION tasks_search_vector_update();

-- updated_at triggers
CREATE OR REPLACE FUNCTION set_updated_at() RETURNS trigger AS $$
BEGIN NEW.updated_at = now(); RETURN NEW; END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_users_updated_at    BEFORE UPDATE ON users    FOR EACH ROW EXECUTE FUNCTION set_updated_at();
CREATE TRIGGER trg_projects_updated_at BEFORE UPDATE ON projects FOR EACH ROW EXECUTE FUNCTION set_updated_at();
CREATE TRIGGER trg_tasks_updated_at    BEFORE UPDATE ON tasks    FOR EACH ROW EXECUTE FUNCTION set_updated_at();
```

---

## 4. System Architecture Diagram

```
                         ┌──────────────────────────────────────┐
                         │         INTERNET / CLIENTS           │
                         └─────────────────┬────────────────────┘
                                           │ HTTPS
                                           ▼
                         ┌──────────────────────────────────────┐
                         │      NGINX / Cloud Load Balancer     │
                         │  TLS termination · /v1/* routing     │
                         └──────────┬────────────────┬──────────┘
                                    │                │
                         ┌──────────▼──┐      ┌──────▼──────────┐
                         │ App Inst #1 │      │  App Inst #2    │
                         │  (Fastify)  │      │   (Fastify)     │
                         │             │      │                 │
                         │ 1. request-id      │                 │
                         │ 2. Rate Limit ─────┼──► Redis        │
                         │ 3. JWT Auth  ──────┼──► Redis (JTI)  │
                         │ 4. Route Handler   │                 │
                         │ 5. Error Handler   │                 │
                         └──────────┬──┘      └──────┬──────────┘
                                    └────────┬────────┘
                                             ▼
                    ┌────────────────────────────────────────────┐
                    │                DATA TIER                   │
                    │  ┌──────────────────┐  ┌────────────────┐  │
                    │  │  PostgreSQL 16   │  │  Redis 7       │  │
                    │  │  (Primary)       │  │  Rate limits   │  │
                    │  │                  │  │  JTI blocklist │  │
                    │  └──────────────────┘  └────────────────┘  │
                    └────────────────────────────────────────────┘

  JWT Key Storage:
  Private key → Secrets manager (sign only)
  Public key  → Secrets manager (verify, distributable)
  Keys NEVER stored in Redis or DB.
```

---

## 5. API Layer Design

```
HTTP Request
     │
     ▼  ROUTER (routes.ts)
     │  Binds method+path to handler, declares Zod schemas, attaches middleware.
     │  Must NOT: contain business logic or touch DB.
     │
     ▼  MIDDLEWARE (plugins/, middleware/)
     │  request-id → CORS → Rate Limit → JWT Auth → Zod Validation
     │  Must NOT: know business rules or return domain objects.
     │
     ▼  CONTROLLER (controller.ts)
     │  Extracts validated input, calls one service method, maps to HTTP response.
     │  Must NOT: contain business logic or query DB directly.
     │
     ▼  SERVICE (service.ts)
     │  Orchestrates business rules for a use case, coordinates repositories.
     │  Must NOT: construct SQL, know about HTTP, or call Redis/Postgres directly.
     │
     ▼  REPOSITORY (repository.ts)
     │  All SQL via Drizzle ORM. Returns plain domain objects.
     │  Must NOT: enforce business rules or know about HTTP.
     │
     ▼  DATABASE / CACHE
        PostgreSQL (authoritative data) + Redis (rate limits, JTI blocklist)
        Must NOT: be accessed from above Repository (except rate-limit middleware).
     │
     ▼  ERROR HANDLER (error-handler.ts)
        Maps AppError subclasses to HTTP status. Formats consistent error JSON.
        Must NOT: swallow errors or leak stack traces in production.
```

---

## 6. Authentication Flows

### Registration
1. `POST /v1/auth/register { email, password, display_name }`
2. Zod validates email format, password min-length 12, display_name 1-100 chars
3. Normalize email to lowercase → check for existing user → `409` if exists
4. Hash password with Argon2id (time=3, memory=64MB, parallelism=1)
5. INSERT user → issue token pair → `201 { user, access_token, refresh_token }`

### Login + Token Issuance
1. `POST /v1/auth/login { email, password }`
2. Lookup user by email (constant-time to prevent enumeration)
3. `argon2.verify(hash, password)` → `401` on failure (same message either way)
4. Issue token pair:
   - **Access token**: RS256 JWT, payload `{ sub, email, iat, exp: now+15min, jti: uuid }`
   - **Refresh token**: `crypto.randomBytes(48).toString('base64url')` → store SHA-256 hash in DB
5. `200 { access_token, refresh_token, expires_in: 900 }`

### Request Authentication
1. Extract `Authorization: Bearer <token>`
2. `jose.jwtVerify(token, publicKey, { algorithms: ['RS256'] })` — verifies sig + exp + iss + aud
3. Check Redis `GET jti:<jti>` — if present, token is blocklisted → `401`
4. Attach `request.user = { id, email, jti }`

### Token Refresh
1. `POST /v1/auth/refresh { refresh_token }`
2. SHA-256 hash the token → lookup in DB
3. Validate: exists + `revoked_at IS NULL` + `expires_at > now()`
4. **Reuse detection**: if `replaced_by IS NOT NULL` → replay attack detected → revoke entire family → `401`
5. Revoke old token → issue new token pair → `200`

### Logout
1. `POST /v1/auth/logout { refresh_token }` (requires valid access token)
2. Hash refresh token → mark revoked in DB
3. Add access token JTI to Redis: `SET jti:<jti> "1" EX <remaining_seconds>`
4. `204 No Content`

---

## 7. Key Design Decisions

| Decision | Chosen | Alternatives | Reason |
|---|---|---|---|
| Pagination | Cursor-based (keyset) | Offset/limit, page number | Offset is O(offset) — degrades at 10k+ rows. Keyset is O(1) regardless of depth. |
| Task deletes | Soft delete (deleted_at) | Hard delete, archive table | Preserves recoverability, maintains referential integrity. Partial indexes keep query cost at zero. |
| JWT signing | RS256 (asymmetric) | HS256 (symmetric), EdDSA | Downstream services can verify with public key without holding the signing secret. |
| Database | PostgreSQL 16 | MySQL + Elasticsearch, MongoDB | Native tsvector full-text search, partial indexes, CHECK constraints — no separate search engine needed. |

---

## 8. Environment Variables

| Variable | Type | Example | Description |
|---|---|---|---|
| `NODE_ENV` | string | `production` | Controls log level, error detail, stack trace exposure |
| `PORT` | integer | `3000` | Server bind port |
| `HOST` | string | `0.0.0.0` | Bind address |
| `DATABASE_URL` | string | `postgresql://api:secret@postgres:5432/taskapi` | Full PostgreSQL connection string |
| `DATABASE_POOL_MAX` | integer | `20` | Max connections per app instance |
| `DATABASE_POOL_MIN` | integer | `2` | Min idle connections |
| `REDIS_URL` | string | `redis://redis:6379` | Redis connection string |
| `JWT_PRIVATE_KEY` | string | `-----BEGIN RSA PRIVATE KEY-----\n...` | RSA private key PEM (sign access tokens) |
| `JWT_PUBLIC_KEY` | string | `-----BEGIN PUBLIC KEY-----\n...` | RSA public key PEM (verify access tokens) |
| `JWT_KEY_ID` | string | `v1-2024-01` | Key ID for `kid` header (enables rotation) |
| `JWT_ACCESS_TOKEN_TTL_SECONDS` | integer | `900` | Access token lifetime (15 min) |
| `JWT_REFRESH_TOKEN_TTL_DAYS` | integer | `30` | Refresh token lifetime in days |
| `JWT_ISSUER` | string | `https://api.taskapp.com` | `iss` claim |
| `JWT_AUDIENCE` | string | `task-api-v1` | `aud` claim |
| `RATE_LIMIT_WINDOW_MS` | integer | `60000` | Sliding window duration |
| `RATE_LIMIT_MAX_UNAUTH` | integer | `10` | Max requests/window unauthenticated |
| `RATE_LIMIT_MAX_AUTH` | integer | `300` | Max requests/window authenticated |
| `ARGON2_TIME_COST` | integer | `3` | Argon2id time cost |
| `ARGON2_MEMORY_KB` | integer | `65536` | Argon2id memory cost (64MB) |
| `ARGON2_PARALLELISM` | integer | `1` | Argon2id parallelism |
| `LOG_LEVEL` | string | `info` | Pino log level |
| `CORS_ORIGIN` | string | `https://app.taskapp.com` | Allowed CORS origins (comma-separated) |
| `PAGINATION_MAX_LIMIT` | integer | `100` | Max page size |

---

## 9. Performance Considerations

### Latency Budget (p95 Read)

```
HTTPS / TLS resumption         ~  2ms
Nginx proxy                    ~  1ms
Fastify parsing + Zod          ~  3ms
JWT verify (WebCrypto RS256)   ~  1ms
Redis rate limit check         ~  1ms
Redis JTI blocklist check      ~  1ms
DB query (index scan, cursor)  ~ 10-30ms
JSON serialization             ~  2ms
─────────────────────────────────────
p50 estimate                   ~ 21-41ms
p95 estimate                   ~ 60-120ms   (80ms headroom vs 200ms SLA)
```

### Index Strategy Summary

| Query | Index |
|---|---|
| List active tasks (cursor page) | `idx_tasks_owner_active (owner_id, created_at DESC) WHERE deleted_at IS NULL` |
| Filter by project | `idx_tasks_project_active` |
| Filter by status + priority | `idx_tasks_status_priority` |
| Full-text search | GIN on `search_vector` (pre-computed by trigger) |
| Refresh token lookup | `idx_refresh_tokens_hash` (SHA-256 unique index) |

### Connection Pooling
- `DATABASE_POOL_MAX = 20` per instance
- At 2 instances: 40 total connections (well within PostgreSQL's default 100)
- Password writes (Argon2id): ~100-200ms intentionally; ~350ms max (within 400ms SLA)

---

---

# Phase 3 — Developer: Implementation

---

## Implementation Summary

All 12 core source files implemented. Key decisions documented below.

### FILE 1 — `src/config/env.ts`
- `z.safeParse(process.env)` at module load time — fail-fast on startup if any required variable is missing
- `JWT_PRIVATE_KEY` / `JWT_PUBLIC_KEY` use `.transform()` to replace literal `\n` with real newlines (standard Docker/CI PEM injection pattern)
- `CORS_ORIGIN` split into array automatically
- All numeric variables use `z.coerce.number()`

### FILE 2 — `src/lib/errors.ts`
- `AppError` uses `Object.setPrototypeOf(this, new.target.prototype)` to fix TypeScript's broken `Error` prototype chain
- String `ErrorCode` constants (not TS enums) — survive tree-shaking, show cleanly in JSON
- `isAppError()` type guard exported for catch blocks
- `NotFoundError` accepts optional `id` for human-readable messages

### FILE 3 — `src/lib/cursor.ts`
- Base64url encoding (no `=` padding) — safe in query strings without URI-encoding
- `decodeCursor()` validates alphabet before decoding — clean `ValidationError` on malformed input
- `decodeTaskCursor()` validates ISO date and UUID format at the boundary before reaching DB

### FILE 4 — `src/lib/password.ts`
- Explicitly uses `argon2.argon2id` — never defaults to argon2i/argon2d
- `verifyPassword` returns `false` on any error (never throws) — prevents timing oracle and information leakage
- Cost parameters read from `env` — tunable without code changes

### FILE 5 — `src/middleware/error-handler.ts`
Priority: `AppError` subclasses → `ZodError` (400 with field details) → `FastifyError` with statusCode → unknown (500)
- `debug` field with stack trace only in non-production
- `request_id` always from `request.id`

### FILE 6 — `src/middleware/authenticate.ts`
- RSA public key imported once at module scope (cached) — not per-request
- `jwtVerify` validates RS256 signature + `exp` + `iss` + `aud` in one call
- Redis JTI blocklist checked **after** signature verification (prevents unauthenticated blocklist probing)
- Factory pattern `authenticate(redis)` — Redis injected for testability

### FILE 7 — `src/db/schema/tasks.ts`
- All timestamps with `{ withTimezone: true }` — always UTC
- Six indexes covering all query patterns (see architecture section)
- `deleted_at` as nullable timestamp (not boolean) — preserves deletion time for auditing

### FILE 8 — `src/modules/tasks/tasks.schema.ts`
- `'overdue'` status in filter enum (not in DB) — repository translates to `status='open' AND due_at < NOW()`
- `limit` bounded by `env.PAGINATION_MAX_LIMIT`
- `updateTaskSchema` rejects empty PATCH body via `.refine()`
- `due_at` nullable on update to allow clearing deadlines

### FILE 9 — `src/modules/tasks/tasks.repository.ts`
- All queries include `isNull(tasks.deleted_at)`
- Cursor pagination uses `(created_at, id)` keyset; falls back to `id` as tie-breaker for other sort columns
- Fetches `limit + 1` rows to detect next page — no separate `COUNT(*)` query
- `priority` ordering uses CASE expression (enum declaration order ≠ semantic order)
- `toggleComplete` reads current row first, then flips status

### FILE 10 — `src/modules/tasks/tasks.service.ts`
- `toTaskResponse()` is the single place computing `is_overdue` — no raw DB rows escape service boundary
- `assertProjectOwnership()` validates project belongs to caller before task creation
- `updateTask` spreads only defined keys — never overwrites with `undefined`
- Status transitions automatically manage `completed_at` consistency

### FILE 11 — `src/modules/tasks/tasks.controller.ts`
- Intentionally thin: extract → delegate → respond (3-5 lines per handler)
- Correct HTTP status codes: `201` create, `204` delete (no body), `200` everything else

### FILE 12 — `src/modules/tasks/tasks.routes.ts`
- `fastify.withTypeProvider<ZodTypeProvider>()` — Zod schemas drive both runtime validation and TypeScript inference
- `authenticate` hook instantiated once, shared across all routes
- All routes include `tags`, `summary`, `response` schemas for OpenAPI generation
- `db` and `redis` explicitly typed as plugin options — self-documenting, testable with fakes

---

## Status

| Phase | Role | Status |
|---|---|---|
| 1 | Product Manager | ✅ Complete |
| 2 | System Architect | ✅ Complete |
| 3 | Developer | ✅ Complete |
| 4 | QA Engineer | ⏳ Pending |
| 5 | DevOps Engineer | ⏳ Pending |
