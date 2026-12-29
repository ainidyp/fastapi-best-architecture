# FastAPI Best Architecture

English · [简体中文](README.zh-CN.md)

A modular monolith built with FastAPI for applications that need account management, access control, and background jobs. Built-in applications and plugins share one API server. Separate Celery processes handle background work and scheduled jobs.

## Features

- **Administration** — Manage users, departments, roles, and menus. Control which actions users can perform and which records they can access.
- **Task management** — Manage schedules, trigger jobs, inspect tasks registered by workers, and view execution results.
- **Plugins** — Extend an existing route group or expose a plugin's own API. The repository includes system settings, data dictionaries, announcements, email verification, and OAuth2 sign-in.
- **Monitoring** — Inspect login and operation logs, online sessions, and server status. Container deployments can forward logs, metrics, and traces through Grafana Alloy.

## Technology

| Area | Components |
| --- | --- |
| API and real-time messaging | Python 3.12+, FastAPI, Pydantic, Granian, Socket.IO |
| Data and migrations | PostgreSQL, SQLAlchemy, Alembic |
| Caching and tasks | Redis, Celery, RabbitMQ, Flower |
| Environment and deployment | uv, Docker Compose, Nginx, OpenTelemetry, Grafana Alloy |

## Project structure

```text
backend/
├── app/         Built-in Admin and Task applications
├── plugin/      Plugin loader and implementations
├── core/        Settings and application assembly
├── common/      Shared components
├── database/    Database and Redis connections
└── middleware/  Request middleware
front/           Compiled frontend files served by Nginx
deploy/          Container, proxy, and collector configuration
docs/            Project documentation
```

## Quick start

For Docker Compose, follow the [deployment guide](docs/deployment.md). Place the contents of the frontend build in `front/`. Nginx serves the site on port 8000 and forwards `/api/` to FastAPI. The steps below run the API directly without Nginx.

Use Python 3.12 or later, uv, a PostgreSQL development database where you can create tables, and a dedicated development Redis instance. Install dependencies from the repository root.

```sh
uv sync --locked
```

For a new checkout, copy [backend/.env.example](backend/.env.example) to `backend/.env`. Keep any existing local settings. Set `ENVIRONMENT=dev`, configure the database and Redis connections, and generate a unique `TOKEN_SECRET_KEY`. The database name defaults to `fba` and can be changed with `DATABASE_SCHEMA`.

```sh
uv run fba run
```

Open [Swagger UI](http://127.0.0.1:8000/docs) or [OpenAPI JSON](http://127.0.0.1:8000/openapi). The development API listens on `127.0.0.1:8000` by default.

Startup updates plugin state in Redis and creates missing tables in the existing database. For initial accounts and menus, read the [local development guide](docs/development.md) first. `fba init` rebuilds tables. Background jobs require a separate worker. Scheduled jobs also require Beat.

## Documentation

The detailed guides are in Chinese.

[Documentation index](docs/README.md) · [Architecture](docs/architecture.md) · [Local development](docs/development.md) · [Framework](docs/framework.md) · [Applications](docs/applications.md) · [Plugins](docs/plugins.md) · [Deployment](docs/deployment.md)
