# ADR-0001 — Modular monolith over microservices

Status: `DRAFT`

## Context

Finlytics starts as one product with accounting, sales, purchasing, inventory, HR, and
documents. One transaction can touch accounting, sales, and inventory together. The team
is small and learning-first, so running many services would add cost and failure points
too early.

## Decision

Build one NestJS API with clear module borders. Each module owns its tables and exposes a
public service. Modules call services inside one transaction and use domain events through
the outbox for reactions after commit. Pure rules live in `packages/domain`.

## Consequences

- One transaction can post a sale, its stock movement, and its journal entry safely.
- One deploy and one database are easier to learn, test, debug, and back up.
- Module borders must be reviewed so the monolith does not become tangled.
- A module can move to its own service later if load or team size requires it.
