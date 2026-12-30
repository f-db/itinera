# NNN — Short Task Title

> Copy this file to `docs/plans/NNN-task.md` for feature tasks. Keep temporary working drafts in `.agents/plans/` (gitignored). Remove placeholder notes before opening the PR.

- **Issue:** `#<number>` (`M?-??`)
- **Branch:** `<type>/<slug>`
- **Owner:** `@<github-handle>`
- **Date:** `YYYY-MM-DD`
- **Spec references:** `docs/spec.md` §X.Y, `BR-?`

## 1. Research

- **Context & goal:** Brief summary of what the issue asks for and why.
- **Touched modules:** Existing files and layers inspected (`api/`, `services/`, `repositories/`, `clients/`, `domain/`, `frontend/src/`, `tests/`).
- **Constraints & non-goals:** Relevant `docs/spec.md` §11 exclusions, invariants, and out-of-scope items.
- **Resolved decisions:** Key design choices made before coding (and any alternatives rejected).

## 2. Plan

1. Step 1 — exact files to create or edit and expected behavior.
2. Step 2 — ...
3. Step 3 — ...

- **Files to create / modify:**
  - `path/to/file` — purpose
- **OpenAPI / TypeScript contract impact:**
  - [ ] No contract change
  - [ ] Contract changed — run `uv run python backend/scripts/export_openapi.py` and `npm --prefix frontend run gen:api`
- **Test strategy:**
  - Backend unit tests (`tmp_path` SQLite, never `:memory:`, AAA, `@pytest.mark.parametrize`, `respx` / fakes / spies).
  - Frontend Vitest tests (`node` env, colocated `*.test.ts`, mocked `fetch` via `vi`).
  - E2E tests (Playwright + `pytest-bdd` + single-page Page Objects, offline `page.route`, `--no-cov`).
- **Hand-written critical boundary tests** *(required per DoD & `docs/spec.md` §9.1 for location parser, domain math/densification/RDP, GPX parse/build, coverage/warnings/compare, radar bbox/cache)*:
  - [ ] Not applicable for this task
  - [ ] Written by hand (not AI-generated) — list files and edge cases:
    - `backend/tests/unit/...` — boundary cases covered
- **Verification commands:**
  - `uv run ruff check . && uv run ruff format --check . && uv run mypy backend`
  - `uv run pytest`
  - `uv run pytest backend/tests/e2e --no-cov` *(when applicable)*
  - `npm --prefix frontend run test && npm --prefix frontend run lint && npm --prefix frontend run format:check && npm --prefix frontend run typecheck && npm --prefix frontend run build` *(when applicable)*

## 3. Act

- **Execution notes:** Deviations from the plan, surprises, or follow-up items discovered while implementing.
- **Commits / PRs:** List branch commits and PR link(s) (`Part of #<issue>` on non-final PRs; `Closes #<issue>` only on the final PR).
- **Spec / doc sync:** Confirm updates to `docs/spec.md`, `docs/backlog.md`, `AGENTS.md`, `.agents/docs/`, `.agents/skills/`, `README.md`, or `docs/report.md` (or state `None needed`).
- **Fresh-eyes `/self-review` findings:** Issues caught reviewing `git diff` against the acceptance criteria and `docs/spec.md`, and how they were fixed.

## 4. Consolidate

- **Recurring lessons:** Patterns or gotchas promoted to `AGENTS.md`, `.agents/docs/`, or `.agents/skills/` (or `None`).
- **Human review checklist:**
  - [ ] Every AI-assisted code, test, and doc line was read, understood, and verified against `docs/spec.md`.
  - [ ] Hand-written critical boundary tests (if applicable) are committed and listed above.
  - [ ] All acceptance criteria and required local checks pass cleanly.
