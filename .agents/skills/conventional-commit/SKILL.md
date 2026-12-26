---
name: conventional-commit
description: Stage changes safely and create an English Conventional Commit on a feature branch (never main).
disable-model-invocation: true
---

# Conventional Commit

User-invoked only. Never run autonomously.

1. **Check branch:** Run `git branch --show-current`. Abort if on `main`; commits belong on `type/<slug>` branches (`feat/`, `fix/`, `docs/`, `refactor/`, `test/`, `chore/`, `ci/`, `build/`).
2. **Inspect status & diff:** Run `git status` and `git diff` to ensure no `.env`, API keys, `.db` files, `.agents/plans/` drafts, or unrelated edits are included.
3. **Stage explicitly:** Stage only the intended files with `git add <paths>` (avoid blind `git add -A` when untracked files exist).
4. **Compose message:** Write an English Conventional Commit matching commitizen types:
   `<type>(<optional-scope>): <imperative summary>` (lowercase, concise, no trailing period).
5. **Sync warning:** If the branch is behind `main` and review has **not** started, rebase onto `origin/main` (never merge `main` into the branch) so `cz check` passes. Once review starts, add normal fix commits only.
6. **Commit & verify:** Create the commit and verify with `git log -n 2 --oneline` and `uv run cz check --rev-range origin/main..HEAD` when commitizen is installed.
