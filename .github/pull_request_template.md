## What changed

<!-- One or two sentences about the change. Link the roadmap phase or issue if one exists. -->

## Why

<!-- The problem this solves or the rule it follows. -->

## Type of change

- [ ] Docs / blueprint
- [ ] Feature
- [ ] Fix / patch
- [ ] CI / workflow (own branch and PR only)
- [ ] Chore / build

## Checks

- [ ] I ran lint, typecheck, and the tests for the changed area locally.
- [ ] I checked the result locally and got owner permission before pushing.
- [ ] I did not edit `.github/workflows/` in a feature branch.
- [ ] Integration tests ran against PostgreSQL and Redis when data or API paths changed.

## Rules checklist

- [ ] Branch created from the latest `origin/test`.
- [ ] One topic per branch; no direct push to `main` or `test`; no force push.
- [ ] Each commit changes at most 50 lines of code unless one process needs more lines
      to finish, with full comments.
- [ ] New code has learning comments that explain why each line exists.
- [ ] Money stays in integer minor units; posted records are immutable.
- [ ] No secrets, tokens, real `.env` files, or keys in the changes.
- [ ] Docs or ADR updated when design, behavior, or permissions changed.

## Screenshots or preview

<!-- For UI changes, add a screenshot or the staging preview link. Delete this section for docs-only changes. -->
