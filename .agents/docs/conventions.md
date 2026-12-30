# Conventions

Coding, architecture, UI, testing, and scope rules enforced across Itinera.

## Language & Clean Code / SOLID

- **English only** in code, identifiers, comments, UI copy (`frontend/src/i18n/en.ts`), docs, commits, issues, and PRs.
- **SRP & DIP:** Keep modules small and single-purpose. Depend on `typing.Protocol` interfaces in `services/` and inject clocks (`now_fn`) and external clients via `create_app`.
- **Constants & signatures:** Extract named `UPPER_SNAKE_CASE` constants for all thresholds and limits (no magic numbers). Avoid boolean flag parameters; use explicit functions or typed enums/literals.
- **Pure domain:** `backend/app/domain/` uses only the Python standard library — zero network, filesystem, database, or clock side effects.
- **Comments:** Explain *why* for non-obvious invariants only; omit noise comments that restate the code.

## Hard prohibitions

- **Never** disable lint or type checks: no `# noqa`, `type: ignore`, `eslint-disable`, `@ts-ignore`, `@ts-expect-error`, `any`, or `pragma: no cover`.
- **Never** skip tests, delete failing assertions to make CI green, or lower the `>= 90%` backend coverage threshold.
- **Never** hand-edit generated `frontend/src/types/api.d.ts` or write `backend/openapi.json` via shell redirection.
- **Never** commit `.env`, API keys, `.db` files, or `.agents/plans/` drafts.

## Backend (Python 3.13 / FastAPI / SQLite)

- **Tooling (`docs/spec.md` §4.7):** `uv` + `uv.lock`; `ruff` (`py313`, line length 100, rules `E, F, I, B, UP, N, SIM, C90, PT`); `mypy --strict` with Pydantic plugin.
- **Schemas:** Strict Pydantic v2 input models (`extra="forbid"` -> `422`). PATCH accepts partial subsets where omitted fields stay unchanged and explicit `null` clears nullable fields.
- **Crisp `404` vs `422` rule (`docs/spec.md` §4.5):**
  - `404 NotFoundError`: missing primary resource ID in the URL path, or out-of-scenario `day_id` on `GET /api/scenarios/{scenario_id}/export`.
  - `422 DomainValidationError`: missing/cross-parent referenced IDs inside request bodies or relational query params (`stay_place_id`, `from_place_id`, `to_place_id`, `scenario_ids`, reorder `ids`), plus semantic violations (bad permutation, transit fields on `trek`/`road`, invalid profile, bbox `> 0.25 deg²`).
- **Database:** Parameterized `sqlite3` SQL only (no ORM). Enforce `PRAGMA foreign_keys = ON` on every connection and `PRAGMA journal_mode = WAL` at startup. Preserve contiguous `1..n` `position` inside transactions (`BR-3`).
- **Rounding & timestamps:** Store/return UTC ISO 8601 (`YYYY-MM-DDTHH:MM:SSZ`) from `now_fn`; apply `BR-42` rounding rules (`distance_km` 2, elevation/ascent/descent 1, lat/lng 6, percent 1, cost 2, `duration_min` integer).
- **Cross-platform I/O:** Use `pathlib.Path`, explicit `encoding="utf-8"`, and `newline="\n"`.

## Frontend (React / TypeScript 5.x / Vite)

- **Tooling:** Pinned TypeScript 5.x (`strict`), ESLint + `typescript-eslint`, Prettier, committed `package-lock.json`.
- **State & API:** Simple React state in `App.tsx` (no router or global state library). Typed `fetch` client in `frontend/src/api/` built on `frontend/src/types/api.d.ts`, mapping JSON `detail` into typed errors.
- **i18n & HTML:** `<html lang="en">`; all UI strings live in `frontend/src/i18n/en.ts` and are shared with E2E Page Objects.
- **Dual-engine `MapView` (`docs/spec.md` §8.3):** `GoogleMapAdapter` and `LeafletMapAdapter` share the exact same React props contract; provider selection lives in a pure deterministic helper.
- **Accessibility & responsiveness (`docs/spec.md` §8.4):** Every input has a `<label>`; every interactive control has an accessible name (no unlabeled icon buttons); decorative icons use `aria-hidden`; map markers expose place names; `:focus-visible` is visible; dialogs close on `Escape`; zero horizontal overflow at `360 px` and `390 px` widths.

## Testing rules (`docs/spec.md` §9)

- **Backend unit (`pytest`):** Mirrors `backend/app`; typed signatures (`-> None`, `mocker: MockerFixture`); `# Arrange` / `# Act` / `# Assert`; `@pytest.mark.parametrize` on boundaries; temporary SQLite under `tmp_path` (never `:memory:`); `respx` for `httpx` clients; fakes/spies/stubs for retries, fallbacks, and skipped calls; `test_openapi_snapshot.py` verifies `backend/openapi.json`; coverage `>= 90%`.
- **Frontend (`Vitest`):** `node` environment, colocated `*.test.ts`, mocked `fetch` via `vi` covering API client and pure helpers only (no jsdom/RTL, no map rendering tests, no coverage threshold).
- **E2E (`Playwright` + `pytest-bdd` + Page Object):** Run with `--no-cov`. Offline via `page.route` (1×1 PNG for map tiles, abort other external hosts). Zero `time.sleep`. Locator hierarchy: `get_by_role` -> `get_by_label` -> `get_by_text` -> `get_by_test_id` (no CSS/XPath). Each Page Object models one page only, action methods return `None`, and `expect(...)` lives strictly in steps/tests.

## Explicit exclusions (`docs/spec.md` §11)

Do not add: non-trekking or Wikipedia radar layers, Google Routes/Places paid APIs, KML/KMZ, travel-only mode, Plan B segments, global undo/redo, inbox notes, JSON backup/import, reverse geocoding, seed demo data, accounts/login/LAN pairing, database settings UI, hosted cloud deployment, multi-language UI, PostgreSQL, or schema migration frameworks.
