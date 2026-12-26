# 01 — Vision and Scope

Status: `DRAFT`

## 1. What Finlytics is

Finlytics is a multi-company, multi-branch business management system.
It keeps records for the whole business:

- accounting and finance (books, ledgers, statements, solvency ratios),
- sales and customers,
- purchasing and vendors,
- inventory and stock,
- employees, attendance, and HR,
- document generation (invoices, vouchers, statements, certificates),
- management reports.

It is a **records and calculation system**. It records what happened, clears balances,
and produces correct numbers and documents.

## 2. What Finlytics is not

- It is **not** a payment gateway, bank, or mobile financial service (MFS).
- It does not hold customer money, send money, or process card or wallet payments.
- Recording a payment method such as "cash" or "bank transfer" is only a bookkeeping record.

## 3. Who uses Finlytics

| Person | Main needs |
|--------|------------|
| Business owner | Statements, solvency, branch and company overview |
| Accountant | Chart of accounts, journals, bills, invoices, closing periods, reports |
| Sales staff | Customers, quotations, orders, invoices, receipts |
| Purchase staff | Vendors, purchase orders, bills, payments |
| Storekeeper | Items, warehouses, stock in/out, adjustments, transfers |
| HR staff | Employees, attendance, leave, payroll records |
| Branch manager | Branch-level operations and reports |
| Auditor | Read-only access to posted records, audit log, documents |
| Platform admin | Company onboarding, support, with full audit trail |

## 4. Module map

| Module | Scope |
|--------|-------|
| Identity and Access | Users, login, sessions, memberships, roles, permissions |
| Organization | Companies, branches, fiscal years |
| Accounting | Chart of accounts, journal entries, posting, reversal, period close, trial balance, financial statements, solvency ratios |
| Sales | Customers, quotations, sales orders, invoices, receipts, returns |
| Purchasing | Vendors, purchase orders, bills, payments, returns |
| Inventory | Warehouses, items, categories, units, stock movements, valuation, adjustments, transfers |
| HR and Payroll | Departments, designations, employees, attendance, leave, payroll records |
| Documents | Templates, numbering, PDF generation, verification codes |
| Reporting | Financial and operational reports, exports |
| Platform | Audit log, notifications, settings, background jobs |

## 5. Product principles

1. **Double-entry always.** Every money event posts a balanced journal entry.
2. **Integer money.** Amounts are stored as integer minor units (for example: poisha, cents). Never floating point.
3. **Posted records are immutable.** Corrections use reversal entries, never edits or deletes.
4. **Company is the tenant.** Each company is one legal accounting entity with its own books.
5. **Branch is a dimension.** Branches share the company books; transactions carry a branch.
6. **Everything is auditable.** Who did what, when, from which request, for which document.
7. **API-first.** The web app uses the same public API as any future client.
8. **Boring, proven technology.** Learn one clear pattern and repeat it.
9. **Small steps.** Every commit has one purpose and a readable message.

## 6. Non-functional targets

| Area | Target |
|------|--------|
| Correctness | Zero unbalanced journal entries; zero float money |
| Performance | Standard API reads/writes: p95 under 300 ms at 100 concurrent users per company |
| Reports | Trial balance for one company with 1,000,000 journal lines under 3 s after balance snapshots exist |
| Scale | 10,000 companies, 100,000 users; API scales horizontally |
| Availability | 99.9% production target; health checks on every instance |
| Recovery | RPO 15 minutes (point-in-time recovery), RTO 1 hour |
| Security | OWASP ASVS baseline, strict tenant isolation, secrets never in code |
| Localization | BDT default currency; multi-currency columns ready; English now, Bangla later |
| Audit retention | Accounting records kept per company policy; audit log append-only |

## 7. Glossary

| Term | Meaning |
|------|---------|
| Tenant / Company | One legal business entity with its own books and data |
| Branch | A location or unit inside a company |
| Chart of Accounts (COA) | The list of accounts used for bookkeeping |
| Journal entry | Balanced set of debit and credit lines |
| Posting | Making a draft entry final and part of the books |
| Reversal | A new opposite entry that cancels a posted entry |
| Fiscal year | The 12-month accounting year chosen by the company |
| Accounting period | A month inside a fiscal year that can be open, closed, or locked |
| Subledger | Detail behind a control account (receivables, payables, stock) |
| Trial balance | List of account balances that must balance |
| Solvency | Ability to pay long-term debts; measured with ratios |
| AR / AP | Accounts Receivable (customers owe us) / Accounts Payable (we owe vendors) |
| WAC | Weighted Average Cost, a stock valuation method |
| Outbox | Table that stores events to deliver later, so no event is lost |

## 8. Open decisions

These are recorded now and fixed when the related phase starts:

- Regional tax rules (for example Bangladesh VAT and withholding) — Phase 4.
- Fixed assets and depreciation — Phase 7.
- Multi-currency posting — Phase 7.
- Deployment target and cloud provider — before Phase 0 release.
