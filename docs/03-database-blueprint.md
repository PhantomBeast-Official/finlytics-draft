# 03 — Database Blueprint

Status: `DRAFT`

## 1. Database choice

PostgreSQL is the single source of truth for business data.

Reasons: real transactions with row locks, foreign keys and check constraints, strong SQL for
financial reports, JSONB for flexible fields, and point-in-time recovery.

## 2. Naming and column conventions

| Rule | Example | Why |
|------|---------|-----|
| Tables are `snake_case` plural | `journal_entries` | Predictable names |
| Primary key is `id uuid` | app-generated UUIDv7 | Time-ordered keys sort well and allow inserts without a central counter |
| Tenant column on every tenant table | `company_id uuid NOT NULL` | One key for isolation and composite indexes |
| Business dates use `date` | `entry_date` | An accounting date has no time zone |
| Events and audit times use `timestamptz` | `posted_at` | Store UTC, show in company time zone |
| Money uses `bigint` minor units | `total_minor` (BDT 100.50 → `10050`) | No float errors; exact sums |
| Currency code is `char(3)` | `BDT`, `USD` | ISO 4217 |
| Quantities use `numeric(18,4)` | `1.2500 kg` | Exact decimals for stock |
| Rates use `numeric(18,8)` | exchange rate, tax | Enough precision without float |
| Mutable rows have audit columns | `created_at/by`, `updated_at/by`, `version` | Who changed what; optimistic locking |
| Immutable rows have create columns only | `journal_lines`, `stock_movements` | Enforced by repository and DB role |
| Enums are PostgreSQL enums via Prisma | `journal_entry_status` | Type-safe in DB and app |

Composite foreign keys keep children in the same tenant as their parent, for example
`journal_lines (company_id, journal_entry_id) → journal_entries (company_id, id)`.
A row can never point to another company's parent row.

## 3. Multi-tenancy and branch scope

Model: **shared database, shared schema, `company_id` on every tenant row.**

- A company is a legal accounting entity with its own books.
- A branch belongs to one company. Transactions carry `branch_id`; reports can filter by branch.
- Every query includes `company_id` from the authenticated session, never from the request body.
- Defense in depth: PostgreSQL row-level security can be enabled later on the same column.
- Tests must prove that company A cannot read or change company B rows.

Composite index rule: any index on a tenant table starts with `company_id`, for example
`(company_id, entry_date)`. This matches the query shape and limits index scans to one tenant.

## 4. Money and rounding rules

1. Store amounts as integer minor units in the company's base currency for ledger rows.
2. Document rows keep `currency` and `exchange_rate` for display; the journal posts base amounts.
3. Line math: `gross = qty × unit_price` rounded half-up to minor units; then discount; then tax;
   then `line_total = gross − discount + tax`.
4. Document totals are the **sum of rounded lines**, never re-rounded from a larger total.
5. If a document-level adjustment is needed, it is one explicit line, not hidden rounding.
6. Weighted average cost rounds unit cost half-up; total cost stays exact, so value equals sum of movements.
7. All math helpers live in `packages/domain/money` and are unit-tested.

## 5. Core table groups

### A. Identity and organization

| Table | Purpose | Key columns |
|-------|---------|-------------|
| `users` | Login identity across companies | `email` unique, `password_hash`, `full_name`, `is_active`, `mfa_enabled` |
| `companies` | Tenant and legal entity | `name`, `slug` unique, `base_currency`, `timezone`, `fiscal_year_start_month`, `tax_id`, `status` |
| `branches` | Locations inside a company | `company_id`, `code`, `name`, `is_head_office`, `is_active`; unique `(company_id, code)` |
| `memberships` | User access to a company | `company_id`, `user_id`, `role_id`, `default_branch_id`, `status`; unique `(company_id, user_id)` |
| `roles` | Named permission sets | `company_id` nullable (null = system role), `name`, `is_system` |
| `role_permissions` | Permissions granted to a role | `role_id`, `permission_key` |
| `membership_branches` | Branch access for limited users | `membership_id`, `branch_id` |
| `sessions` | Refresh token families | `user_id`, `token_hash`, `family_id`, `expires_at`, `revoked_at` |
| `audit_logs` | Append-only change and security trail | `company_id`, `actor_user_id`, `action`, `entity_type`, `entity_id`, `before_json`, `after_json`, `request_id` |
| `outbox_events` | Reliable domain events | `company_id`, `event_type`, `payload_json`, `status`, `attempts`, `created_at`, `processed_at` |
| `idempotency_keys` | Safe retries of POST requests | `company_id`, `key`, `route`, `request_hash`, `response_json`, `expires_at` |
| `document_sequences` | Gap-free document numbers | `company_id`, `doc_type`, `fiscal_year_id`, `branch_id`, `prefix`, `next_value` |

### B. Accounting

