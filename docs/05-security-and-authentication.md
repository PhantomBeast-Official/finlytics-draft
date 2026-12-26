# 05 — Security and Authentication

Status: `DRAFT`

## 1. Authentication

| Step | Rule |
|------|------|
| Password storage | Argon2id with per-user salt; rehash on login when parameters change |
| Password policy | Minimum 12 characters; block the 10,000 most common passwords; no forced rotation |
| Email verification | Required before first company access |
| Login | Email + password; generic error "invalid email or password" for any failure |
| Access token | Short-lived JWT (15 minutes) with `sub`, `session_id`, `iat`, `exp`; never carries permissions |
| Refresh token | Random 256-bit value stored hashed; rotated on every use; 30-day idle expiry |
| Reuse detection | If an already-rotated refresh token is used, revoke the whole token family and alert |
| Logout | Revoke current session; "log out everywhere" revokes all sessions of the user |
| MFA | TOTP with recovery codes; required for owners and platform admins in Phase 1 |
| Brute force | Login rate limit per IP and per email; exponential backoff; failed attempts audited |

Tokens are stored by the web app in `httpOnly`, `secure`, `SameSite=Lax` cookies. The web app
never stores tokens in `localStorage`.

## 2. Authorization (RBAC)

- A **membership** connects a user to a company with one role.
- A **role** is a named set of permission keys, for example `accounting.journal.post`.
- Permissions are checked on the server at the start of each use case. UI hiding is only a hint.
- Data scope: `company` (all branches) or selected branches from `membership_branches`.
- Object-level checks: a user with branch access cannot read another branch's invoice when the
  role is branch-scoped.
- Platform admin is a separate, non-tenant role: only for onboarding and support, every action audited.

Default system roles:

| Role | Permission keys |
|------|-----------------|
| Owner | All company permission keys, including `role.manage`, `membership.manage`, `approval.decide`, and `api_key.manage` |
| Accountant | `accounting.account.*`, `accounting.journal.*`, `accounting.period.close`, `accounting.period.reopen`, `accounting.report.read`, `accounting.solvency.read`, `accounting.tax_report.read`, `accounting.expense.manage`, `sales.invoice.post`, `purchasing.bill.post`, `document.read` |
| Sales | `party.read`, `party.manage`, `sales.quotation.manage`, `sales.order.manage`, `sales.invoice.manage`, `sales.receipt.manage`, `sales.credit_note.manage`, `sales.report.read`, `document.read` |
| Purchasing | `party.read`, `party.manage`, `purchasing.order.manage`, `purchasing.bill.manage`, `purchasing.payment.manage`, `purchasing.debit_note.manage`, `purchasing.report.read`, `accounting.expense.manage`, `document.read` |
| Storekeeper | `inventory.item.read`, `inventory.item.manage`, `inventory.stock.adjust`, `inventory.stock.transfer`, `inventory.report.read` |
| HR | `hr.employee.read`, `hr.employee.manage`, `hr.attendance.manage`, `hr.leave.request`, `hr.leave.approve`, `hr.salary_structure.manage`, `hr.payroll.read`, `hr.payroll.run`, `hr.payroll.post`, `document.read` |
| Branch Manager | `accounting.report.read`, `accounting.solvency.read`, `sales.report.read`, `purchasing.report.read`, `inventory.report.read`, `hr.employee.read`, `approval.decide`, `document.read` (limited to own branch) |
| Auditor | `accounting.account.read`, `accounting.journal.read`, `accounting.report.read`, `accounting.solvency.read`, `sales.report.read`, `purchasing.report.read`, `inventory.report.read`, `hr.employee.read`, `hr.payroll.read`, `audit.read`, `audit.export`, `document.read` |

In the role table, `module.*` means every key under that prefix that is listed in the registry
below. A new key must be added to the registry before any role can use it.

### 2.1 Permission registry by roadmap phase

Each roadmap phase lists the permission keys it delivers. A key that is not in this table is
not a valid permission. Phase 8 and Phase 9 add no keys.

