# Analytics MVP

Analytics MVP is a self-hosted product analytics platform under active development, built with Go for the backend and Next.js for the frontend.

The project is aimed at teams evaluating:

- an alternative to Mixpanel
- an alternative to Amplitude
- a product-analytics-oriented alternative to a fully hosted platform
- a backend with a PostHog-compatible ingestion layer

## Scope

This repository is focused on product analytics infrastructure rather than general-purpose BI.

Planned scope includes:

- event ingestion
- organization and project tenancy
- project-scoped API keys
- role-based access control
- self-hosted deployment
- separation between control-plane APIs and ingestion APIs

## Design Principles

- Authentication is externalized.
- Authorization is enforced in the application.
- Organizations and projects are local product concepts stored in the application database.
- Ingestion and control-plane traffic are modeled as separate concerns.
- Infrastructure adapters are kept separate from feature code.
- The codebase is structured for incremental evolution, not a single-process prototype.

## Product Positioning

This project is intended to occupy a practical middle ground between hosted product analytics vendors and a fully custom internal analytics stack.

Relevant search intent and comparison categories include:

- Mixpanel alternative
- Amplitude alternative
- self-hosted product analytics
- open source product analytics
- PostHog-compatible ingestion backend

## Current Status

The repository is currently an early scaffold.

Available today:

- a basic Go HTTP service in `cmd/api`
- local PostgreSQL and Redis via Docker Compose
- a Next.js frontend in `web/`

Not implemented yet:

- production-ready ingestion endpoints
- full tenant lifecycle flows
- project and membership management
- analytics query surface

## Architecture

The repository is moving toward a feature-first structure:

```text
internal/
  app/
  features/
  domain/
  infrastructure/
```

Intended responsibilities:

- `internal/features/*`: product capabilities such as identity, organizations, projects, ingest, and API keys
- `internal/infrastructure/*`: infrastructure integrations such as PostgreSQL, Redis, NATS, ClickHouse, and external identity integration
- `cmd/*`: service entrypoints
- `web/`: frontend application

## PostHog-Compatible Ingestion

One of the explicit product goals is a PostHog-compatible ingestion layer to reduce migration and adoption friction.

That direction implies:

- an ingestion transport separated from the control-plane API
- compatibility-oriented request handling at the ingestion boundary
- ingestion-specific logic isolated from tenancy and administration concerns

## License

This repository is source-available under the Business Source License 1.1.

Current intent:

- internal use is allowed under the current Additional Use Grant
- development, testing, evaluation, and modification are allowed
- providing Hogmetrics to third parties as a hosted or managed service is not permitted under the current license
- the current version converts to an open-source four years from the date the Licensed Work is published

See:

- `LICENSE`
- `LICENSING.md`

## Local Development

Start local dependencies:

```bash
make up
```

Run the Go API:

```bash
go run ./cmd/api
```

Run the frontend:

```bash
cd web
cp .env.example .env.local
npm install
npm run dev
```

Frontend:

- `http://localhost:3000`

## Configuration

Environment examples:

- `.env.example`
- `web/.env.example`


## Roadmap

Near-term implementation sequence:

1. Authentication flow and first organization creation
2. Organization membership and invite flows
3. Projects and project-level RBAC
4. Project invites and API keys
5. Ingestion endpoints and analytics pipeline expansion
