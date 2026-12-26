# 02 — System Architecture

Status: `DRAFT`

## 1. Architecture style: modular monolith first

Finlytics starts as a **modular monolith**: one deployable API, but each business area is a
separate module with clear borders. This is easier to learn, test, and deploy than
microservices, and it still lets us split a module into its own service later.

Why not microservices now:

- One transaction can touch accounting, sales, and inventory. One database makes this safe.
- One codebase is cheaper to run and debug for a learning project.
- Clear module borders make a future split possible without a rewrite.

Rules that keep the monolith modular:

1. A module owns its tables. Other modules use its service or events, not direct table access.
2. No circular imports between modules.
3. Cross-module reactions use domain events through the outbox table.
4. Domain rules that need no database (ledger math, ratios, valuation) live in `packages/domain`.

## 2. Technology stack

| Layer | Choice | Why |
|-------|--------|-----|
| Language | TypeScript (strict) | One language on server and web, strong types for money rules |
| Monorepo | pnpm workspaces | One repo, shared packages, fast install |
| API | NestJS with Fastify adapter | Modules, dependency injection, validation pipes, OpenAPI |
| Database | PostgreSQL | Transactions, constraints, JSONB, strong reporting SQL |
| ORM | Prisma Migrate + typed client | Clear schema file, readable migrations |
| Cache / queue / limits | Redis + BullMQ | Fast shared state for rate limits, cache, and background jobs |
| Background worker | Node.js worker app | PDF, reports, imports, outbox delivery |
| Web | Next.js (App Router) + TypeScript + Tailwind CSS | Server components for data pages, shared types |
| PDF rendering | HTML/CSS templates rendered by headless Chromium in worker | High-quality documents with one template system |
| Object storage | S3-compatible (MinIO locally) | PDFs, logos, attachments, backups |
| Local runtime | Docker Compose | Same services as production |
| Load balancer | L7 proxy (Traefik or NGINX locally; cloud LB in production) | TLS, health checks, routing |
| Observability | Structured logs, Prometheus metrics, OpenTelemetry traces | See problems before users report them |
| CI/CD | GitHub Actions | Pipelines, environments, protected branches, PR gates |
| Tests | Vitest (unit), API integration tests against PostgreSQL, Playwright (few critical UI flows) | Fast checks where risk is high |

Versions are pinned in `package.json` and `pnpm-lock.yaml` at setup time.

## 3. Repository layout

```text
finlytics/
  apps/
    api/            # NestJS HTTP API (REST /api/v1)
    worker/         # BullMQ workers: outbox, PDF, reports, imports
    web/            # Next.js frontend
  packages/
    domain/         # Pure TypeScript: money, ledger math, ratios, valuation
    contracts/      # Shared DTOs, zod schemas, error codes, enums
    config/         # Lint, TypeScript base configs, env schema
    ui/             # Design system components
    testing/        # Factories and test helpers
  infra/
    docker/         # Compose files, Dockerfiles, proxy config
    templates/      # Document templates (HTML/CSS)
  docs/             # This blueprint
```

Dependency direction: `apps/*` may import `packages/*`; `packages/domain` imports nothing
internal; `apps/web` and `apps/api` share only `packages/contracts`.

## 4. Request flow

```mermaid
flowchart LR
  U[Browser] --> LB[Load balancer TLS]
  LB --> A1[API replica 1]
  LB --> A2[API replica 2]
  A1 --> PG[(PostgreSQL primary)]
  A2 --> PG
  PG -.-> RR[(Read replica, reports)]
  A1 --> R[(Redis)]
  A2 --> R
  R --> W[Worker pool]
  W --> PG
  W --> S3[(Object storage)]
  A1 --> S3
  A2 --> S3
```

API replicas are stateless. Any replica can serve any request. Session state lives in
signed tokens and Redis, not in process memory.

## 5. Layers inside the API

| Layer | Job | Allowed imports |
|-------|-----|-----------------|
| Controller | HTTP route, parse input, return response | Application, contracts |
| Application (use case) | One business action in one transaction; checks permissions | Domain, infrastructure interfaces |
| Domain | Pure rules: entries must balance, ratio formulas, valuation | Nothing internal |
| Infrastructure | Repositories (Prisma), Redis, queue, storage, PDF | Prisma, external clients |

A use case opens one database transaction, locks what it needs, checks invariants, writes
rows, writes an outbox event, and commits. If any step fails, nothing is saved.

