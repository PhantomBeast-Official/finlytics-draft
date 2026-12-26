# AGENTS.md — Rules for AI coding assistants

Read this file, [README.md](README.md), and [docs/README.md](docs/README.md) before
changing the repository.

## 1. Read before work

- Read the blueprint document for the module you touch.
- Follow [doc 02](docs/02-system-architecture.md) for module borders and layout.
- Follow [doc 03](docs/03-database-blueprint.md) and
  [doc 04](docs/04-accounting-engine.md) for data and accounting rules.
- When code and docs disagree, stop and ask. Fix one in the same Pull Request.

## 2. Git and delivery rules

- Before any work, run `git fetch origin --prune`. It fetches every remote branch and
  removes remote refs for deleted branches.
- `main` keeps the record of what is live in production. Never push to `main`.
  Never force push.
- `test` is staging. Never push to `test` directly.
- Create every work branch from the latest `origin/test`:
  `git switch -c dev-001-bd/<topic> origin/test`.
- One topic per branch. Check locally, show the result, and get owner permission before
  pushing.
- Push your branch only. Open a Pull Request into `test`. The owner reviews and merges.
  Delete the branch after merge.
- Do not edit `.github/workflows/` in a feature branch. CI changes get their own branch.

## 3. Commit rules

- Commit format: `<type>(<scope>): <short summary>` with a `Why:` line.
- One commit changes at most 50 lines of code, not counting comments or descriptions,
  unless one process needs more lines to finish. Add full comments in that case.
- Mark work commits with `[skip ci]` until the branch is ready for the PR pipeline.
- Do not commit secrets, real `.env` files, tokens, or keys.

## 4. Code rules (when code exists)

- TypeScript strict. Modular monolith with the layout in doc 02.
- Money is integer minor units. Never use floating point for money.
- Every line or block gets a clear learning comment that explains why it exists.
- Posted accounting records are immutable. Corrections use reversal entries.
- Every tenant table has `company_id`, and every repository method requires it.
- Tests cover changed domain math and API behavior. Use real PostgreSQL and Redis for
  integration tests.

## 5. Documentation rules

- Keep `docs/` in sync with behavior and design.
- New big decisions get an ADR in `docs/adr/NNNN-title.md`.
- Keep writing short, direct, and in simple English.
