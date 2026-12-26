# Contributing to Finlytics

Finlytics is a learning-first, open-source accounting and business records system.
Every change must follow the documentation blueprint and the owner's delivery rules.

## 1. Read first

- [README.md](README.md) — project overview and stack.
- [docs/README.md](docs/README.md) — blueprint index.
- [docs/06-delivery-workflow.md](docs/06-delivery-workflow.md) — full branch, commit, PR, and release rules.
- [AGENTS.md](AGENTS.md) — extra rules for AI coding assistants.

## 2. Branch and PR flow (short version)

1. Fetch all branches and remove stale remote refs: `git fetch origin --prune`.
2. Create one work branch from the latest `origin/test`: `git switch -c dev-001-bd/<topic> origin/test`.
3. Keep `main` as the production record and `test` as staging. Never push to either branch
   directly. Never force push.
4. Make small commits: one topic per branch, at most 50 lines of code per commit unless a
   full process needs more lines. Add full learning comments.
5. Run local lint, typecheck, and relevant tests on the final commit.
6. Show your local result to the owner and get permission before pushing.
7. Push only your branch and open a Pull Request into `test`. The owner reviews and merges
   or rejects it.
8. After merge, delete the branch locally and on GitHub.

Details and exceptions are in [docs/06-delivery-workflow.md](docs/06-delivery-workflow.md).

## 3. Code and documentation rules

- Follow [docs/02-system-architecture.md](docs/02-system-architecture.md) for module borders and layout.
- Follow [docs/03-database-blueprint.md](docs/03-database-blueprint.md) and
  [docs/04-accounting-engine.md](docs/04-accounting-engine.md) for data and accounting rules.
- Money is always an integer in minor units. Never use floating point.
- Every line gets a short learning comment that explains why it exists.
- When code and a document disagree, stop and fix one of them in the same Pull Request.
- New big design decisions get an ADR in [docs/adr/](docs/adr/README.md).

## 4. What not to commit

- No secrets, tokens, passwords, private keys, or real `.env` files.
- No `node_modules`, build output, logs, or local service data. See [.gitignore](.gitignore).
- Do not edit `.github/workflows/` in a feature branch. CI changes get their own branch
  and Pull Request.

## 5. Reporting problems

- Normal bugs and feature ideas: open a GitHub issue.
- Security vulnerabilities: follow [SECURITY.md](SECURITY.md). Do not open a public issue.
- Community behavior is covered by [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## 6. License

By contributing, you agree that your work is released under the [MIT License](LICENSE).