## 6. Module communication

1. Inside one request: a module calls another module's public service. Example: sales invoice
   posting calls the accounting service with the same transaction client.
2. After commit: events are written to `outbox_events`. A worker publishes them. Examples:
   `invoice.posted`, `stock.adjusted`, `payroll.posted`.
3. Listeners must be idempotent (safe to run twice) using an event id.

This gives one safe path for money changes and no lost events.

## 7. Scalability plan

| Concern | Approach |
|---------|----------|
| API throughput | Add stateless replicas behind the load balancer |
| Database reads | Indexes that start with `company_id`; cursor pagination; avoid N+1 |
| Heavy reports | Read replica; period balance snapshot tables updated on posting |
| Large PDFs and exports | Queue jobs in worker; client polls job status |
| Hot cache | Redis for COA lookup, permissions, exchange rates; short TTL; invalidate on write |
| Database connections | Pooled connections; PgBouncer when replicas grow |
| Big tables | Partition `journal_lines` and `audit_logs` by company or period range when needed |
| Web assets | CDN cache for static files |

Load targets are checked with load tests before each major release, not guessed.

## 8. Load balancing

- One L7 load balancer terminates TLS and spreads traffic across API replicas.
- Health checks: `/health/live` (process is up) and `/health/ready` (DB and Redis reachable).
- Unready replicas receive no traffic.
- No sticky sessions. Auth uses short-lived access tokens.
- Uploads and downloads go to object storage, not through API memory.
- WebSocket (later for notifications) uses Redis pub/sub so any replica can deliver.

## 9. Rate limiting

Rate limits protect login, public endpoints, and expensive endpoints.

- Algorithm: Redis sliding window counter per key.
- Keys: user id, API key, IP address, company id, and route class.
- Defaults: 300 requests/minute per user; 20 requests/minute per IP on login; 10 requests/minute per user on PDF generation.
- Exceeding a limit returns HTTP 429 with `Retry-After` and a clear error code.
- Failed logins also increment a lockout counter with backoff.
- Limits are configuration, not constants in code.

## 10. Idempotency and retries

Document-creating `POST` requests accept an `Idempotency-Key` header.
The key and the response are stored per company for 24 hours. A retry returns the first
response and does not create a second invoice or journal entry.

Workers retry failed jobs with exponential backoff and a maximum attempt count.
Jobs that still fail go to a dead-letter list for inspection.

## 11. Observability

- Every request gets a `request_id`; logs include `request_id`, `company_id`, `user_id`, route, status, duration.
- Metrics: request rate, error rate, latency, queue depth, job duration, DB pool use.
- Traces follow a request across API, DB, and queue.
- Audit log is separate from logs: it is a product feature and cannot be deleted by app code.
- Alerts: error rate, queue backlog, failed migrations, health check failures, disk use.

## 12. Environments

| Environment | Source branch | Purpose | Data |
|-------------|---------------|---------|------|
| Local | any feature branch | Development and tests | Seeded demo data |
| Preview / Staging | `test` via PR | Verify every PR on the real pipeline | Staging data, resettable |
| Production | `main` via PR | Real customers | Backups + PITR |

Promotion is always `feature → test → main` through Pull Requests. Details are in
[06 — Delivery workflow](06-delivery-workflow.md).

## 13. Failure handling

- Database: daily full backup plus continuous WAL archiving for point-in-time recovery.
- Object storage: versioning for generated documents; documents are stored under
  `companies/{company_id}/documents/{document_id}/{version}.pdf`.
- PDF job failure: retried; document shows `PENDING` or `FAILED`, never a broken link.
- Outbox worker failure: events stay in the table and are delivered after restart.
- Cache unavailable: API continues without cache (fail open) but rate limiting fails closed on login.

## 14. Architecture decision records

Big decisions get a short ADR in `docs/adr/NNNN-title.md` with context, decision, and
consequences. See the [ADR index](adr/README.md). Starting ADRs:

- [ADR-0001: Modular monolith over microservices](adr/0001-modular-monolith.md).
- [ADR-0002: Shared-schema multi-tenancy with `company_id`](adr/0002-shared-schema-tenancy.md).
- [ADR-0003: Integer minor units for money](adr/0003-integer-minor-units.md).
- [ADR-0004: Immutable posted journals with reversal entries](adr/0004-immutable-journals.md).