| Phase | Permission keys |
|-------|-----------------|
| Phase 0 — Foundation | None. Health endpoints are public and expose no tenant data. |
| Phase 1 — Identity and tenancy | `company.manage`, `branch.manage`, `membership.manage`, `role.manage`, `fiscal_year.manage`, `audit.read` |
| Phase 2 — Accounting core | `accounting.account.read`, `accounting.account.manage`, `accounting.journal.read`, `accounting.journal.create`, `accounting.journal.post`, `accounting.journal.reverse`, `accounting.period.close`, `accounting.period.reopen`, `accounting.report.read`, `accounting.solvency.read` |
| Phase 3 — Parties, sales, documents | `party.read`, `party.manage`, `sales.quotation.manage`, `sales.order.manage`, `sales.invoice.manage`, `sales.invoice.post`, `sales.receipt.manage`, `sales.credit_note.manage`, `sales.report.read`, `document.read`, `document.manage` |
| Phase 4 — Purchasing and expenses | `purchasing.order.manage`, `purchasing.bill.manage`, `purchasing.bill.post`, `purchasing.payment.manage`, `purchasing.debit_note.manage`, `purchasing.report.read`, `accounting.expense.manage`, `accounting.tax_report.read` |
| Phase 5 — Inventory | `inventory.item.read`, `inventory.item.manage`, `inventory.stock.adjust`, `inventory.stock.transfer`, `inventory.report.read` |
| Phase 6 — HR and payroll | `hr.employee.read`, `hr.employee.manage`, `hr.attendance.manage`, `hr.leave.request`, `hr.leave.approve`, `hr.salary_structure.manage`, `hr.payroll.read`, `hr.payroll.run`, `hr.payroll.post` |
| Phase 7 — Enterprise features | `accounting.currency.manage`, `accounting.fixed_asset.manage`, `accounting.budget.manage`, `approval.rule.manage`, `approval.decide`, `notification.read`, `api_key.manage`, `webhook.manage`, `audit.export`, `data.import`, `data.export`, `report.snapshot.issue` |
| Phase 8 — Scale and hardening | No new keys. Uses the keys from Phases 0–7. |
| Phase 9 — Open-source release | No new keys. Documentation, demo data, and release work only. |

Deny by default: a permission that is not granted is refused with HTTP 403 and an error code.

## 3. Tenant isolation

Tenant isolation is a security boundary, not a filter.

1. `company_id` comes from the session/URL context resolved by middleware, never from request body.
2. Every repository method requires a `companyId` parameter.
3. Composite foreign keys prevent cross-company references at the database level.
4. Automated tests create two companies and verify every endpoint returns 404/403 for the other tenant's ids.
5. Database role for the API has no `BYPASSRLS`; optional PostgreSQL RLS policies are added in Phase 8 hardening.

## 4. Web and API hardening

- HTTPS only; HSTS enabled; HTTP redirects to HTTPS.
- Secure headers: CSP, `X-Content-Type-Options`, `Referrer-Policy`, frame deny on app pages.
- CORS allowlist of known web origins; credentials only from those origins.
- CSRF protection for cookie-authenticated state-changing requests (double-submit token + origin check).
- Input validation with zod schemas at the controller boundary; reject unknown fields.
- Output encoding in UI; templates never use `dangerouslySetInnerHTML` with user data.
- PDF templates are rendered in a sandboxed Chromium with network access disabled.
- File uploads: size limit, type allowlist, random stored names, virus scan hook, served from storage with signed URLs.
- SQL only through Prisma or parameterized queries; no string-built SQL with user input.
- SSRF protection: user-provided URLs are never fetched by the server.
- Dependency and secret scanning in CI; Dependabot-style updates reviewed before merge.
- Error responses never expose stack traces in production; `request_id` is returned for support.

## 5. Audit log

Logged actions include login success/failure, session revoke, membership and role changes,
document posting/voiding/reversal, period close/reopen, settings changes, exports, and
platform admin actions.

Each row: `company_id`, `actor_user_id`, `action`, `entity_type`, `entity_id`, `before_json`,
`after_json`, `ip`, `user_agent`, `request_id`, `created_at`. Rows are append-only.
Sensitive values (password hashes, tokens, full bank numbers) are redacted before writing.

## 6. Secrets and configuration

- No secret in code, tests, or commit history.
- Local: `.env` files ignored by git; `.env.example` lists names with no real values.
- CI: GitHub Actions secrets, masked; production secrets restricted to the `production` environment and protected branches.
- Validation: environment schema fails fast at boot when a required variable is missing.
- Rotation: documented procedure for JWT signing keys, database passwords, storage keys, and email keys.

## 7. Data protection

- Encryption in transit (TLS) and at rest (managed disk encryption, storage bucket encryption).
- Backups encrypted; restore tested at least per release.
- PII minimization: collect only what a business record needs.
- Sensitive employee and bank fields encrypted at application level.
- Accounting records follow legal retention rules; "delete account" anonymizes personal data
  without breaking posted financial records.
- Data export per company in a portable format and audit log export for compliance.

## 8. Threat summary

| Threat | Control |
|--------|---------|
| Credential stuffing | Rate limits, MFA, breached-password check, audit alerts |
| Session theft | Short access token, rotating refresh token, httpOnly cookies, revoke family on reuse |
| Cross-tenant access | Mandatory company scope, composite FKs, isolation tests |
| Privilege escalation | Server-side permission checks, roles managed by owner only, audited |
| Invoice or statement tampering | Posted records immutable, document hash + verify code |
| Injection | ORM/parameterized SQL, schema validation, output encoding |
| DoS on expensive endpoints | Redis rate limits, queue for PDFs, request size limits |
| Insider misuse | Least privilege, immutable audit log, separation of duties |
| Backup loss | PITR + off-site copy + restore drills |