| Table | Purpose | Key columns |
|-------|---------|-------------|
| `accounts` | Chart of accounts | `company_id`, `code`, `name`, `type`, `subtype`, `parent_id`, `normal_balance`, `is_postable`, `is_system`, `is_active`; unique `(company_id, code)` |
| `fiscal_years` | Accounting years | `company_id`, `name`, `start_date`, `end_date`, `status` (`open`, `closed`) |
| `accounting_periods` | Months inside a year | `company_id`, `fiscal_year_id`, `period_no`, `start_date`, `end_date`, `status` (`open`, `closed`, `locked`) |
| `journal_entries` | Entry header | `company_id`, `branch_id`, `entry_no`, `entry_date`, `fiscal_year_id`, `period_id`, `type`, `status`, `source_type`, `source_id`, `currency`, `total_debit_minor`, `total_credit_minor`, `posted_at`, `posted_by`, `reversed_by_entry_id`, `reversal_of_entry_id` |
| `journal_lines` | Entry detail (immutable) | `company_id`, `journal_entry_id`, `line_no`, `account_id`, `branch_id`, `party_id`, `description`, `debit_minor`, `credit_minor` |
| `account_period_balances` | Rebuildable report snapshot | `company_id`, `period_id`, `account_id`, `debit_total_minor`, `credit_total_minor` |

Constraints and indexes:

- `journal_entries`: check `total_debit_minor = total_credit_minor`; unique `(company_id, entry_no)`;
  unique partial index on `(company_id, source_type, source_id)` where `source_id IS NOT NULL`;
  index `(company_id, entry_date)`, `(company_id, period_id)`, `(company_id, status)`.
  The source index blocks a second posting of the same source. A reversal entry uses its own
  source namespace: `source_type = 'journal_reversal'` with `source_id` = original entry id.
  The same index then blocks a second reversal of the same entry.
- `journal_lines`: check `debit_minor >= 0 AND credit_minor >= 0 AND (debit_minor = 0) <> (credit_minor = 0)`;
  unique `(journal_entry_id, line_no)`; index `(company_id, account_id)`, `(company_id, party_id)`.
- `account_period_balances`: primary key `(company_id, period_id, account_id)`. It is a cache only;
  the source of truth is posted lines. A rebuild command must produce identical numbers.

### C. Parties

`parties` — one table for customers and vendors to avoid duplicate master data.

| Column | Notes |
|--------|-------|
| `company_id`, `code`, `name` | Unique `(company_id, code)` |
| `type` | `customer`, `vendor`, `both` |
| `email`, `phone`, `tax_id` | Contact and tax identifiers |
| `billing_address_json`, `shipping_address_json` | Flexible address blocks |
| `payment_terms_days`, `credit_limit_minor`, `currency` | Sales and credit control |
| `is_active`, `notes` | Status and free text |

Subledger detail (who owes what) comes from journal lines tagged with `party_id` on receivable
and payable control accounts, plus invoice and allocation tables.

### D. Sales (order-to-cash)

- `quotations`, `quotation_lines` — offers to customers.
- `sales_orders`, `sales_order_lines` — confirmed orders.
- `sales_invoices`, `sales_invoice_lines` — posted revenue documents with `journal_entry_id`.
- `receipts`, `receipt_allocations` — customer payments and how they settle invoices.
- `credit_notes`, `credit_note_lines` — sales returns and reductions.

Key columns on `sales_invoices`: `company_id`, `branch_id`, `invoice_no`, `customer_id`,
`issue_date`, `due_date`, `currency`, `exchange_rate`, `status` (`draft`, `posted`,
`partially_paid`, `paid`, `void`), `subtotal_minor`, `discount_minor`, `tax_minor`,
`total_minor`, `amount_paid_minor`, `journal_entry_id`, audit columns.

Key columns on `sales_invoice_lines`: `invoice_id`, `company_id`, `line_no`, `item_id`,
`description`, `quantity`, `unit_price_minor`, `discount_minor`, `tax_rate_id`, `tax_minor`,
`line_total_minor`, `income_account_id`, `warehouse_id`, `unit_cost_minor` (captured at posting).
Unique `(company_id, invoice_no)`.

`receipt_allocations` has `receipt_id`, `invoice_id`, `amount_minor`, and must never allocate
more than the receipt amount or the invoice outstanding amount.

### E. Purchasing (procure-to-pay)

- `purchase_orders`, `purchase_order_lines`
- `purchase_bills`, `purchase_bill_lines` — vendor bills with `vendor_bill_no`, `journal_entry_id`
- `vendor_payments`, `vendor_payment_allocations`
- `debit_notes`, `debit_note_lines` — purchase returns

Bill lines point to `expense_account_id` or to an inventory item with `warehouse_id`.

### F. Inventory

