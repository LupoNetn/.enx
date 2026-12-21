# .enx

A Go API for sharing environment variables across dev teams, organized by organization and project.

## Overview

Teams pass `.env` files around through chat messages, screenshots, and stale copies in shared drives. That makes it hard to know which version of a project's variables is current, who changed them, or who should have access to them.

`.enx` is the backend for tackling that problem. It models the hierarchy a team actually works in — **users** belong to **organizations**, organizations contain **projects**, and each project holds named **envs**: versioned sets of environment variables stored as JSON. Access to the organization, project, and env endpoints is protected by JWT authentication, with bcrypt-hashed passwords and separate access/refresh token secrets.

This repository contains the API server only. There is no CLI or web dashboard code in this repo, despite that being the broader product idea; what is here is the Go/PostgreSQL backend those clients would talk to.

## Features

Verified in the code in this repository:

- **Authentication** — register, login, and refresh-token endpoints (`internal/auth`), passwords hashed with bcrypt (`internal/utils/hash.go`).
- **JWT sessions** — HS256 access tokens (15 minutes) and refresh tokens (7 days), signed with separate secrets (`internal/auth/jwt.go`).
- **Organizations** — create, update, delete, list a user's organizations, list organization members, and find an organization by name.
- **Projects** — create, update, delete, list a user's projects, list project members, and find a project by name.
- **Envs** — create, read, update, and delete named env sets per project; each env stores its variables as a JSON (`jsonb`) payload with a `version`, `description`, and `created_by` field.
- **Membership and roles** — organization and project membership tables, with an `admin` / `member` / `owner` role enum in the schema.
- **Type-safe SQL** — queries are written in SQL under `internal/db/queries/` and generated into Go with [sqlc](https://sqlc.dev) against the migrations in `internal/db/migrations/`.
- **Structured logging** — `log/slog`-based logger initialized from `APP_ENV` (`internal/logger`).
- **Helper commands** — seed, link-user, and debug-user utilities under `cmd/`, alongside the main API in `cmd/api`.

## Architecture

The server is a single Go binary using the standard library `net/http` router (method-and-pattern routing, e.g. `POST /organizations`). Each domain — `auth`, `organization`, `project`, `env` — is its own package with the same shape: a `router.go` that registers routes, a `handler.go` for HTTP concerns, a `service.go` for business logic, and a `types.go` for request/response shapes. Services call the sqlc-generated `db.Queries`, which talks to PostgreSQL through a `pgx` connection pool.

```mermaid
flowchart TD
    Client["API client<br/>(CLI / dashboard / curl)"]
    Mux["net/http ServeMux<br/>cmd/api"]
    AuthMW["JWT auth middleware<br/>internal/auth"]
    Auth["auth package<br/>register / login / refresh"]
    Org["organization package"]
    Proj["project package"]
    Env["env package"]
    Queries["sqlc-generated queries<br/>internal/db"]
    PG[("PostgreSQL<br/>users, organizations,<br/>projects, envs, memberships")]

    Client --> Mux
    Mux --> Auth
    Mux --> AuthMW
    AuthMW --> Org
    AuthMW --> Proj
    AuthMW --> Env
    Auth --> Queries
    Org --> Queries
    Proj --> Queries
    Env --> Queries
    Queries --> PG
```

### Request flow: fetching a project's envs

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Auth middleware
    participant H as Env handler
    participant S as Env service
    participant DB as PostgreSQL (sqlc/pgx)

    C->>M: GET /projects/{project_id}/envs + Bearer access token
    M->>M: Validate HS256 JWT with JWT_ACCESS_SECRET
    alt token invalid or expired
        M-->>C: 401 Unauthorized
    else token valid
        M->>H: Forward request with user claims
        H->>S: GetEnvsByProject(project_id)
        S->>DB: SELECT envs WHERE project_id = $1
        DB-->>S: Env rows (variables as JSON)
        S-->>H: []Envs
        H-->>C: 200 JSON response
    end
```

## Tech stack

| Layer | Choice |
| --- | --- |
| Language | Go 1.25.5 (per `go.mod`) |
| HTTP | Standard library `net/http` with `ServeMux` pattern routing |
| Database | PostgreSQL via `jackc/pgx/v5` connection pool |
| Queries | sqlc-generated Go from hand-written SQL (`sqlc.yaml`) |
| Auth | `golang-jwt/jwt/v5` (HS256), `golang.org/x/crypto/bcrypt` |
| Config | Environment variables loaded with `joho/godotenv` |
| IDs | `google/uuid` |

## Project structure

```text
.
├── cmd/
│   ├── api/            # Server entrypoint and router wiring (main.go, api.go)
│   ├── seed/           # Seed utility
│   ├── link_user/      # Helper to link a user
│   └── debug_user/     # Helper to inspect a user
├── internal/
│   ├── auth/           # Register/login/refresh, JWT issue + validation, middleware
│   ├── organization/   # Organization handlers, service, routes
│   ├── project/        # Project handlers, service, routes
│   ├── env/            # Env-set handlers, service, routes
│   ├── config/         # Environment-based configuration loading
│   ├── db/             # sqlc-generated queries/models, migrations/, queries/
│   ├── logger/         # slog setup
│   └── utils/          # Password hashing, responses, UUID/env helpers
├── go.mod
└── sqlc.yaml           # sqlc code-generation config
```

## Getting started

### Prerequisites

- Go 1.25.5 or later
- A reachable PostgreSQL database

### 1. Configure environment variables

Create a `.env` file in the repository root (loaded automatically via `godotenv`), or export the variables in your shell. See [Environment variables](#environment-variables) below for the names.

### 2. Apply the database schema

The schema lives as timestamped SQL files in [`internal/db/migrations/`](internal/db/migrations/). Apply them to your PostgreSQL database in filename order with your migration tool of choice (for example `psql`), before starting the API. There is no migration runner command in this repository.

### 3. Run the API

```bash
go mod download
go run ./cmd/api
```

The server listens on `PORT` (default `5050`) with read/write/idle timeouts configured in `cmd/api/api.go`.

### Regenerating database code

If you change the SQL in `internal/db/queries/` or the schema in `internal/db/migrations/`, regenerate the Go query layer with sqlc (configured by [`sqlc.yaml`](sqlc.yaml)):

```bash
sqlc generate
```

## Environment variables

Names only — set your own values; never commit real secrets.

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Yes | PostgreSQL connection string used by the `pgx` pool |
| `JWT_ACCESS_SECRET` | Yes | Signing secret for access tokens |
| `JWT_REFRESH_SECRET` | Yes | Signing secret for refresh tokens |
| `PORT` | No (default `5050`) | HTTP listen port |
| `APP_ENV` | No (default `development`) | Environment name passed to the logger |

## API

All organization, project, and env routes require a valid access token (sent as a Bearer token) and pass through the JWT auth middleware. Auth routes are public.

### Auth

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/auth/register` | Register a user; returns the user and a token pair |
| `POST` | `/auth/login` | Log in; returns the user and a token pair |
| `POST` | `/auth/refresh` | Exchange a refresh token for a fresh token pair |

### Organizations

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/organizations` | Create an organization |
| `PUT` | `/organizations/{id}` | Update an organization |
| `DELETE` | `/organizations/{id}` | Delete an organization |
| `GET` | `/users/{user_id}/organizations` | List organizations for a user |
| `GET` | `/organizations/{id}/members` | List members of an organization |
| `GET` | `/organizations/find/name/{name}` | Find an organization by name |

### Projects

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/projects` | Create a project |
| `PUT` | `/projects/{id}` | Update a project |
| `DELETE` | `/projects/{id}` | Delete a project |
| `GET` | `/users/{user_id}/projects` | List projects for a user |
| `GET` | `/projects/{id}/members` | List members of a project |
| `GET` | `/projects/find/name/{name}` | Find a project by name |

### Envs

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/envs` | Create an env set (`name`, `project_id`, `variables`, `description`) |
| `GET` | `/envs/{id}` | Get an env set by ID |
| `GET` | `/projects/{project_id}/envs` | List env sets for a project |
| `GET` | `/envs/find/name/{name}` | Find an env set by name |
| `PUT` | `/envs/{id}` | Update an env set |
| `DELETE` | `/envs/{id}` | Delete an env set |

## Testing

There are currently no automated tests in this repository. The standard Go test command will run once tests are added:

```bash
go test ./...
```

## Design decisions and tradeoffs

- **Standard library HTTP instead of a framework.** Go's `ServeMux` supports method-and-pattern routes, which is all this API needs. That keeps dependencies minimal, at the cost of writing middleware (auth, logging) by hand.
- **sqlc over an ORM.** Queries stay as explicit SQL in `internal/db/queries/`, and sqlc generates typed Go from them. The schema in `internal/db/migrations/` is the source of truth for both the database and the generated models.
- **Variables as a JSON payload.** An env set's variables are stored as a single `jsonb` document rather than one row per variable. That makes creating and fetching a whole env set a single-row operation, but means individual variables can't be queried or permissioned separately in SQL.
- **Separate access/refresh secrets and short access-token life.** Access tokens live 15 minutes; refresh tokens live 7 days and are validated against a different secret, so a leaked access secret alone doesn't let an attacker mint refresh tokens.
- **Domain packages with a uniform shape.** `auth`, `organization`, `project`, and `env` each split router/handler/service/types the same way, so adding a new resource follows an existing template.

## Limitations and roadmap

Honest state of the project as it exists in this repo:

- **No encryption at rest for env values yet.** Variables are stored as JSON in PostgreSQL; the "securely sharing" goal still needs envelope encryption (or client-side encryption) before this should hold real production secrets.
- **No CLI or dashboard in this repo.** Only the API backend is here; clients that would pull/push `.env` files still need to be built or live elsewhere.
- **Authorization is authentication-only on most routes.** Routes check for a valid JWT; fine-grained checks (e.g. verifying the caller is a member of the organization/project they're touching, or enforcing the `admin`/`member`/`owner` roles) are not consistently enforced in the handlers yet.
- **No automated tests, Docker setup, or CI** are included.
- **Compiled binaries are committed** (`enx`, `.enx`, `api.exe`) and a `LICENSE` file exists but is empty; both should be cleaned up before wider distribution.
- Natural next steps: encrypt env payloads, enforce membership/role checks per resource, add tests around auth and env CRUD, and build the CLI client (`enx pull` / `enx push`) on top of this API.

## License

A `LICENSE` file exists in this repository but is currently empty, so no license terms are stated yet.
