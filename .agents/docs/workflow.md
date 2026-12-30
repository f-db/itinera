# Workflow

Operational workflow for humans and coding agents working on Itinera.

## RPAC cycle (`Research -> Plan -> Act -> Consolidate`)

1. **Research:** Read the issue's acceptance criteria in `docs/backlog.md`, the linked `docs/spec.md` sections and `BR-*` rules, and the touched source files.
2. **Plan:** For feature tasks, copy [docs/plans/000-template.md](../../docs/plans/000-template.md) to `docs/plans/NNN-task.md`. Keep temporary drafts and scratch notes in `.agents/plans/` (gitignored).
3. **Act:** Implement in small, typed steps. Add unit/Vitest/E2E tests in the same PR. Regenerate OpenAPI types when contracts change.
4. **Consolidate:** Run all checks, perform a fresh-eyes `/self-review`, complete human review, and promote any recurring lesson into `AGENTS.md`, `.agents/docs/`, or `.agents/skills/`.

### Context hygiene (`/clear`)

- Run `/clear` between RPAC phases to stay in the context Smart Zone (~100K tokens).
- Persist decisions, file lists, and verification results inside `docs/plans/NNN-task.md` (or `.agents/plans/`) before clearing so the next phase resumes cleanly without re-reading the entire conversation.

## Fresh-eyes `/self-review`

Before opening a PR (ideally after `/clear`), review `git diff origin/main...HEAD` against **only** the issue acceptance criteria and `docs/spec.md`:

- Verify every acceptance criterion and `BR-*` rule is met with no silent divergence.
- Check for magic numbers, boolean flag parameters, disabled lint/type rules, skipped tests, missing `404`/`422` cases, or accidental §11 scope creep.
- Check that no secrets, `.env`, `.db` files, or `.agents/plans/` drafts are staged.

## Git flow & `cz check` rebase-before-review rule

- **Branches:** cut from an up-to-date `main` as `type/<slug>` in kebab-case (`feat/`, `fix/`, `test/`, `docs/`, `chore/`, `ci/`, `build/`, `refactor/`). Never commit or push directly to `main`.
- **Commits & PR titles:** Conventional Commits in English (`feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`, `build`).
- **Syncing behind `main`:** `ci.yml` runs `cz check` on `origin/main..HEAD`. **Before review starts**, update stale branches **via rebase only** — never `Merge branch 'main' into ...`:
  ```bash
  git fetch origin
  git rebase origin/main
  git push --force-with-lease
  ```
  If API contracts changed on `main`, regenerate `backend/openapi.json` (`uv run python backend/scripts/export_openapi.py`) and `frontend/src/types/api.d.ts` (`npm --prefix frontend run gen:api`) right after rebasing.
- **Once review starts:** address feedback with normal new commits only (no destructive force push).
- **Merging:** merge into `main` via **Merge Commit** only after `>= 1` approval from the other maintainer, all required CI checks green, and all review conversations resolved.
- **Multi-PR issues:** land backend before frontend/E2E. Use `Part of #<issue>` on non-final PRs; use `Closes #<issue>` only on the final PR when all acceptance criteria are complete.

## Spec-sync & Doc-sync rules

- **Spec-sync:** If implementation uncovers a gap or requires diverging from `docs/spec.md`, stop and update `docs/spec.md` in the **same reviewed PR**. Never ship silent divergences.
- **Doc-sync:** Any PR that makes `docs/backlog.md`, `AGENTS.md`, `.agents/docs/`, `.agents/skills/`, `README.md`, or `docs/report.md` obsolete updates it in the same PR.

## Human review & hand-written tests

- **Mandatory human review:** No AI-assisted code, test, or doc change reaches `main` without a human reading, understanding, and verifying it against `docs/spec.md`.
- **Hand-written critical boundary tests:** Per `docs/backlog.md` DoD and `docs/spec.md` §9.1, boundary tests for the location parser (`M1-01`), domain math/densification/RDP (`M2-03`), GPX parse/build (`M3-01`), coverage/warnings/compare (`M4-01`), and radar bbox/cache TTL (`M5-01`) must be written by hand (not AI-generated) and logged in the task's `docs/plans/NNN-task.md`.

## Agent boundaries (`opencode.jsonc`)

Agents operate under least privilege:

- **Denied:** `gh pr merge`, `gh pr review`, force push (`--force` / `-f`), pushing to `main`, `git reset --hard`, and `rm -rf` / `rm -fr`.
- **User-invoked skills only:** `conventional-commit` and `pr-handover` carry `disable-model-invocation: true` and run only when explicitly requested by a human.
- **Always escalate to a human:** resolving PR review threads, changing branch protection or GitHub settings, approving/merging PRs, or making scope-cut decisions (`M6-04`).
