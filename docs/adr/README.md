# Architecture Decision Records

An ADR is a short document that records one important design decision.
It states the problem, the decision, and the result of the decision.

## Index

| ID | Title | Status |
|----|-------|--------|
| [ADR-0001](0001-modular-monolith.md) | Modular monolith over microservices | `DRAFT` |
| [ADR-0002](0002-shared-schema-tenancy.md) | Shared-schema multi-tenancy with `company_id` | `DRAFT` |
| [ADR-0003](0003-integer-minor-units.md) | Integer minor units for money | `DRAFT` |
| [ADR-0004](0004-immutable-journals.md) | Immutable posted journals with reversal entries | `DRAFT` |

## Format

Each ADR has three parts:

1. **Context** — the problem and the limits at that time.
2. **Decision** — what we choose to do.
3. **Consequences** — what becomes easier, what becomes harder, and what we must do next.

## Statuses

- `DRAFT` — written, waiting for review in a Pull Request.
- `APPROVED` — reviewed and merged into `test`.
- `SUPERSEDED` — replaced by a newer ADR. Link the new ADR.

## Adding an ADR

1. Use the next number: `NNNN-short-title.md`.
2. Copy the three-part format from an existing ADR.
3. Add it to the index above and link it from [doc 02](../02-system-architecture.md).
