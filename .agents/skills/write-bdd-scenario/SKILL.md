---
name: write-bdd-scenario
description: Write deterministic offline Playwright + pytest-bdd + Page Object E2E scenarios under backend/tests/e2e/.
---

# Write BDD Scenario

Follow `docs/spec.md` §9.3 and `.agents/docs/conventions.md` for all E2E flows:

1. **Feature file (`backend/tests/e2e/features/`):** Write concise Gherkin in English describing user-visible behavior (tag `@smoke` only for fast cross-OS subsets).
2. **App factory & offline safety:** Boot the real FastAPI app via `app_factory.py` with `tmp_path` SQLite, fixed `now_fn`, fake clients, and empty Google Maps key by default (use explicit override only for failover tests). Keep `page.route` intercepting map tiles with a 1×1 PNG and aborting all other external hosts.
3. **Page Objects (`backend/tests/e2e/pages/`):** One class per page — each knows only its own page. Action methods return `None` and **never** contain `expect(...)` assertions.
4. **Locators:** Follow strict priority order: `get_by_role` -> `get_by_label` -> `get_by_text` -> `get_by_test_id`. Never use CSS/XPath selectors or `time.sleep`. Reuse exact labels from `frontend/src/i18n/en.ts`.
5. **Steps (`backend/tests/e2e/steps/`):** Wire Gherkin steps to Page Objects and place all `expect(...)` assertions here.
6. **Verify:** Build the frontend if changed (`npm --prefix frontend run build`), then run:
   - `uv run pytest backend/tests/e2e --no-cov`
   - `uv run pytest backend/tests/e2e -m smoke --no-cov` (when touching `@smoke`).
7. **Static checks:** Run `uv run ruff check . && uv run ruff format --check . && uv run mypy backend`.
