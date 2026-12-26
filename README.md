# Finlytics

Finlytics is an open-source business management and accounting records system for small to
large companies and multi-branch businesses. It keeps the books, calculates financial
statements and solvency ratios, and generates documents.

Finlytics records and calculates. It is not a payment gateway, bank, or mobile financial service.

> Status: Under construction — Phase 0 (Foundation). The architecture blueprint and repository rules are ready for review.

## Modules (planned)

- Identity and access, companies, branches, roles
- Accounting: chart of accounts, journals, posting, closing, statements, solvency ratios
- Sales: customers, quotations, orders, invoices, receipts
- Purchasing: vendors, purchase orders, bills, payments
- Inventory: warehouses, items, stock movements, valuation
- HR and payroll: employees, attendance, leave, payroll
- Documents: invoices, vouchers, statements, certificates with verification
- Reports and audit

## Documentation

- Start here: [docs/README.md](docs/README.md)
- How to contribute: [CONTRIBUTING.md](CONTRIBUTING.md)
- Security policy: [SECURITY.md](SECURITY.md)
- Community rules: [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- AI assistant rules: [AGENTS.md](AGENTS.md)
- Architecture decisions: [docs/adr/README.md](docs/adr/README.md)

## Planned stack

TypeScript monorepo (pnpm workspaces): NestJS API, PostgreSQL + Prisma, Redis + BullMQ,
Next.js web, headless Chromium PDF worker, S3-compatible storage, GitHub Actions CI.

## Delivery rules

- `main` and `test` are protected. No direct pushes and no force pushes.
- Work happens on `dev-001-bd/<topic>` branches created from the latest `origin/test`.
- Pull Requests go to `test` first, then `test` is promoted to `main` with a merge commit.
- The owner (`@PhantomBeast-Official`) reviews every PR through CODEOWNERS and merges or
  rejects it. Merged head branches are deleted.
- See [docs/06-delivery-workflow.md](docs/06-delivery-workflow.md).

## License

Finlytics is open source under the [MIT License](LICENSE).
