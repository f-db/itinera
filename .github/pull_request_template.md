<!-- Use "Part of #<issue>" on non-final PRs and "Closes #<issue>" only on the final PR. -->
Closes #

## What changed and why

- Summarize the user-facing or engineering change and how it satisfies the linked issue's acceptance criteria.

## Decisions

- Document notable design choices, trade-offs, or deviations (or write "None beyond `docs/spec.md`.").

## Tests in this PR

- List unit, Vitest, and/or E2E tests added or updated and the commands run with results.

## Review guide

- Point the reviewer to the key files/order to read and highlight anything that needs extra scrutiny.

## Known gaps

- Note any deferred items, follow-up issues, or unverified environments (or write "None.").

## Quality checklist

- [ ] Every AI-assisted code, test, and doc change was read, understood, and verified by a human against `docs/spec.md`.
- [ ] Spec-sync & doc-sync checked (`docs/spec.md`, `docs/backlog.md`, `AGENTS.md`, `.agents/docs/`, `.agents/skills/`, `README.md`, `docs/report.md` updated if needed).
- [ ] English only in code, identifiers, UI strings (`i18n/en.ts`), docs, commits, and PR title/body; Conventional Commits used (`origin/main..HEAD` rebased before review for `cz check`).
- [ ] Static checks and tests pass locally: `ruff check .`, `ruff format --check .`, `mypy backend`, `pytest` (`>= 90%` backend coverage), frontend `test`/`lint`/`format:check`/`typecheck`/`build`, and E2E (`--no-cov`) where applicable.
- [ ] OpenAPI contract regenerated (`uv run python backend/scripts/export_openapi.py` and `npm --prefix frontend run gen:api`) and diff clean if API changed.
- [ ] No disabled lint/type rules (`# noqa`, `type: ignore`, `eslint-disable`, `@ts-ignore`, `@ts-expect-error`, `any`, `pragma: no cover`), no skipped tests, no lowered thresholds, and no secrets or `.db` files.
- [ ] RPAC plan recorded in `docs/plans/NNN-task.md` (and hand-written critical boundary tests logged) for feature tasks.