| Table | Purpose | Key columns |
|-------|---------|-------------|
| `warehouses` | Stock locations | `company_id`, `branch_id`, `code`, `name`, `is_active` |
| `uoms` | Units of measure | `company_id`, `code`, `name`, `precision` |
| `item_categories` | Item grouping | `company_id`, `name`, `parent_id` |
| `tax_rates` | Configurable taxes | `company_id`, `name`, `rate_basis_points`, `is_inclusive`, `tax_account_id`, `is_active` |
| `items` | Products and services | `company_id`, `sku`, `name`, `type` (`stock`, `service`), `category_id`, `uom_id`, `sale_price_minor`, `purchase_price_minor`, `tax_rate_id`, `reorder_level`, `is_active`; unique `(company_id, sku)` |
| `stock_movements` | Append-only stock ledger | `company_id`, `warehouse_id`, `item_id`, `movement_date`, `type`, `quantity_delta`, `unit_cost_minor`, `total_cost_minor`, `source_type`, `source_id`, `journal_entry_id`, `transfer_group_id` |
| `stock_balances` | Current stock row, locked on posting | `company_id`, `warehouse_id`, `item_id`, `quantity_on_hand`, `avg_cost_minor`, `value_minor`, `version`; primary key `(company_id, warehouse_id, item_id)` |

`rate_basis_points` stores 15% as `1500`, so tax math stays in integers.
`quantity_delta` is positive for stock in and negative for stock out.
Index `stock_movements (company_id, warehouse_id, item_id, movement_date)`.

### G. HR and payroll

- `departments`, `designations` — org structure per company.
- `employees` — `employee_no`, `user_id` nullable, `branch_id`, `department_id`, `designation_id`,
  `full_name`, `join_date`, `exit_date`, `employment_type`, `status`; unique `(company_id, employee_no)`.
- `employee_bank_accounts` — payment details, sensitive fields encrypted.
- `attendance_records` — `employee_id`, `work_date`, `check_in_at`, `check_out_at`, `status`;
  unique `(company_id, employee_id, work_date)`.
- `leave_types`, `leave_requests` — leave balance and approval records.
- `salary_structures` — salary components per employee.
- `payroll_runs`, `payslips` — monthly run with `journal_entry_id`; payslips freeze amounts.

### H. Documents and platform

- `document_templates` — `company_id` nullable (null = system template), `doc_type`, `version`,
  `html_template`, `css`, `is_active`; unique `(company_id, doc_type, version)`.
- `documents` — `company_id`, `doc_type`, `source_type`, `source_id`, `document_no`, `version`,
  `status` (`pending`, `ready`, `failed`), `file_key`, `sha256`, `verify_code` unique, `rendered_at`.
  A new render creates a new row; files are never overwritten.
- `notifications` — in-app notifications with `read_at`.

## 6. Accounting core ERD

```mermaid
erDiagram
  companies ||--o{ branches : has
  companies ||--o{ accounts : owns
  companies ||--o{ fiscal_years : owns
  fiscal_years ||--o{ accounting_periods : contains
  companies ||--o{ journal_entries : records
  accounting_periods ||--o{ journal_entries : contains
  journal_entries ||--|{ journal_lines : has
  accounts ||--o{ journal_lines : used_in
  branches ||--o{ journal_entries : tagged
  parties ||--o{ journal_lines : tagged
```

## 7. Document numbering

Numbers are gapless per `(company, doc_type, fiscal_year, branch)`.

Inside the posting transaction:

1. Lock the `document_sequences` row with `SELECT ... FOR UPDATE`.
2. Read `next_value`, format as `PREFIX-YEAR-000001` (example `INV-2026-000001`).
3. Increment `next_value`.
4. Commit with the document. Rollback returns the number, so no gaps.

Draft documents have no number. Numbers are assigned at posting.

## 8. Immutability and correction

| Record | Rule |
|--------|------|
| Posted `journal_entries` / `journal_lines` | Never updated or deleted; correct with a reversal entry |
| Posted `stock_movements` | Never updated or deleted; correct with an opposite movement |
| `audit_logs` | Append-only; no update or delete paths in app code |
| `documents` | New version row for each render; old file stays |
| Master data (accounts, parties, items) | Soft delete with `is_active` / `deleted_at`; never delete if referenced |
| Draft documents | Editable until posted |

A reversal entry has `type = 'reversal'` and opposite lines. Its date is the original date or a
later open-period date. It stores `reversal_of_entry_id` = original entry id,
`source_type = 'journal_reversal'`, and `source_id` = original entry id. The original entry
gets `reversed_by_entry_id` = reversal entry id. These two links point to each other.

This rule works with the unique source index. A business source (`sales_invoice`,
`purchase_bill`, and so on) and a `journal_reversal` source are different sources. So the
index blocks a second posting and a second reversal of the same entry.

## 9. Migration strategy

- Every schema change is a Prisma migration file committed with the code that uses it.
- Migrations are forward-only in production; no destructive down migrations.
- Expand → migrate → contract: add nullable column or new table, backfill in a job, switch
  code, remove old column in a later release.
- CI runs all migrations on a fresh database and on a copy of the previous release schema.
- Production deploy takes a backup and a restore point before running migrations.
- One migration job runs per deploy, never from multiple API replicas.
