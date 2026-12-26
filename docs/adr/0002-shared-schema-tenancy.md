# ADR-0002 — Shared-schema multi-tenancy with company_id

Status: `DRAFT`

## Context

Finlytics serves many companies from one product. Each company needs its own books and
data, and no company may see another company's records. Options are a database per
tenant, a schema per tenant, or one shared schema with a tenant column.

## Decision

Use one database and one shared schema. Every tenant table has `company_id uuid NOT NULL`.
Composite foreign keys include `company_id`. Every repository method requires `companyId`
from the authenticated session, never from the request body. Every index on a tenant table
starts with `company_id`. PostgreSQL row-level security can be added later in Phase 8.

## Consequences

- One migration path and low cost for many small companies.
- Isolation depends on discipline and tests. Cross-tenant tests are mandatory.
- Large tenants can move to a separate database later without changing the data model.
- Unique keys must include `company_id`, for example `(company_id, code)`.
