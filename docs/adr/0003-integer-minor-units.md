# ADR-0003 — Integer minor units for money

Status: `DRAFT`

## Context

Floating point numbers lose precision in sums and rounding. Accounting needs exact totals,
and the books must balance to the last minor unit on every report.

## Decision

Store money as integer minor units in `bigint` columns. BDT 100.50 is stored as `10050`.
Rates and taxes use integer basis points: 15% is `1500`. Round half-up once at the defined
point of each calculation. Shared money helpers live in `packages/domain/money` and are
unit-tested.

## Consequences

- Sums and comparisons are exact on every database and runtime.
- Reports format minor units for display only; the stored value never changes.
- Currency exponents are fixed per currency (BDT and USD use 2).
- Code must convert at the boundary and never use `parseFloat` for money.
