# 07 — Roadmap

Status: `DRAFT`

Each phase ends with a working, verified release in `test`, then promotion to `main`.
No phase starts before the previous phase's exit criteria pass.

## Phase 0 — Foundation

Goal: a runnable skeleton with real checks and a live pipeline.

Deliverables:

- Architecture documents (this folder) reviewed and merged into `test`.
- Monorepo scaffold: `apps/api`, `apps/worker`, `apps/web`, `packages/*`.
- Strict TypeScript, ESLint, Prettier, Vitest configured per package.
- Local Docker Compose: PostgreSQL, Redis, MinIO, and the apps.
- Environment schema validation with `.env.example`.
- API health endpoints `/health/live` and `/health/ready`.
- Web shell with login page placeholder and API status.
- GitHub Actions pipeline on PR to `test`: lint, typecheck, unit test, build, deploy preview.
- Staging and production environment variables documented.
- Open-source and repository files added with the blueprint are present and checked:
  `LICENSE`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `AGENTS.md`,
  `.gitignore`, `.editorconfig`, `.gitattributes`, PR and issue templates, and ADRs.
- Permission set: none (doc 05 §2.1). Health endpoints are public and expose no tenant data.

Exit criteria: pipeline green on PR to `test`; preview loads; health endpoint reports DB and
Redis connected; `test` promoted to `main` with merge commit; production health verified.

## Phase 1 — Identity and tenancy

- Users, signup, email verification, login, logout, refresh rotation, session list/revoke.
- MFA (TOTP) for owners and platform admins.
- Companies, branches, fiscal years (auto-create periods on company creation).
- Memberships, system roles, permission registry, branch access.
- Server-side permission guard and tenant scope middleware.
- Rate limiting on login and general API; idempotency key storage.
- Audit log writer.
- Seed: one demo company with owner, accountant, branch manager.
- Tests: auth flows, token reuse detection, cross-tenant isolation.
- Permission set (doc 05 §2.1): `company.manage`, `branch.manage`, `membership.manage`,
  `role.manage`, `fiscal_year.manage`, `audit.read`.

Exit criteria: two companies cannot see each other's data; login limits work; audit rows exist
for login and membership changes.

## Phase 2 — Accounting core

- Chart of accounts with default seed and management API/UI.
- Fiscal year and period management; close/reopen/lock.
- Journal entries: draft, post, reverse; manual journal UI.
- Document numbering service.
- Posting engine with all invariants and outbox events.
- Reports: trial balance, income statement, balance sheet; account ledger.
- Solvency ratio engine and dashboard.
- Domain unit tests for money math, balance, statements, ratios, reversal.
- Permission set (doc 05 §2.1): `accounting.account.read`, `accounting.account.manage`,
  `accounting.journal.read`, `accounting.journal.create`, `accounting.journal.post`,
  `accounting.journal.reverse`, `accounting.period.close`, `accounting.period.reopen`,
  `accounting.report.read`, `accounting.solvency.read`.

Exit criteria: worked examples in doc 04 post balanced entries; statements balance after a
sequence of sales, purchases, expenses, and reversals; closing year moves profit to retained
earnings.

## Phase 3 — Parties, sales, and documents

- Customers and vendors master data.
- Quotations → sales orders → sales invoices → receipts with allocations.
- Credit notes (sales returns).
- AR aging report; customer statement.
- Document templates and PDF worker: invoice, receipt voucher, customer statement.
- Verification page with document hash and verify code.
- Preview verified on staging; large PDF jobs do not block API.
- Permission set (doc 05 §2.1): `party.read`, `party.manage`, `sales.quotation.manage`,
  `sales.order.manage`, `sales.invoice.manage`, `sales.invoice.post`, `sales.receipt.manage`,
  `sales.credit_note.manage`, `sales.report.read`, `document.read`, `document.manage`.

Exit criteria: invoice posting creates the correct journal entry and stock movement; receipt
allocation settles it; PDF renders with template version and verifies.

## Phase 4 — Purchasing and expenses

- Purchase orders → vendor bills → vendor payments with allocations.
- Vendor returns / debit notes.
- Expense entry with tax support.
- AP aging report; vendor statement.
- VAT summary report (output − input) by period.
- Permission set (doc 05 §2.1): `purchasing.order.manage`, `purchasing.bill.manage`,
  `purchasing.bill.post`, `purchasing.payment.manage`, `purchasing.debit_note.manage`,
  `purchasing.report.read`, `accounting.expense.manage`, `accounting.tax_report.read`.

Exit criteria: purchase cycle matches doc 04 examples; AP aging agrees with the payables control
account balance.

## Phase 5 — Inventory

- Warehouses, units, item categories, items, tax rates.
- Stock adjustments, transfers, opening stock.
- Weighted average cost posting with COGS and inventory control account.
- Negative stock policy, stock ledger report, stock valuation report, reorder alert list.
- Integrity job: balance and value reconciliation.
- Permission set (doc 05 §2.1): `inventory.item.read`, `inventory.item.manage`,
  `inventory.stock.adjust`, `inventory.stock.transfer`, `inventory.report.read`.

Exit criteria: worked WAC example in doc 04 matches system numbers; inventory control account
equals stock valuation report; stock movement checks pass.

## Phase 6 — HR and payroll

- Departments, designations, employees, bank details (encrypted).
- Attendance records and monthly attendance sheet.
- Leave types, requests, approval, balances.
- Salary structures, payroll run, payslips, payroll journal entry, payment record.
- Payroll reports: salary sheet, department cost, payable list.
- Permission set (doc 05 §2.1): `hr.employee.read`, `hr.employee.manage`,
  `hr.attendance.manage`, `hr.leave.request`, `hr.leave.approve`,
  `hr.salary_structure.manage`, `hr.payroll.read`, `hr.payroll.run`, `hr.payroll.post`.

Exit criteria: payroll run posts one balanced entry; payslip PDF renders; attendance adjusts
payable days.

## Phase 7 — Enterprise features

- Multi-currency documents with exchange rate and base-currency posting.
- Fixed assets and depreciation runs.
- Budgets and budget vs actual.
- Approval workflows for bills, payments, and journals above limits.
- Notifications (in-app and email) and digest jobs.
- API keys, webhooks, audit log export, bulk import/export.
- Report snapshots for issued statements.
- Permission set (doc 05 §2.1): `accounting.currency.manage`, `accounting.fixed_asset.manage`,
  `accounting.budget.manage`, `approval.rule.manage`, `approval.decide`, `notification.read`,
  `api_key.manage`, `webhook.manage`, `audit.export`, `data.import`, `data.export`,
  `report.snapshot.issue`.

Exit criteria: each feature has an API, UI, tests, and its permission keys from doc 05 §2.1
enforced by server checks.

## Phase 8 — Scale and hardening

- Account period balance snapshots and query tuning on 1M+ lines.
- Partition `journal_lines` and `audit_logs` when thresholds are reached.
- Read replica for reports.
- Load test targets from doc 01 with a written report.
- Backup restore drill and rollback drill.
- Security review, dependency update pass, rate-limit tuning.
- Observability dashboards and alerts live.
- Permission set: no new keys. Uses the keys from Phases 0–7 (doc 05 §2.1).

Exit criteria: load test report passes targets; restore drill succeeds within RTO; no open
critical security finding.

## Phase 9 — Open-source release

- Full documentation set and screenshots.
- Demo dataset and one-command local start.
- Changelog and version tags; `v1.0.0` release.
- Public roadmap and contribution guide.
- Permission set: no new keys. Documentation, demo data, and release work only (doc 05 §2.1).
