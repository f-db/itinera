---
name: pr-handover
description: Run pre-PR checks, fresh-eyes review checklist, and draft a complete PR handover using the repo template.
disable-model-invocation: true
---

# PR Handover

User-invoked only. Never merge, approve, or review PRs (`gh pr merge` / `gh pr review` are prohibited).

1. **Confirm branch & sync:** Verify you are on `type/<slug>` (not `main`). Before review starts, confirm the branch is rebased on `origin/main` (never merged from `main`) so `cz check` passes.
2. **Run local gates:** Confirm all relevant checks pass and report actual output:
   - Backend: `uv run ruff check . && uv run ruff format --check . && uv run mypy backend && uv run pytest`
   - Frontend: `npm --prefix frontend run test && npm --prefix frontend run lint && npm --prefix frontend run format:check && npm --prefix frontend run typecheck && npm --prefix frontend run build`
   - Contract & E2E (when touched): `git diff --exit-code -- frontend/src/types/api.d.ts`, `uv run pytest backend/tests/e2e --no-cov`.
3. **Fresh-eyes `/self-review`:** Review `git diff origin/main...HEAD` against the issue acceptance criteria and `docs/spec.md`. Flag any disabled lint/type rules, skipped tests, magic numbers, secrets, or §11 scope creep.
4. **Spec/doc sync:** Confirm `docs/spec.md`, `docs/backlog.md`, `AGENTS.md`, `.agents/docs/`, `.agents/skills/`, `docs/plans/NNN-task.md`, `README.md`, or `docs/report.md` were updated if made obsolete.
5. **Draft handover:** Provide an English Conventional Commit PR title and a body following `.github/pull_request_template.md`, using `Part of #<issue>` for non-final PRs and `Closes #<issue>` only on the final PR.
6. **Human handoff:** Instruct the human to review every AI-assisted line, push the branch, open the PR, request review from the other maintainer, and merge only after approval, green checks, and resolved threads.
