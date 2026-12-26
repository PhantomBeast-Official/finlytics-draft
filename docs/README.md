# Finlytics Documentation

Finlytics is an open-source business management and accounting records platform.
These documents are the blueprint. Code follows these documents.

## Reading order

| # | Document | What you learn |
|---|----------|----------------|
| 01 | [Vision and scope](01-vision-and-scope.md) | What Finlytics does, what it does not do, who uses it |
| 02 | [System architecture](02-system-architecture.md) | Stack, modules, scale, load balancing, rate limiting |
| 03 | [Database blueprint](03-database-blueprint.md) | Conventions, multi-tenancy, core tables, money rules |
| 04 | [Accounting engine](04-accounting-engine.md) | Double-entry posting, statements, solvency ratios, stock valuation |
| 05 | [Security and authentication](05-security-and-authentication.md) | Login, tokens, permissions, tenant isolation, audit |
| 06 | [Delivery workflow](06-delivery-workflow.md) | Branches, Pull Requests, CI/CD, migrations, releases |
| 07 | [Roadmap](07-roadmap.md) | Build phases and exit criteria |

## Status key

- `DRAFT` — written, waiting for review in a Pull Request.
- `APPROVED` — reviewed and merged into `test`.
- `RELEASED` — merged into `main`.

## Rule

When code and a document disagree, stop and fix one of them in the same Pull Request.
These documents are the source of truth for design decisions.

## Related repository files

| File | Purpose |
|------|---------|
| [README.md](../README.md) | Project overview and stack |
| [CONTRIBUTING.md](../CONTRIBUTING.md) | How to contribute |
| [SECURITY.md](../SECURITY.md) | How to report a vulnerability |
| [CODE_OF_CONDUCT.md](../CODE_OF_CONDUCT.md) | Community behavior rules |
| [LICENSE](../LICENSE) | MIT license |
| [AGENTS.md](../AGENTS.md) | Rules for AI coding assistants |
| [.gitignore](../.gitignore) | Files git must not track |
| [.editorconfig](../.editorconfig) | Shared editor formatting |
| [.gitattributes](../.gitattributes) | Line endings and binary files |
| [docs/adr/README.md](adr/README.md) | Architecture decision records |
