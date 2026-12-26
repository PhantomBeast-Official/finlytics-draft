# 06 — Delivery Workflow

Status: `DRAFT`

This document defines how work moves from an idea to production. It follows the project
owner's rules: both `main` and `test` are protected, and nothing is pushed to them directly.

## 1. Branch model

| Branch | Role | Who writes |
|--------|------|------------|
| `main` | Production source of truth | Only through a Pull Request from `test` |
| `test` | Staging / integration branch | Only through a Pull Request from a work branch |
| `dev-001-bd/<topic>` | One task, one branch | The developer working on that task |

`main` keeps the record of what is live in production. `test` holds the updates that are
coming to testing. Do not start work from any other branch.

Rules for work branches:

1. Before any work, fetch all remote branches and remove refs for deleted branches:
   `git fetch origin --prune`. Then create the branch from the latest `origin/test`:
   `git switch -c dev-001-bd/<topic> origin/test`.
2. One topic per branch. Do not mix a schema change and a UI feature in one branch.
3. Never push directly to `main` or `test`. Never force push.
4. Use small WIP commits. Each commit does one thing and builds on the one before.
5. One commit changes at most 50 lines of code, not counting comments or descriptions. If one
   process cannot finish in 50 lines, the commit may add more lines to finish that process,
   with full learning comments.
6. WIP commits may include `[skip ci]` in the message so branch pushes do not start pipelines.
   Remove it from the final commit before opening the PR so the PR pipeline runs.
7. Do not edit `.github/workflows/` inside a feature branch. CI changes get their own branch and PR.
8. Local lint, typecheck, and relevant tests run on the final commit before opening the PR.
9. The developer checks locally, shows the result to the owner, and gets permission before
   pushing to `origin`.

Author identity for developer commits:

```text
name:  dev-001-bd
email: 373930254+dev-001-bd@users.noreply.github.com
```

The account has Write access as a collaborator. It is not the owner account. All workflows,
rules, and merges stay under the owner (`@PhantomBeast-Official`).

## 2. Commit message format

```text
<type>(<scope>): <short summary>

Why: <one or two sentences about the problem this solves>
```

Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`, `build`.

Example: `docs(architecture): add database blueprint`.

Add `[skip ci]` at the end of the summary only on WIP commits. The final commit that opens
the PR must not have it, or the PR pipeline will not run.

## 3. Pull Request flow

### Step 1 — Work branch → `test`

1. Push the work branch to `origin`.
2. Open a Pull Request from `dev-001-bd/<topic>` into `test`.
3. The PR pipeline runs the full CI: install, lint, typecheck, unit tests, integration tests
   with PostgreSQL and Redis, build, and staging deploy.
4. Staging preview updates from the PR pipeline.
5. Keep `test` frozen while verifying the preview: no other merge into `test` during this check.
6. Verify the preview: login, the changed screens, API health, and the changed calculations.
7. CODEOWNERS requires owner review on every file. The owner merges or rejects the PR. The
   developer does not merge into `test`.
8. After merge, the head branch is deleted (`Automatically delete head branches` or manual
   delete). Delete the local branch too: `git branch -d dev-001-bd/<topic>`.

### Step 2 — `test` → `main` (promotion)

1. After `test` is approved and verified, open a Pull Request from `test` into `main`.
2. Use a **merge commit** (`--no-ff`), not squash and not rebase. This records a clear release
   boundary so the whole release can be reverted with one commit.
3. Production deploy runs from the merge pipeline with a manual approval gate on the
   `production` GitHub environment.
4. After deploy, verify:
   - production environment variables and secrets are present and valid;
   - database migrations are applied and the migration table matches the release;
   - `/health/live` and `/health/ready` return success;
   - smoke check: login, open one posted report, render one document.
5. If smoke check fails, roll back to the previous release tag (see section 7).

## 4. CI pipeline design (created in its own branch)

Workflow files live in `.github/workflows/`. CODEOWNERS gives `.github/` to the owner, so a
workflow change always needs owner review. Stages in order:

| Stage | Jobs | When |
|-------|------|------|
| `validate` | install from lockfile, lint, typecheck, commit message check | every PR and protected branch |
| `test` | unit tests; integration tests with Postgres and Redis services; migrate fresh DB; API tests | every PR and protected branch |
| `build` | build API, worker, web; build container images | PR and protected branches |
| `security` | dependency audit, secret detection | PR and protected branches |
| `deploy-staging` | run migrations, deploy preview from PR / `test` | PR to `test` and `test` |
| `deploy-production` | migrate with backup, deploy, health verify | `main` after approval |
| `verify-production` | live health and smoke checks | after production deploy |

Pipeline rules:

- Concurrency groups serialize deploys per environment; only one migration runs at a time.
- Caches speed up installs but never hide a lockfile change.
- Test jobs use real PostgreSQL and Redis service containers, not mocks, for repository and API tests.
- Failing security job blocks merge.
- Production jobs only run from protected `main` and the `production` environment.
- A branch protection rule on `test` should later require the CI checks before merge.

## 5. Database migrations in delivery

1. Migration files are committed with the code that needs them.
2. CI applies migrations to a fresh test database on every PR; this must pass before merge.
3. Before production migration: backup + restore point.
4. Migrations run once per deploy from a dedicated job, never from API startup.
5. Big changes use expand → backfill → switch → contract across releases.
6. No destructive down migrations in production; fix forward.

## 6. Environments and secrets

| Environment | Branch | URL | Variables |
|-------------|--------|-----|-----------|
| Local | work branch | localhost | `.env` (ignored by git) |
| Preview / Staging | `test` via PR | preview URL from pipeline | GitHub Actions secrets and variables for `staging` |
| Production | `main` | production URL | GitHub Actions secrets for the `production` environment |

Secrets rules:

- Never commit tokens, passwords, or private keys.
- Never paste secrets into chat. Save them as GitHub Actions secrets or Freebuff project secrets.
- Production secrets are visible only to protected branches and the `production` environment.
- Changing a secret is audited and does not need a code change.
- The developer's `GH_TOKEN` is only for git and Pull Request operations. It is stored as a
  Freebuff project secret and is never written into a file, a commit, or a command.

## 7. Release and rollback

- Every production deploy is tagged `vMAJOR.MINOR.PATCH` on the release merge commit.
- Rollback options, in order of preference:
  1. Revert the release merge commit through a new PR into `main` and redeploy.
  2. Redeploy the previous tag's images when no schema change is involved.
- Schema rollback is forward-only: write a corrective migration and release it.
- After any rollback, run the same post-deploy verification as a normal release.

## 8. Definition of Done

A task is done only when all are true:

- [ ] Code follows the blueprint and has the required learning comments.
- [ ] Unit tests cover domain math or rules changed.
- [ ] Integration test covers the API or repository path changed.
- [ ] Local lint, typecheck, and tests pass on the final commit.
- [ ] Docs updated when behavior or design changed.
- [ ] Owner gave permission to push; work branch is pushed; PR into `test` is open.
- [ ] Owner reviewed and merged the PR; merged branch is deleted.
- [ ] Preview verified on staging before promotion.
- [ ] Production verified after promotion (variables, migrations, health, smoke).
