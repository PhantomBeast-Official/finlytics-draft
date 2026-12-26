# ADR-0004 — Immutable posted journals with reversal entries

Status: `DRAFT`

## Context

Posted journal entries are the source of financial statements and audit. Editing or
deleting them breaks history, hides mistakes, and lets the books change without a trace.

## Decision

Posted journal entries and lines are never updated or deleted. A correction posts a
reversal entry with opposite lines. The reversal has `type = 'reversal'`,
`reversal_of_entry_id` = original entry id, `source_type = 'journal_reversal'`, and
`source_id` = original entry id. The original entry gets `reversed_by_entry_id`. Partial
returns use a credit note or debit note. The unique index on
`(company_id, source_type, source_id)` stays unchanged and blocks a second posting and a
second reversal.

## Consequences

- Full history stays visible in the books and in every report.
- A mistake needs two steps: reverse the wrong entry, then post the correct entry.
- Reports must read the reversal pair and show the corrected balance.
- The unique source index protects posting and reversal at the database level.
