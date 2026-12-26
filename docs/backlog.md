# Itinera — Delivery Backlog

Version: 2.1

This document is the human-readable GitHub backlog for Itinera. `docs/spec.md` (v2.1) is the single source of truth for behaviour, contracts, and quality rules; every issue traces directly to `docs/spec.md` and to the course rubric.

## At a glance

| Metric | Value |
| :--- | ---: |
| Milestones | 7 (`M0`–`M6`) |
| Issues total | 31 |
| Must-have issues (`M0`, `M1`, `M2`, `M3`, `M6`) | 24 |
| Stretch issues (`M4`, `M5`) | 7 |
| Owners | `@lor3nz03` (16: 12 must + 4 stretch), `@f-db` (15: 12 must + 3 stretch) |
| Milestone ownership | 0 single-owner milestones (every milestone `M0`–`M6` has both owners) |

## Scope and fallback policy

- **Must-have milestones (`M0`, `M1`, `M2`, `M3`, `M6`):** walking skeleton, CI/CD & Docker, trips/places with **dual-engine Google Maps + Leaflet map** and geocoding, scenarios/days/routing with **hand-drawn manual tracks + DEM elevation** and manual transit, **GPX import/export + elevation profile**, mobile E2E, README, report, and `v1.0.0` release.
- **Stretch milestones (`M4`, `M5` — in priority order):**
  1. **M4 — Compare & trip sheet:** scenario comparison (totals, coverage, missed must-sees, warnings) and Markdown/HTML trip sheet export.
  2. **M5 — Trekking Radar (OSM Overpass):** trekking POI discovery (`shelter`, `water`, `nature`, `trails`, `transit`) with 72 h SQLite cache and promote-to-place.
- **Cut rule (`M6-04`):** if time runs out before `M4` or `M5` is complete, skip remaining stretch issues, finish `M6`, and update `docs/spec.md` and `docs/backlog.md` in a reviewed PR moving undelivered stretch items to Section 11 (*Future work*) before tagging `v1.0.0`. Quality evidence (CI, >= 90% backend coverage, Playwright BDD + Page Objects, Docker/GHCR/release, agentic docs/RPAC, cross-platform proof, README/report, protected `main`, cross-review) is never cut.

## Working agreement

### Issue ownership, Git flow, and PR discipline

- Every issue has **one owner**, balanced across backend, frontend, E2E, CI/CD, and docs, with **cross-testing E2E ownership** (`@f-db` tests `@lor3nz03`'s Itinerary & Compare; `@lor3nz03` tests `@f-db`'s GPX & Radar) so no milestone belongs to a single person.
- On multi-PR issues, land backend before frontend/E2E. Non-final PRs link `Part of #<issue>`; only the final PR uses `Closes #<issue>`.
- **Branches:** cut from an up-to-date `main` as `type/<slug>` (`feat/`, `fix/`, `test/`, `docs/`, `chore/`, `ci/`, `build/`, `refactor/`).
- **Commits & branch sync (`cz check` safety):** every commit and PR title uses Conventional Commits in English. Because `ci.yml` runs `cz check` on `origin/main..HEAD`, branches behind `main` **update via rebase only** (`git fetch && git rebase origin/main && git push --force-with-lease`) **before review** — never `Merge branch 'main' into ...`. Once review starts, push only normal fix commits on the branch (no destructive force push). Merge into `main` via Merge Commit after approval, green checks, and resolved threads.
- **OpenAPI & generated types:** regenerate with `uv run python backend/scripts/export_openapi.py` (UTF-8 LF, Windows/Linux/macOS safe) and `npm --prefix frontend run gen:api` after rebasing on `main`.

### Definition of Done (every issue)

- [ ] Work only on issue branch(es), never directly on `main`; PR reviewed with concrete comments, threads resolved, and approved by the other member.
- [ ] **Human review of every AI output:** no AI-assisted code, test, or doc change reaches `main` without human reading, understanding, and verification against `docs/spec.md`.
- [ ] **Spec-sync rule:** if implementation reveals a gap or differs from `docs/spec.md`, stop and update `docs/spec.md` in the same reviewed PR (never ship silent divergences).
- [ ] **Issue closure rule:** close an issue only when all acceptance criteria, all linked PRs, and all required CI checks are green (`Part of #<issue>` on non-final PRs, `Closes #<issue>` only on the final PR).
- [ ] English only in code, identifiers, UI strings (`i18n/en.ts`), docs, commits, issues, and PRs; Conventional Commits in every commit.
- [ ] Tests added in the same PR: `pytest` AAA/parametrized unit tests with fakes/mocks/spies (`respx`, temporary SQLite under `tmp_path`, never `:memory:`), Vitest tests for API client/pure client helpers, and/or Playwright + `pytest-bdd` + Page Object E2E flows.
- [ ] Critical pure-logic boundary tests (location parser, domain math/densification/RDP, GPX parse/build, coverage/warnings/compare, radar bbox/cache) are **hand-written** (not AI-generated) and logged in the RPAC plan.
- [ ] Backend coverage `>= 90%` (`uv run pytest`); E2E runs pass `--no-cov`; no disabled lint/type rules (`# noqa`, `type: ignore`, `eslint-disable`, `@ts-ignore`, `any`, `pragma: no cover`), no skipped tests, no lowered thresholds.
- [ ] Static checks pass: `ruff check .`, `ruff format --check .`, `mypy backend`, and frontend `test`, `lint`, `format:check`, `typecheck`, `build`, `gen:api` diff clean.
- [ ] Contract changes regenerate `backend/openapi.json` via `backend/scripts/export_openapi.py` and `frontend/src/types/api.d.ts`.
- [ ] **Doc-sync rule:** any PR that makes `docs/backlog.md`, `AGENTS.md`, `.agents/skills/`, `README.md`, or `docs/report.md` obsolete updates it in the same PR.
- [ ] Feature tasks record an RPAC plan in `docs/plans/NNN-task.md` and consolidate recurring lessons into `AGENTS.md` or `.agents/skills/`.

### Explicit exclusions

Nothing from `docs/spec.md` §11 enters the repository: no non-trekking Radar layers or Wikipedia radar, no Google Routes/Places paid APIs, no KML/KMZ, no travel-only mode, no Plan B, no global undo/redo, no inbox, no JSON backup, no reverse geocoding, no seed demo data, no accounts/login/LAN pairing, no hosted cloud deployment, no multi-language UI, no PostgreSQL/migration frameworks.

---

## Milestones

| Milestone | Priority | Issues | Owners | Exit criteria (summary) | Title |
| :--- | :---: | ---: | :---: | :--- | :--- |
| `M0` | must | 6 | 3 `@f-db` / 3 `@lor3nz03` | All M0 issues closed; `main` protected with all 11 required CI checks green; multi-arch image built. | M0 - Foundations & walking skeleton |
| `M1` | must | 4 | 1 `@f-db` / 3 `@lor3nz03` | All M1 issues closed; dual-engine MapView (Google Maps + Leaflet fallback) works; E2E flow 1 + failover green. | M1 - Trips, places, maps & geocoding |
| `M2` | must | 7 | 4 `@f-db` / 3 `@lor3nz03` | All M2 issues closed; BRouter routing, manual hand-drawn tracks with DEM elevation, and transit work; E2E flow 2 green. | M2 - Itinerary, routing & manual tracks |
| `M3` | must | 3 | 2 `@f-db` / 1 `@lor3nz03` | All M3 issues closed; GPX import/export and ElevationProfile work; E2E flow 3 green. | M3 - GPX & elevation profile |
| `M4` | stretch | 4 | 1 `@f-db` / 3 `@lor3nz03` | All M4 issues closed and E2E flow 4 green, OR cut cleanly via `M6-04`. | M4 - Compare & trip sheet |
| `M5` | stretch | 3 | 2 `@f-db` / 1 `@lor3nz03` | All M5 issues closed and E2E flow 5 green, OR cut cleanly via `M6-04`. | M5 - Trekking Radar (OSM Overpass) |
| `M6` | must | 4 | 2 `@f-db` / 2 `@lor3nz03` | All must-have issues closed; stretch delivered or cut via `M6-04`; README, report, `v1.0.0` release & GHCR verified. | M6 - Mobile, docs & v1.0.0 |

---

## Ownership and workload

| Owner | Total | Must-have | Stretch | Vertical focus & areas | Issue keys |
| :--- | ---: | ---: | ---: | :--- | :--- |
| `@f-db` | 15 | 12 | 3 | Maps (`Google Maps` + `Leaflet`), trekking routing (`BRouter` + manual/DEM), GPX & elevation, optional Trekking Radar, cross-testing E2E (`M2-07`, `M4-04`), mobile E2E (`M6-01`), CI (`ci.yml`), `v1.0.0` release/GHCR | `M0-01`, `M0-03`, `M0-06`, `M1-02`, `M2-03`, `M2-04`, `M2-06`, `M2-07`, `M3-01`, `M3-02`, `M4-04`, `M5-01`, `M5-02`, `M6-01`, `M6-04` |
| `@lor3nz03` | 16 | 12 | 4 | Backend core, Playwright harness, Docker/workflows, Places & geocoding, Scenarios/Days/Itinerary, optional Compare & trip sheet, cross-testing E2E (`M3-03`, `M5-03`), flow-1 + failover E2E (`M1-04`), README & report | `M0-02`, `M0-04`, `M0-05`, `M1-01`, `M1-03`, `M1-04`, `M2-01`, `M2-02`, `M2-05`, `M3-03`, `M4-01`, `M4-02`, `M4-03`, `M5-03`, `M6-02`, `M6-03` |

---

## Issue index

| Key | Issue | Milestone | Owner | Priority | Depends on | Branches |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| `M0-01` | M0-01: Repository bootstrap, protections and agentic documentation | M0 | `@f-db` | must | - | `chore/repo-bootstrap` |
| `M0-02` | M0-02: Backend foundation, SQLite schema, health, maps config and Trips API | M0 | `@lor3nz03` | must | `M0-01` | `chore/backend-foundation` |
| `M0-03` | M0-03: Frontend foundation, linting, Vitest and typed API client | M0 | `@f-db` | must | `M0-01`, `M0-02` | `chore/frontend-foundation` |
| `M0-04` | M0-04: Playwright and pytest-bdd E2E bootstrap | M0 | `@lor3nz03` | must | `M0-02`, `M0-03` | `test/e2e-bootstrap` |
| `M0-05` | M0-05: Docker image, Compose and delivery workflows | M0 | `@lor3nz03` | must | `M0-01`, `M0-02`, `M0-03` | `build/docker-and-delivery` |
| `M0-06` | M0-06: CI pipeline and required branch checks | M0 | `@f-db` | must | `M0-02`, `M0-03`, `M0-04`, `M0-05` | `ci/pipeline` |
| `M1-01` | M1-01: Places API, local location parser and geocoder | M1 | `@lor3nz03` | must | `M0-02`, `M0-03` | `feat/places-api`, `feat/location-geocoder` |
| `M1-02` | M1-02: App shell, Trips UI and dual-engine MapView (Google Maps + Leaflet) | M1 | `@f-db` | must | `M0-02`, `M0-03`, `M0-06` | `feat/trips-ui-map` |
| `M1-03` | M1-03: PlacesPanel, map markers and geocoding UI | M1 | `@lor3nz03` | must | `M1-01`, `M1-02` | `feat/places-ui` |
| `M1-04` | M1-04: E2E flow 1 - Trip, places and Google Maps failover | M1 | `@lor3nz03` | must | `M0-04`, `M0-06`, `M1-03` | `test/e2e-flow-1` |
| `M2-01` | M2-01: Scenarios API and deep duplication | M2 | `@lor3nz03` | must | `M0-02`, `M0-03` | `feat/scenarios-api` |
| `M2-02` | M2-02: Days API, stays and ordering | M2 | `@lor3nz03` | must | `M1-01`, `M2-01` | `feat/days-api` |
| `M2-03` | M2-03: Pure domain math - geo, statistics, simplification and densification | M2 | `@f-db` | must | `M0-02` | `feat/domain-math` |
| `M2-04` | M2-04: Segments API, BRouter client, manual tracks with DEM elevation and transit | M2 | `@f-db` | must | `M1-01`, `M2-02`, `M2-03` | `feat/segments-api` |
| `M2-05` | M2-05: ItineraryPanel - scenarios, days, stays and reordering | M2 | `@lor3nz03` | must | `M1-02`, `M1-03`, `M2-01`, `M2-02` | `feat/itinerary-ui` |
| `M2-06` | M2-06: SegmentBuilder (routed & manual), TransitForm and segment list on map | M2 | `@f-db` | must | `M1-02`, `M1-03`, `M2-04`, `M2-05` | `feat/segments-ui` |
| `M2-07` | M2-07: E2E flow 2 - Itinerary, routing and manual tracks | M2 | `@f-db` | must | `M0-04`, `M0-06`, `M2-05`, `M2-06` | `test/e2e-flow-2` |
| `M3-01` | M3-01: GPX import/export API with defusedxml and simplification | M3 | `@f-db` | must | `M1-01`, `M2-02`, `M2-03`, `M2-04` | `feat/gpx-import`, `feat/gpx-export` |
| `M3-02` | M3-02: GPX UI actions and ElevationProfile chart | M3 | `@f-db` | must | `M1-03`, `M2-05`, `M2-06`, `M3-01` | `feat/gpx-ui-elevation` |
| `M3-03` | M3-03: E2E flow 3 - GPX and elevation profile | M3 | `@lor3nz03` | must | `M0-04`, `M0-06`, `M3-01`, `M3-02` | `test/e2e-flow-3` |
| `M4-01` | M4-01: Coverage, warnings and comparison API | M4 | `@lor3nz03` | stretch | `M1-01`, `M2-02`, `M2-03`, `M2-04` | `feat/compare-api` |
| `M4-02` | M4-02: Markdown and HTML trip sheet export | M4 | `@lor3nz03` | stretch | `M2-02`, `M2-04`, `M3-01`, `M4-01` | `feat/export-sheet-api` |
| `M4-03` | M4-03: ComparePanel and Markdown/HTML export actions | M4 | `@lor3nz03` | stretch | `M1-02`, `M2-05`, `M3-02`, `M4-01`, `M4-02` | `feat/compare-export-ui` |
| `M4-04` | M4-04: E2E flow 4 - Compare and trip sheet | M4 | `@f-db` | stretch | `M0-04`, `M0-06`, `M4-01`, `M4-02`, `M4-03` | `test/e2e-flow-4` |
| `M5-01` | M5-01: Trekking Radar API, Overpass client and 72h SQLite cache | M5 | `@f-db` | stretch | `M0-02`, `M1-01` | `feat/radar-api` |
| `M5-02` | M5-02: RadarPanel UI, map discovery pins and promote-to-place | M5 | `@f-db` | stretch | `M1-02`, `M1-03`, `M5-01` | `feat/radar-ui` |
| `M5-03` | M5-03: E2E flow 5 - Trekking Radar discovery | M5 | `@lor3nz03` | stretch | `M0-04`, `M0-06`, `M5-01`, `M5-02` | `test/e2e-flow-5` |
| `M6-01` | M6-01: Mobile E2E flow 6, responsive layout and accessibility audit | M6 | `@f-db` | must | `M0-04`, `M0-06`, `M1-02`, `M1-03`, `M2-05`, `M2-06`, `M3-02` | `test/e2e-mobile-a11y` |
| `M6-02` | M6-02: README and UI screenshots | M6 | `@lor3nz03` | must | `M6-01` | `docs/readme` |
| `M6-03` | M6-03: Project report in docs/report.md | M6 | `@lor3nz03` | must | `M6-01`, `M6-02` | `docs/report` |
| `M6-04` | M6-04: Release v1.0.0 and final traceability audit | M6 | `@f-db` | must | `M0-06`, `M1-04`, `M2-07`, `M3-03`, `M6-01`, `M6-02`, `M6-03` | `chore/release-v1.0.0` |

---

## Issue details

### M0 - Foundations & walking skeleton

#### M0-01: Repository bootstrap, protections and agentic documentation

**Owner:** `@f-db` · **Priority:** must · **Labels:** `area:docs` · **Depends on:** none
**Branches:** `chore/repo-bootstrap`
**Spec references:** §4.2, §4.6, §4.7, §10.1, §10.3, §11

**Goal:** Land the repository baseline via PR #1 from `chore/repo-bootstrap` (cut from the existing initial `main` commit on `f-db/itinera`), finalize `main` protections, and establish cross-agent RPAC docs and initial lean skills.

**Acceptance criteria**

- [ ] Public repository `f-db/itinera` has topics `unict-sqpd` and `unict-sqpd-2026-2027`; `chore/repo-bootstrap` is cut from existing `main` and merged via PR #1 approved by `@lor3nz03` (never pushing directly to `main`).
- [ ] `main` branch protection enables: Require PR, >= 1 approval, **Require conversation resolution**, block force push/deletion, and **Do not allow bypassing the above settings** (11 required status checks enabled in `M0-06`).
- [ ] Commits `.gitignore` (data, caches, `.env`, `*.db`, `node_modules`, `frontend/dist`, `.agents/plans/`), `README.md` stub, `docs/spec.md` (v2.1), `docs/backlog.md` (v2.1), and `docs/plans/000-template.md`.
- [ ] `AGENTS.md` (lean cross-agent index linking with "read when..." triggers, never imports) points to `.agents/docs/{onboarding.md, workflow.md, conventions.md}` documenting §10.3 commands (including `export_openapi.py`), Clean Code/SOLID rules, rebase-before-review sync rule for `cz check`, `/clear` context hygiene, fresh-eyes `/self-review`, spec/doc-sync rule, human review of AI outputs, and agent boundaries.
- [ ] `.agents/skills/` starts with **6 concise skills** (15–30 lines each, English YAML frontmatter `name`/`description`): `add-endpoint`, `add-domain-function`, `update-openapi-contract`, `write-bdd-scenario`, `conventional-commit`, `pr-handover`; side-effect skills (`conventional-commit`, `pr-handover`) set `disable-model-invocation: true`.
- [ ] `opencode.jsonc` (coordinated with `@lor3nz03` for OpenCode on Linux) denies `gh pr merge`, `gh pr review`, force push, push to `main`, `git reset --hard`, and `rm -rf`.
- [ ] `.github/pull_request_template.md` includes issue link (`Part of`/`Closes`), *What changed and why*, *Decisions*, *Tests in this PR*, *Review guide*, *Known gaps*, and quality checklist.

**Out of scope:** Application code, Dockerfiles, CI workflows, and `.claude/settings.json` (optional local harness config).
**PR plan:** PR 1 (`chore/repo-bootstrap`) -> `Closes #<issue>`.

#### M0-02: Backend foundation, SQLite schema, health, maps config and Trips API

**Owner:** `@lor3nz03` · **Priority:** must · **Labels:** `area:backend` · **Depends on:** `M0-01`
**Branches:** `chore/backend-foundation`
**Spec references:** §3.1, §3.2, §4.1–§4.7, §5, §6.1, §6.6, §9.1
**Business rules:** BR-1, BR-2, BR-4, BR-5, BR-6, BR-7, BR-8, BR-9
**API:** `GET /api/health`, `GET /api/config/maps`, `GET /api/trips`, `POST /api/trips`, `GET /api/trips/{trip_id}`, `PATCH /api/trips/{trip_id}`, `DELETE /api/trips/{trip_id}`

**Goal:** Stand up the FastAPI backend skeleton, strict Python tooling, core SQLite schema, DI application factory, OpenAPI exporter, `/api/health`, `/api/config/maps`, and full Trips CRUD.

**Acceptance criteria**

- [ ] Root `pyproject.toml` and `uv.lock` per §4.7 (Python `>=3.13,<3.14`, ruff `py313` line-length 100, `mypy --strict` + Pydantic plugin, pytest `--cov=app --cov-fail-under=90`, commitizen). `uv sync --locked`, `ruff`, `mypy`, and `pytest` pass.
- [ ] Package layout under `backend/app/` matches §4.2 and `backend/scripts/export_openapi.py` writes `backend/openapi.json` with `encoding="utf-8"` and `newline="\n"`.
- [ ] `Settings` (`env_prefix="ITINERA_"`, `env_file=".env"`, `extra="ignore"`) exposes all §4.4 variables including optional `ITINERA_GOOGLE_MAPS_API_KEY` and `ITINERA_ELEVATION_URL`; `create_app(settings, routing_client, elevation_client, geocoder, now_fn)` wires typed `Protocol` seams and serves `ITINERA_STATIC_DIR` when present.
- [ ] `schema.sql` creates all 5 core tables (`trips`, `places`, `scenarios`, `days`, `segments` with `duration_min INTEGER`) with foreign keys, cascades, checks, and indexes; `PRAGMA foreign_keys = ON` on every connection and `PRAGMA journal_mode = WAL` at startup.
- [ ] `GET /api/health` returns `200 {"status": "ok"}` without touching SQLite; `GET /api/config/maps` returns `MapConfig` (`"leaflet"`, `null` when key unset/blank; `"google"`, key string when set) — unit tested for both cases.
- [ ] Trips CRUD implements `BR-1`, `BR-2`, `BR-4`, `BR-5`, `BR-6`, `BR-8`, `BR-9` with canonical `Trip` shape (§6.6), partial PATCH (`null` clears nullable fields), cascade delete, and the §4.5 `404` vs `422` rule (missing path `trip_id` -> `404`; invalid body/extra fields/bad `start_date`/out-of-range coords -> `422`).
- [ ] `test_openapi_snapshot.py` asserts equality between `backend/openapi.json` and `create_app().openapi()`; unit tests use temporary SQLite under `tmp_path` (never `:memory:`), AAA, parametrized cases; coverage `>= 90%`.

**Out of scope:** Places, scenarios, days, segments, GPX, comparison, radar, Docker, and CI workflows.
**PR plan:** PR 1 (`chore/backend-foundation`) -> `Closes #<issue>`.

#### M0-03: Frontend foundation, linting, Vitest and typed API client

**Owner:** `@f-db` · **Priority:** must · **Labels:** `area:frontend` · **Depends on:** `M0-01`, `M0-02`
**Branches:** `chore/frontend-foundation`
**Spec references:** §4.1, §4.6, §4.7, §8.1, §9.2

**Goal:** Bootstrap the Vite + React + strict TypeScript 5.x frontend with ESLint, Prettier, Vitest, generated OpenAPI types, and a minimal typed API shell served by FastAPI.

**Acceptance criteria**

- [ ] Vite + React + pinned TypeScript 5.x (`strict`) in `frontend/` with committed `package-lock.json`, ESLint + `typescript-eslint`, Prettier, Vitest (`node` environment), `openapi-typescript`, Vite `/api` proxy to `http://127.0.0.1:8000`, and `<html lang="en">`.
- [ ] Scripts `dev`, `build`, `lint`, `format:check`, `typecheck`, `test`, and `gen:api` all pass; `frontend/src/types/api.d.ts` is generated from `../backend/openapi.json` and committed unmodified.
- [ ] `frontend/src/api/` provides a typed `fetch` wrapper (parsing JSON error `detail` into typed errors) plus `getHealth`, `getMapsConfig`, and trips CRUD calls; `frontend/src/i18n/en.ts` holds UI strings.
- [ ] Minimal accessible shell (`App.tsx`) renders a semantic heading for E2E bootstrap and is served cleanly by FastAPI from `frontend/dist`.
- [ ] Colocated Vitest tests (`*.test.ts`, mocked `fetch` via `vi`) cover URL/query building, JSON parsing, `getMapsConfig`, trips client calls, and HTTP error mapping (no jsdom/RTL, no map rendering tests, no frontend coverage threshold).

**Out of scope:** Full `TripListPage`/`TripPage` UI, `MapView` adapters, places, itinerary, and Playwright tests.
**PR plan:** PR 1 (`chore/frontend-foundation`) -> `Closes #<issue>`.

#### M0-04: Playwright and pytest-bdd E2E bootstrap

**Owner:** `@lor3nz03` · **Priority:** must · **Labels:** `area:e2e` · **Depends on:** `M0-02`, `M0-03`
**Branches:** `test/e2e-bootstrap`
**Spec references:** §4.3, §9.3, §10.3

**Goal:** Establish the deterministic offline Playwright + `pytest-bdd` + Page Object test harness used by all 6 E2E flows across Linux, macOS, and Windows.

**Acceptance criteria**

- [ ] `backend/tests/e2e/` (`app_factory.py`, `conftest.py`, `features/`, `steps/`, `pages/`) drives Playwright Chromium via `pytest-bdd`.
- [ ] `app_factory.py` boots real FastAPI on a free localhost port with `tmp_path` SQLite, fixed `now_fn`, empty `ITINERA_GOOGLE_MAPS_API_KEY` by default (forcing deterministic `LeafletMapAdapter`), optional override parameter to boot with a test key (for `M1-04` failover), injectable fake clients (`RoutingClient`, `ElevationClient`, `Geocoder`), and built `frontend/dist`.
- [ ] `page.route` intercepts external map tile hosts with a transparent 1×1 PNG and aborts any other non-localhost request; zero `time.sleep` calls; locator hierarchy enforced as `get_by_role` -> `get_by_label` -> `get_by_text` -> `get_by_test_id` (no CSS/XPath).
- [ ] Page Objects strictly follow the single-page rule (each knows only its own page; action methods return `None`, `expect(...)` assertions live exclusively in steps/tests).
- [ ] Baseline `@smoke` Gherkin scenario opens the built app and verifies its accessible heading; `uv run pytest backend/tests/e2e --no-cov` and `-m smoke` pass locally; default `uv run pytest` excludes E2E tests.

**Out of scope:** Feature-specific flows `flow-1`..`flow-6` and CI workflow YAML.
**PR plan:** PR 1 (`test/e2e-bootstrap`) -> `Closes #<issue>`.

#### M0-05: Docker image, Compose and delivery workflows

**Owner:** `@lor3nz03` · **Priority:** must · **Labels:** `area:ci-cd` · **Depends on:** `M0-01`, `M0-02`, `M0-03`
**Branches:** `build/docker-and-delivery`
**Spec references:** §4.4, §10.2, §10.3
**Workflows:** `docker.yml`, `release.yml`

**Goal:** Containerize Itinera as a zero-secret non-root multi-stage Docker image with Compose support and configure automated GHCR multi-arch publishing and GitHub Release workflows.

**Acceptance criteria**

- [ ] Multi-stage `Dockerfile` (§10.2): Node 22 Alpine builds `frontend/dist`; `python:3.13-slim` installs `uv`, runs `uv sync --frozen --no-dev`, copies backend + `dist`, creates non-root user `app` + `/data`, sets container env defaults (`ITINERA_HOST=0.0.0.0`, `ITINERA_PORT=8000`, `ITINERA_DB_PATH=/data/itinera.db`, `ITINERA_STATIC_DIR=/app/frontend/dist`), exposes `8000`, adds `HEALTHCHECK` on `/api/health`, declares `VOLUME ["/data"]`.
- [ ] `.dockerignore` excludes `.git`, `.venv`, caches, `.coverage`, `node_modules`, `frontend/dist`, `data`, `*.db`, and `.env`; committed `.env.example` provides placeholder keys (including `ITINERA_GOOGLE_MAPS_API_KEY=`).
- [ ] `compose.yaml` defines single service `app`, `restart: unless-stopped`, port `8000:8000`, volume `itinera-data:/data`, container env defaults, and optional `ITINERA_GOOGLE_MAPS_API_KEY=${ITINERA_GOOGLE_MAPS_API_KEY:-}` (no inline secrets).
- [ ] Local `docker build` and `docker compose up --build` serve `/api/health`, `/api/config/maps` (returning `leaflet` with no key), and `/` with SQLite persisting across container restarts.
- [ ] `.github/workflows/docker.yml` uses 40-char SHA-pinned `docker/*` actions and `docker/metadata-action` (`org.opencontainers.image.source` OCI label, tags `latest` + SHA on `main`, `vX.Y.Z` + `latest` on `v*.*.*` tags) to publish `linux/amd64` + `linux/arm64` image to `ghcr.io/<owner>/itinera`; `.github/workflows/release.yml` creates GitHub Releases with generated notes on `v*.*.*` tags.

**Out of scope:** `ci.yml` (`M0-06`), public GHCR visibility & tag `v1.0.0` verification (`M6-04`), and README docs (`M6-02`).
**PR plan:** PR 1 (`build/docker-and-delivery`) -> `Closes #<issue>`.

#### M0-06: CI pipeline and required branch checks

**Owner:** `@f-db` · **Priority:** must · **Labels:** `area:ci-cd` · **Depends on:** `M0-02`, `M0-03`, `M0-04`, `M0-05`
**Branches:** `ci/pipeline`
**Spec references:** §9.1–§9.3, §10.1, §10.3
**Workflows:** `ci.yml`
**CI jobs:** `commits`, `lint-backend`, `lint-frontend`, `unit`, `e2e`, `docker-build`

**Goal:** Implement the cross-platform CI pipeline across 4 OS/arch runners and lock all 11 exact required status checks on `main`.

**Acceptance criteria**

- [ ] `.github/workflows/ci.yml` runs on every PR and push to `main` with **no `paths`/`paths-ignore` filters**, 40-char SHA-pinned third-party actions (`# vX.Y.Z` comments), `fail-fast: false` on matrices, `cancel-in-progress: ${{ github.event_name == 'pull_request' }}`, and reproducible installs (`uv sync --locked`, `npm ci`).
- [ ] Implements all 6 jobs from §10.1: `commits` (`cz check`), `lint-backend` (`ruff check`, `ruff format --check`, `mypy backend`), `lint-frontend` (`test`, `lint`, `format:check`, `typecheck`, `build`, `gen:api` diff check), `unit` (`ubuntu-latest`, `ubuntu-24.04-arm`, `macos-latest`, `windows-latest`, `--cov-fail-under=90`), `e2e` (`ubuntu-latest` full, `macos-latest` & `windows-latest` `-m smoke`, `--tracing retain-on-failure` + `actions/upload-artifact` of `test-results/` on failure), and `docker-build`.
- [ ] All **11 exact required status checks** are enabled on `main` branch protection: `commits`, `lint-backend`, `lint-frontend`, `unit (ubuntu-latest)`, `unit (ubuntu-24.04-arm)`, `unit (macos-latest)`, `unit (windows-latest)`, `e2e (ubuntu-latest)`, `e2e (macos-latest)`, `e2e (windows-latest)`, `docker-build`.
- [ ] CI passes green on `main` and is proven blocking via a throwaway PR with an intentional failure (then closed without merging).

**Out of scope:** `docker.yml` and `release.yml` (`M0-05`).
**PR plan:** PR 1 (`ci/pipeline`) -> `Closes #<issue>`.

---

### M1 - Trips, places, maps & geocoding

#### M1-01: Places API, local location parser and geocoder

**Owner:** `@lor3nz03` · **Priority:** must · **Labels:** `area:backend` · **Depends on:** `M0-02`, `M0-03`
**Branches:** `feat/places-api`, `feat/location-geocoder`
**Spec references:** §3.1, §3.3, §4.4–§4.6, §6.2, §6.6, §9.1
**Business rules:** BR-2, BR-4, BR-5, BR-6, BR-10, BR-11, BR-12, BR-13, BR-14
**API:** `GET /api/trips/{trip_id}/places`, `POST /api/trips/{trip_id}/places`, `PATCH /api/places/{place_id}`, `DELETE /api/places/{place_id}`, `POST /api/parse-location`, `GET /api/geocode`

**Goal:** Deliver trip-scoped Places CRUD with 50 m duplicate warnings, a strictly local location/URL parser, and Photon-to-Nominatim geocoding with clean failover.

**Acceptance criteria**

- [ ] Places CRUD & filters (`BR-10`, `BR-12`): strict schemas matching `Place`/`PlaceCreated` (§6.6), 8 categories, priority `0..3` default `1`, combinable `category` + `min_priority` query filters (`404` missing trip, `422` invalid filter), immutable `trip_id` on PATCH, DELETE nulls referencing FKs (`BR-4`).
- [ ] Duplicate detection (`BR-11`): `possible_duplicate_of` returns ID of closest same-trip place strictly `< 0.05 km` (`50 m`, lowest ID on tie) or `null`, never blocking creation; boundary tests at `49.9 / 50.0 / 50.1 m`.
- [ ] Pure `domain/location_parser.py` (`BR-13`, zero network): parses decimal pairs, DMS, Google Maps URL formats (`/@`, `!3d!4d`, `!2d!3d`, coordinate query params, `/maps/search/`), URLs in free text, extracts/cleans `name` when present; rejects shorteners (`maps.app.goo.gl`, `goo.gl`, `g.co`), out-of-range coords, empty text, and coordinate-less URLs with `422`. **Hand-written boundary tests** committed in the same PR.
- [ ] `clients/geocoder.py` (`BR-14`): Photon (`limit=6`, `lang=en`, 10 s) -> Nominatim (`format=jsonv2`, `limit=6`, `User-Agent`, 10 s) fallback on error or zero results; trims `q` (`2..200`, else `422`); both empty -> `200 {"results": []}`, both fail -> `502`; verified with `respx` + spy (zero network).
- [ ] `backend/openapi.json` (`export_openapi.py`) and `frontend/src/types/api.d.ts` regenerated; backend coverage `>= 90%`.

**Out of scope:** GPX waypoint import (`M3-01`), reverse geocoding (§11), and frontend UI (`M1-03`).
**PR plan:** PR 1 (`feat/places-api`, `Part of #<issue>`); PR 2 (`feat/location-geocoder`, `Closes #<issue>`).

#### M1-02: App shell, Trips UI and dual-engine MapView (Google Maps + Leaflet)

**Owner:** `@f-db` · **Priority:** must · **Labels:** `area:frontend` · **Depends on:** `M0-02`, `M0-03`, `M0-06`
**Branches:** `feat/trips-ui-map`
**Spec references:** §3.2, §6.1, §8.1–§8.4, §9.2
**Business rules:** BR-7
**UI:** `TripListPage`, `TripPage`, `MapView`

**Goal:** Build the Trip management shell and the engine-agnostic dual-engine `MapView` supporting Google Maps JS API v3 when configured and automatic zero-key Leaflet fallback.

**Acceptance criteria**

- [ ] `App.tsx` manages active trip in simple React state, switches `TripListPage` / `TripPage`, handles loading/error states; `TripListPage` creates trips (with walking defaults), opens trips, and deletes trips with an `Escape`-closable confirmation dialog.
- [ ] `TripPage` renders trip header, export slot, and accessible tabs (`Places`, `Itinerary`, plus clean slots for stretch `Compare` / `Discover` tabs).
- [ ] A pure map provider-selection helper implements §8.3 deterministically; Vitest unit tests cover empty key, configured key, manual Leaflet override, and Google load failure.
- [ ] `MapView` exposes one shared props contract across **`GoogleMapAdapter`** (`roadmap`, `terrain`, `satellite`, Street View Pegman, metric scale, Waymarked Trails CAI overlay, user fallback toggle, error handler switching to Leaflet) and **`LeafletMapAdapter`** (6 key-free base layers + toggleable **Hiking trails (CAI/OSM)** overlay off by default).
- [ ] All UI copy lives in `frontend/src/i18n/en.ts`; Vitest covers `getMapsConfig`, provider-selection helper, and trips API client; all frontend static gates pass.

**Out of scope:** Place markers/panel (`M1-03`), route polylines (`M2-06`), radar pins (`M5-02`), and Google Routes/Places paid APIs (§11).
**PR plan:** PR 1 (`feat/trips-ui-map`) -> `Closes #<issue>`.

#### M1-03: PlacesPanel, map markers and geocoding UI

**Owner:** `@lor3nz03` · **Priority:** must · **Labels:** `area:frontend` · **Depends on:** `M1-01`, `M1-02`
**Branches:** `feat/places-ui`
**Spec references:** §3.3, §6.2, §8.2–§8.4, §9.2
**UI:** `PlacesPanel`, `MapView`

**Goal:** Deliver the complete Places management UI inside `TripPage`, wired to both `GoogleMapAdapter` and `LeafletMapAdapter` markers, search suggestions, and pasted link/coordinate parsing.

**Acceptance criteria**

- [ ] Typed API client calls for places CRUD, `parseLocation`, and `geocode` with colocated Vitest coverage (mocked `fetch`).
- [ ] `PlacesPanel` supports combinable category + minimum-priority filters, list rows showing priority stars/notes/source link, editing, and deletion with confirmation dialog (`Escape` closable).
- [ ] Supports adding places via (a) geocoder search suggestions, (b) pasted coordinates or Google Maps URL (`parseLocation` with clear `422` error display), and (c) clicking directly on the map.
- [ ] Displays a visible non-blocking duplicate warning naming the existing place whenever `possible_duplicate_of` is non-null.
- [ ] Both map adapters render category-coloured markers with accessible place-name labels and forward map click events through the shared `MapView` props contract.

**Out of scope:** GPX waypoint upload button (`M3-02`) and Radar POI discovery (`M5-02`).
**PR plan:** PR 1 (`feat/places-ui`) -> `Closes #<issue>`.

#### M1-04: E2E flow 1 - Trip, places and Google Maps failover

**Owner:** `@lor3nz03` · **Priority:** must · **Labels:** `area:e2e` · **Depends on:** `M0-04`, `M0-06`, `M1-03`
**Branches:** `test/e2e-flow-1`
**Spec references:** §3.2, §8.3, §8.4, §9.3
**E2E:** `flow-1`

**Goal:** Automate E2E verification of trip and place workflows (`@smoke` subset across all 3 OS runners) plus the single deterministic Google Maps-to-Leaflet failover test.

**Acceptance criteria**

- [ ] Gherkin feature + single-page Page Objects (`TripListPage`, `TripPage`, `PlacesPanel`) cover creating a trip, adding a place via fake geocoder suggestion, adding via pasted coordinates, seeing the `< 50 m` duplicate warning, and filtering by category/priority.
- [ ] Dedicated deterministic failover scenario boots `app_factory` with fake `ITINERA_GOOGLE_MAPS_API_KEY="test-key"` while `page.route` aborts `maps.googleapis.com` requests, verifying automatic fallback to `LeafletMapAdapter` with zero unhandled page errors.
- [ ] Reduced flow 1 scenario is tagged `@smoke` (create trip, paste coordinates, save place, verify in list) and passes on Ubuntu, macOS, and Windows; full flow + failover pass on Ubuntu.
- [ ] Zero real network calls, zero `time.sleep`, user-facing locators only (`role -> label -> text -> test_id`), and zero `expect(...)` inside Page Objects.

**Out of scope:** Itinerary/routing (`M2-07`), GPX (`M3-03`), and mobile viewport audit (`M6-01`).
**PR plan:** PR 1 (`test/e2e-flow-1`) -> `Closes #<issue>`.

---

### M2 - Itinerary, routing & manual tracks

#### M2-01: Scenarios API and deep duplication

**Owner:** `@lor3nz03` · **Priority:** must · **Labels:** `area:backend` · **Depends on:** `M0-02`, `M0-03`
**Branches:** `feat/scenarios-api`
**Spec references:** §3.1, §3.4, §4.5, §4.6, §6.3, §6.6, §9.1
**Business rules:** BR-2, BR-3, BR-4, BR-6, BR-9, BR-15, BR-16
**API:** `GET /api/trips/{trip_id}/scenarios`, `POST /api/trips/{trip_id}/scenarios`, `GET /api/scenarios/{scenario_id}`, `PATCH /api/scenarios/{scenario_id}`, `DELETE /api/scenarios/{scenario_id}`, `POST /api/scenarios/{scenario_id}/duplicate`

**Goal:** Implement Scenario CRUD and atomic deep duplication (copying days, segments, positions, and preserved place links in a single transaction).

**Acceptance criteria**

- [ ] Scenario CRUD implements `BR-15` (trimmed name 1–120, optional description `<= 2000`, hex color `^#[0-9a-fA-F]{6}$` default `#2563eb`), returning canonical `ScenarioSummary` and ordered `ScenarioDetail` (days & segments ordered by `position` asc).
- [ ] Cascade delete removes child days and segments (`BR-4`); missing path `trip_id`/`scenario_id` returns `404`; invalid payloads return `422` (§4.5).
- [ ] `POST /api/scenarios/{scenario_id}/duplicate` (`BR-16`) deep-copies scenario + all days + all segments in one transaction with new IDs, preserved positions, preserved `stay_place_id`/`from_place_id`/`to_place_id`, and default name `"{original} (copy)"`; rollback verified on simulated failure.
- [ ] Unit tests on `tmp_path` SQLite cover `200/201/204/404/422` and transaction rollback; coverage `>= 90%`; `backend/openapi.json` and `api.d.ts` regenerated.

**Out of scope:** Days CRUD (`M2-02`), segments creation (`M2-04`), and comparison (`M4-01`).
**PR plan:** PR 1 (`feat/scenarios-api`) -> `Closes #<issue>`.

#### M2-02: Days API, stays and ordering

**Owner:** `@lor3nz03` · **Priority:** must · **Labels:** `area:backend` · **Depends on:** `M1-01`, `M2-01`
**Branches:** `feat/days-api`
**Spec references:** §3.1, §3.4, §4.5, §4.6, §6.3, §6.6, §9.1
**Business rules:** BR-2, BR-3, BR-4, BR-9, BR-17
**API:** `POST /api/scenarios/{scenario_id}/days`, `PUT /api/scenarios/{scenario_id}/days/order`, `PATCH /api/days/{day_id}`, `DELETE /api/days/{day_id}`

**Goal:** Implement Day creation, stay validation, transactional reordering, partial updates, and cascade deletion within scenarios.

**Acceptance criteria**

- [ ] `POST /api/scenarios/{scenario_id}/days` accepts empty `{}` or full stay fields (`BR-17`), appends at `position = count + 1`, and returns `201 Day` with `segments: []`.
- [ ] `stay_place_id` is validated against the scenario's owning trip: missing ID or place from another trip returns `422` (§4.5); missing path `scenario_id`/`day_id` returns `404`.
- [ ] `PUT /api/scenarios/{scenario_id}/days/order` enforces exact permutation of current day IDs (`422` on duplicate, missing, extra, or foreign ID) and renumbers `1..n` in one transaction (`204`).
- [ ] Partial PATCH updates only supplied fields (`null` clears nullable fields); DELETE cascades segments and renumbers remaining sibling days `1..n` (`BR-3`, `BR-4`).
- [ ] Unit tests on `tmp_path` SQLite cover `200/201/204/404/422` and cross-trip checks; coverage `>= 90%`; `backend/openapi.json` and `api.d.ts` regenerated.

**Out of scope:** Segments CRUD (`M2-04`) and `ItineraryPanel` UI (`M2-05`).
**PR plan:** PR 1 (`feat/days-api`) -> `Closes #<issue>`.

#### M2-03: Pure domain math - geo, statistics, simplification and densification

**Owner:** `@f-db` · **Priority:** must · **Labels:** `area:backend` · **Depends on:** `M0-02`
**Branches:** `feat/domain-math`
**Spec references:** §3.5, §3.10, §4.1, §9.1
**Business rules:** BR-19, BR-36, BR-37, BR-38, BR-39, BR-40, BR-41, BR-42

**Goal:** Deliver zero-I/O pure domain functions implementing every authoritative formula and named constant used by routing, manual tracks, GPX, and comparison.

**Acceptance criteria**

- [ ] `domain/geo.py`: Haversine (`R = 6371.0088 km`, `BR-36`), local equirectangular point-to-segment/polyline distance with clamped `t` and degenerate `A == B` handling (`BR-37`), and `densify_polyline(points, step_m=75.0, max_points=360)` (`BR-41`) handling `< 2` pts, proportional step scaling when exceeding `360`, and preserving exact endpoints & user vertices.
- [ ] `domain/stats.py`: anchor elevation gain/loss with `3 m` threshold (`BR-38`), walking & road duration with `50 km/h` road fallback (`BR-39`), totals & rounding rules (`BR-42`).
- [ ] `domain/simplify.py`: metric equirectangular Ramer–Douglas–Peucker with `5.0 m` tolerance (`BR-40`), preserving endpoints and original elevations.
- [ ] **Hand-written parametrized AAA boundary tests** (zero I/O, target ~100% module coverage) cover `2.9 / 3.0 m` anchor threshold, `< 2` non-null elevations, degenerate `A == B`, zero vs tiny positive durations, road `total-time` vs fallback speed, RDP collinear/endpoint cases, and `densify_polyline` `< 2` pts / step / `max_points` cap boundaries.

**Out of scope:** HTTP clients, database repositories, and API routes.
**PR plan:** PR 1 (`feat/domain-math`) -> `Closes #<issue>`.

#### M2-04: Segments API, BRouter client, manual tracks with DEM elevation and transit

**Owner:** `@f-db` · **Priority:** must · **Labels:** `area:backend` · **Depends on:** `M1-01`, `M2-02`, `M2-03`
**Branches:** `feat/segments-api`
**Spec references:** §3.1, §3.5, §4.3–§4.6, §6.4, §6.6, §9.1
**Business rules:** BR-2, BR-3, BR-4, BR-5, BR-9, BR-18, BR-19, BR-20, BR-21, BR-41
**API:** `POST /api/days/{day_id}/segments/route`, `POST /api/days/{day_id}/segments/transit`, `PUT /api/days/{day_id}/segments/order`, `PATCH /api/segments/{segment_id}`, `DELETE /api/segments/{segment_id}`

**Goal:** Implement BRouter routing (with retry and straight-line fallback), hand-drawn `manual` tracks (densification + chunked Open-Meteo DEM elevation), manual transit, and segment ordering/editing.

**Acceptance criteria**

- [ ] `clients/brouter.py` (`RoutingClient` protocol, `httpx`, timeout 10 s) + `BR-18` service logic: validates `mode`/`profile` matrix (`trek`: `hiking-beta`, `hiking-mountain`, `shortest`; `road`: `car-eco`; else `422`), retries `hiking-beta -> hiking-mountain` once on non-connection HTTP/JSON/short-geometry error, falls back to straight-line `source="fallback"` (`elevation_m=null`, `ascent_m=0`, `descent_m=0`) if routing still fails.
- [ ] `clients/elevation.py` (`ElevationClient` protocol, Open-Meteo `GET ITINERA_ELEVATION_URL` chunked `<= 100` pts/request, timeout 10 s, rounding 1 decimal) + `BR-19` **hand-drawn manual tracks** (`profile="manual"` on `trek`/`road`): skips BRouter (**verified via spy**), saves clicked `waypoints`, runs `densify_polyline`, attaches DEM elevations to `geometry`, computes distance/D+/D−/duration with `source="manual"`, and keeps `source="manual"` with `elevation_m=null, ascent_m=0, descent_m=0` on DEM failure (`201`).
- [ ] Manual transit (`BR-20`): validates `transit_line`, optional `HH:MM` times, `from_place_id`/`to_place_id` ownership (`422` if missing or wrong trip), creates `mode="transit"`, `source="manual"`, empty geometry.
- [ ] Reorder enforces exact permutation (`BR-3`, `422` on mismatch); PATCH (`BR-21`) accepts only `notes`, `cost`, and transit fields (rejecting transit fields on `trek`/`road` with `422`; geometry/mode/source/metrics immutable); DELETE renumbers siblings.
- [ ] `respx` client tests (including Open-Meteo multi-chunk `> 100` pts request!), service spy tests, and API tests on `tmp_path` SQLite pass (`>= 90%` coverage); `backend/openapi.json` and `api.d.ts` regenerated.

**Out of scope:** GPX track import (`M3-01`), Google Routes paid API (§11), and frontend builder UI (`M2-06`).
**PR plan:** PR 1 (`feat/segments-api`) -> `Closes #<issue>`.

#### M2-05: ItineraryPanel - scenarios, days, stays and reordering

**Owner:** `@lor3nz03` · **Priority:** must · **Labels:** `area:frontend` · **Depends on:** `M1-02`, `M1-03`, `M2-01`, `M2-02`
**Branches:** `feat/itinerary-ui`
**Spec references:** §6.3, §8.1–§8.4, §9.2
**UI:** `ItineraryPanel`

**Goal:** Build the Itinerary management UI for scenarios, ordered days, overnight stays, and slot integration for segments.

**Acceptance criteria**

- [ ] Typed API client calls for scenarios CRUD/duplicate and days CRUD/reorder with colocated Vitest coverage.
- [ ] `ItineraryPanel` supports scenario selection, create (name/description/color), deep duplicate (with custom name prompt), edit, and delete with `Escape`-closable confirmation.
- [ ] Ordered day list supports add day, up/down reorder buttons (persisting via `PUT /days/order`), stay editor (type, name, linked trip place dropdown, cost, status `idea/booked/confirmed`, URL), and delete with confirmation.
- [ ] Exposes clean empty/loading/error states, accessible `<label>`s on every field, and an explicit mount slot per day for `SegmentBuilder`, `TransitForm`, and segment list (`M2-06`).

**Out of scope:** Segment creation/editing forms, route polylines (`M2-06`), and GPX import button (`M3-02`).
**PR plan:** PR 1 (`feat/itinerary-ui`) -> `Closes #<issue>`.

#### M2-06: SegmentBuilder (routed & manual), TransitForm and segment list on map

**Owner:** `@f-db` · **Priority:** must · **Labels:** `area:frontend` · **Depends on:** `M1-02`, `M1-03`, `M2-04`, `M2-05`
**Branches:** `feat/segments-ui`
**Spec references:** §3.5, §6.4, §8.2–§8.4, §9.2
**UI:** `SegmentBuilder`, `TransitForm`, `ItineraryPanel`, `MapView`

**Goal:** Deliver interactive route creation (both BRouter-routed and hand-drawn `manual` tracks), manual transit creation, per-day segment management, and map polylines on both map adapters.

**Acceptance criteria**

- [ ] Typed API client calls for route/manual segments, transit, PATCH, DELETE, and reorder + pure day/scenario totals helper, all covered by Vitest tests.
- [ ] `SegmentBuilder` offers mode (`trek`/`road`), profile selector including **`Manual (draw on map)`**, live waypoint click preview on both `GoogleMapAdapter` and `LeafletMapAdapter`, `Undo last point`, `Cancel`, `Calculate` / `Save`, clear `estimated` badge on `source="fallback"`, and `manual` indicator on `source="manual"`.
- [ ] `TransitForm` creates manual transit segments with line, stops, `HH:MM` times, duration, cost, notes, and optional trip place links (showing clean `422` validation feedback).
- [ ] Per-day segment list displays metrics, reorder up/down, notes/cost (and transit fields) edit, delete with confirmation, day/scenario totals, and scenario-coloured polylines on `MapView`.

**Out of scope:** GPX upload/export (`M3-02`) and elevation profile SVG (`M3-02`).
**PR plan:** PR 1 (`feat/segments-ui`) -> `Closes #<issue>`.

#### M2-07: E2E flow 2 - Itinerary, routing and manual tracks

**Owner:** `@f-db` · **Priority:** must · **Labels:** `area:e2e` · **Depends on:** `M0-04`, `M0-06`, `M2-05`, `M2-06`
**Branches:** `test/e2e-flow-2`
**Spec references:** §8.4, §9.3
**E2E:** `flow-2`

**Goal:** Cross-test `@lor3nz03`'s `ItineraryPanel` together with full segment creation (routed, hand-drawn manual with fake DEM elevation, and transit) in an end-to-end Playwright BDD flow.

**Acceptance criteria**

- [ ] Gherkin feature + single-page Page Objects (`ItineraryPanel`, `SegmentBuilder`, `TransitForm`) cover creating a scenario and two days with a linked stay, plus adding a **routed `trek` segment** (fake `RoutingClient`).
- [ ] Draws a **`manual` `trek` segment** via map clicks (fake `ElevationClient`), asserting `source="manual"` and non-zero ascent/distance in the segment list.
- [ ] Adds a manual `transit` segment, reorders segments within a day, and asserts updated day and scenario totals.
- [ ] Passes reliably on Ubuntu in CI with deterministic fakes, zero external network, zero `time.sleep`, user-facing locators only, and zero `expect(...)` inside Page Objects.

**Out of scope:** GPX import/export (`M3-03`) and macOS/Windows full-flow runs (Ubuntu runs full suite).
**PR plan:** PR 1 (`test/e2e-flow-2`) -> `Closes #<issue>`.

---

### M3 - GPX & elevation profile (Must-have)

#### M3-01: GPX import/export API with defusedxml and simplification

**Owner:** `@f-db` · **Priority:** must · **Labels:** `area:backend` · **Depends on:** `M1-01`, `M2-02`, `M2-03`, `M2-04`
**Branches:** `feat/gpx-import`, `feat/gpx-export`
**Spec references:** §3.6, §3.10, §4.5, §4.6, §6.2, §6.4, §6.5, §9.1
**Business rules:** BR-5, BR-22, BR-23, BR-24, BR-25, BR-40
**API:** `POST /api/trips/{trip_id}/places/import-gpx`, `POST /api/days/{day_id}/segments/import-gpx`, `GET /api/scenarios/{scenario_id}/export`

**Goal:** Implement hardened GPX 1.0/1.1 waypoint/track import (`defusedxml`, 5 MiB limit, RDP simplification) and GPX 1.1 export for scenarios or single days.

**Acceptance criteria**

- [ ] Upload validation (`BR-22`): `multipart/form-data` `file` (missing -> `422`), max `5 MiB` (`5 * 1024 * 1024` bytes), `defusedxml` local-tag parsing rejecting DTDs, entity declarations, oversized files, and malformed XML with `400`.
- [ ] Waypoint import (`BR-23`): preserves XML document order, defaults `<name>` to `"GPX waypoint"`, maps `<desc>` or `<cmt>` to `notes`, rounds coords to 6 decimals / `<ele>` to 1 decimal, zero `<wpt>` -> `400`, returns `201 {"created": Place[]}`.
- [ ] Track import (`BR-24`): reads first `<trk>` (`>= 2` `<trkpt>`) else first `<rte>` (`>= 2` `<rtept>`) else `400`; applies RDP 5 m (`BR-40`); projects simplified geometry to `waypoints` (`{lat, lng}`); stores rounded coordinates (6 decimals) & elevations (1 decimal); computes metrics on simplified geometry; creates `mode="trek"`, `source="gpx"` (`201`).
- [ ] GPX 1.1 export (`BR-25`): metadata `<name>` = `"{trip.name} — {scenario.name}"` + UTC `<time>` from `now_fn`; one `<wpt>` per linked place (6-dec `lat`/`lon`, optional 1-dec `<ele>`, mapped `<sym>`, `<desc>` including category, notes, and source URL when present); one `<trk>` per non-transit segment with `>= 2` points (optional `<desc>` with segment `notes`; routed, manual-drawn, fallback, and GPX tracks all included); `day_id` scoping (`404` if not in scenario); exact `Content-Type` and `Content-Disposition` filename.
- [ ] **Hand-written boundary tests** cover DTD/billion-laughs rejection, 5 MiB boundary, document order, `<rte>` fallback, `<desc>` content, special-char XML escaping, and round-trip import/export; coverage `>= 90%`; `openapi.json` & `api.d.ts` regenerated.

**Out of scope:** Markdown/HTML trip sheet export (`M4-02`), KML/KMZ (§11), and UI (`M3-02`).
**PR plan:** PR 1 (`feat/gpx-import`, `Part of #<issue>`); PR 2 (`feat/gpx-export`, `Closes #<issue>`).

#### M3-02: GPX UI actions and ElevationProfile chart

**Owner:** `@f-db` · **Priority:** must · **Labels:** `area:frontend` · **Depends on:** `M1-03`, `M2-05`, `M2-06`, `M3-01`
**Branches:** `feat/gpx-ui-elevation`
**Spec references:** §8.2, §8.4, §9.2
**UI:** `PlacesPanel`, `ItineraryPanel`, `ExportMenu`, `ElevationProfile`

**Goal:** Wire GPX import/export actions into the UI and build the collapsible, interactive SVG elevation profile chart across segment, day, and scenario scopes.

**Acceptance criteria**

- [ ] Typed client calls for GPX waypoint upload, GPX track upload, and GPX download (scenario & day) with Vitest coverage.
- [ ] `PlacesPanel` adds GPX waypoint upload (with category/priority selection and error feedback); `ItineraryPanel` adds per-day GPX track upload; `ExportMenu` provides `Export GPX` for the full scenario and selected day.
- [ ] Collapsible SVG `ElevationProfile` supports `Segment` / `Day` / `Scenario` scopes, plotting cumulative distance vs elevation with min/max elevation, distance, ascent/descent summary, missing-elevation & empty states, and reactive updates across routed, manual-drawn, and GPX segments.
- [ ] Pure chart math helpers (cumulative distance series, min/max scaling, SVG path generation) tested with Vitest; all frontend static gates pass.

**Out of scope:** Markdown/HTML export buttons (`M4-03`).
**PR plan:** PR 1 (`feat/gpx-ui-elevation`) -> `Closes #<issue>`.

#### M3-03: E2E flow 3 - GPX and elevation profile

**Owner:** `@lor3nz03` · **Priority:** must · **Labels:** `area:e2e` · **Depends on:** `M0-04`, `M0-06`, `M3-01`, `M3-02`
**Branches:** `test/e2e-flow-3`
**Spec references:** §8.2, §9.3
**E2E:** `flow-3`

**Goal:** Cross-test `@f-db`'s GPX import/export and `ElevationProfile` chart with a committed GPX fixture in an automated Playwright BDD flow.

**Acceptance criteria**

- [ ] Committed deterministic GPX fixture (containing `<wpt>` and `<trk>` with `<ele>`) is uploaded through `PlacesPanel` and `ItineraryPanel`, verifying imported place rows and `mode="trek"`, `source="gpx"` segment metrics.
- [ ] Asserts `ElevationProfile` SVG chart renders across `Segment` / `Day` / `Scenario` scopes with expected min/max/ascent/descent summary text.
- [ ] Triggers scenario GPX export and asserts downloaded filename (`scenario-<id>.gpx`), valid XML structure, and expected `<wpt>`/`<trk>` elements using Playwright download assertions.
- [ ] Passes on Ubuntu in CI with zero real network, zero `time.sleep`, user-facing locators only, and zero `expect(...)` inside Page Objects.

**Out of scope:** Markdown/HTML downloads (`M4-04`).
**PR plan:** PR 1 (`test/e2e-flow-3`) -> `Closes #<issue>`.

---

### M4 - Compare & trip sheet (Stretch #1)

#### M4-01: Coverage, warnings and comparison API

**Owner:** `@lor3nz03` · **Priority:** stretch · **Labels:** `area:backend` · **Depends on:** `M1-01`, `M2-02`, `M2-03`, `M2-04`
**Branches:** `feat/compare-api`
**Spec references:** §3.7, §3.10, §4.5, §4.6, §6.5, §6.6, §9.1
**Business rules:** BR-26, BR-27, BR-28, BR-29, BR-30, BR-37
**API:** `GET /api/scenarios/{scenario_id}/warnings`, `GET /api/trips/{trip_id}/compare`

**Goal:** Implement pure domain logic and endpoints for scenario totals, priority coverage, missed must-sees, deterministic automatic warnings, and 2–3 scenario comparison.

**Acceptance criteria**

- [ ] Pure domain modules (`coverage.py`, `warnings.py`, `compare.py`) implement `BR-26`..`BR-30`: eligible places only (`nature|history|culture`, `priority >= 1`), `500 m` trek proximity (routed, manual-drawn, GPX) + stay/transit endpoint coverage, `road`/`transit` never cover by proximity.
- [ ] Totals match `CompareScenario` (§6.6) including `cost` (segments + `stay_cost`); `missed_must_see` ordered by `place_id` asc; `percent` rounded 1 decimal (`0.0` when `total == 0`).
- [ ] Warnings (`overload`, `no_water` `> 8.0 km` / `300 m`, `logistic_gap` `> 1.0 km`) emit in exact deterministic order (`overload` before `no_water` per day, then `logistic_gap` in day order).
- [ ] `GET /api/trips/{trip_id}/compare?scenario_ids=...` accepts 2 or 3 distinct scenarios belonging to `{trip_id}` (`404` missing trip, `422` count not in `2..3`, duplicate, missing, or cross-trip scenario IDs).
- [ ] **Hand-written boundary tests** cover `499 / 500 / 501 m`, `8.0 km` water, `300 m` water proximity, `1.0 km` gap, tie/ordering cases, and `total == 0`; coverage `>= 90%`; `openapi.json` & `api.d.ts` regenerated.

**Out of scope:** Markdown/HTML templates (`M4-02`) and `ComparePanel` UI (`M4-03`).
**PR plan:** PR 1 (`feat/compare-api`) -> `Closes #<issue>`.

#### M4-02: Markdown and HTML trip sheet export

**Owner:** `@lor3nz03` · **Priority:** stretch · **Labels:** `area:backend` · **Depends on:** `M2-02`, `M2-04`, `M3-01`, `M4-01`
**Branches:** `feat/export-sheet-api`
**Spec references:** §3.8, §4.6, §6.5, §9.1
**Business rules:** BR-31, BR-32
**API:** `GET /api/scenarios/{scenario_id}/export`

**Goal:** Render printable English Markdown and HTML scenario trip sheets sharing identical structured content via Jinja2 with full HTML escaping.

**Acceptance criteria**

- [ ] Jinja2 templates `summary.md.j2` and `summary.html.j2` (`autoescape=True` on HTML, self-contained `@media print` CSS avoiding split day sections) share the same structured `BR-31` content: trip/scenario metadata, totals, priority coverage, warnings, linked water points, and ordered day sections (optional ISO dates, stays, and segments including an estimate indicator for `source="fallback"`).
- [ ] Rejects `day_id` query param with `422` on `format=md|html`; returns exact `Content-Type` and `Content-Disposition` filenames (`scenario-{id}.md` / `scenario-{id}.html`).
- [ ] Unit tests verify identical section presence across MD/HTML, date calculation, fallback estimate flag, and XSS escaping on `<script>`/`<img onerror>` payloads; coverage `>= 90%`; `openapi.json` & `api.d.ts` regenerated.

**Out of scope:** PDF generation on server and frontend UI (`M4-03`).
**PR plan:** PR 1 (`feat/export-sheet-api`) -> `Closes #<issue>`.

#### M4-03: ComparePanel and Markdown/HTML export actions

**Owner:** `@lor3nz03` · **Priority:** stretch · **Labels:** `area:frontend` · **Depends on:** `M1-02`, `M2-05`, `M3-02`, `M4-01`, `M4-02`
**Branches:** `feat/compare-export-ui`
**Spec references:** §6.5, §8.2, §8.4, §9.2
**UI:** `ComparePanel`, `ExportMenu`, `TripPage`

**Goal:** Expose side-by-side scenario comparison and Markdown/HTML trip sheet downloads inside `TripPage`.

**Acceptance criteria**

- [ ] Typed API client calls for `compareScenarios`, `getScenarioWarnings`, and Markdown/HTML downloads covered by Vitest tests.
- [ ] `ComparePanel` (inside `Compare` tab of `TripPage`) lets the user select 2–3 scenarios and displays side-by-side totals, priority coverage (`3`, `2`, `1`), `missed_must_see` list, and warnings, with clean state when fewer than 2 scenarios exist.
- [ ] `ExportMenu` adds `Export Markdown` and `Export HTML` downloads alongside `Export GPX`.
- [ ] All controls have accessible labels and all frontend static gates pass.

**Out of scope:** E2E test flow (`M4-04`).
**PR plan:** PR 1 (`feat/compare-export-ui`) -> `Closes #<issue>`.

#### M4-04: E2E flow 4 - Compare and trip sheet

**Owner:** `@f-db` · **Priority:** stretch · **Labels:** `area:e2e` · **Depends on:** `M0-04`, `M0-06`, `M4-01`, `M4-02`, `M4-03`
**Branches:** `test/e2e-flow-4`
**Spec references:** §8.2, §9.3
**E2E:** `flow-4`

**Goal:** Cross-test `@lor3nz03`'s `ComparePanel` and Markdown/HTML trip sheet exports in an automated Playwright BDD flow.

**Acceptance criteria**

- [ ] Gherkin feature + single-page Page Objects (`ComparePanel`, `ExportMenu`) select and compare 2 scenarios in the `Compare` tab.
- [ ] Asserts side-by-side totals, priority coverage (`3`, `2`, `1`), `missed_must_see`, and automatic warnings match the seeded trip data.
- [ ] Downloads both Markdown and HTML trip sheets asserting exact filenames (`scenario-<id>.md`, `scenario-<id>.html`) and expected key content sections.
- [ ] Passes on Ubuntu in CI with zero real network, zero `time.sleep`, user-facing locators only, and zero `expect(...)` inside Page Objects.

**Out of scope:** Trekking Radar (`M5-03`).
**PR plan:** PR 1 (`test/e2e-flow-4`) -> `Closes #<issue>`.

---

### M5 - Trekking Radar (OSM Overpass) (Stretch #2)

#### M5-01: Trekking Radar API, Overpass client and 72h SQLite cache

**Owner:** `@f-db` · **Priority:** stretch · **Labels:** `area:backend` · **Depends on:** `M0-02`, `M1-01`
**Branches:** `feat/radar-api`
**Spec references:** §3.9, §4.3–§4.6, §5, §6.5, §6.6, §9.1
**Business rules:** BR-33, BR-34, BR-35
**API:** `GET /api/radar`

**Goal:** Implement the optional trekking-only OSM Overpass radar endpoint with ordered mirror failover, normalized POI items, and a 72-hour SQLite cache.

**Acceptance criteria**

- [ ] Extends `schema.sql` with `radar_cache(cache_key TEXT PRIMARY KEY, payload_json TEXT NOT NULL, cached_at TEXT NOT NULL)`; adds `RadarClient` protocol (`clients/overpass.py`) wired into `create_app(..., radar_client=...)`.
- [ ] `GET /api/radar` (`BR-33`) accepts `south`, `west`, `north`, `east`, and comma-separated `layers` (deduplicated non-empty subset of `shelter`, `water`, `nature`, `trails`, `transit`); rejects invalid bounds, unknown/empty layers, or `(north - south) * (east - west) > 0.25` with `422`.
- [ ] `OverpassClient` (`BR-34`) sends `POST` form `data=<overpass-ql>` with `User-Agent` and `25 s` timeout per mirror (`ITINERA_OVERPASS_URLS`), normalizes `RadarItem` (§6.6) with a readable fallback when unnamed, deduplicates and sorts by `osm_id` asc, and returns `502` only when all mirrors fail.
- [ ] SQLite cache (`BR-35`) keys responses by bbox rounded to 3 decimals + sorted layers with a **72-hour TTL** against injectable `now_fn`; response includes `cached: bool` and fresh hits bypass Overpass completely.
- [ ] **Hand-written boundary tests** verify `0.25 deg²` area guard, cache-key normalization, and `72 h` TTL hit vs expiry; `respx` verifies `POST data=` and mirror failover; spy verifies cache hit skips client; coverage `>= 90%`; `openapi.json` & `api.d.ts` regenerated.

**Out of scope:** Non-trekking Radar layers & Wikipedia radar (§11) and frontend UI (`M5-02`).
**PR plan:** PR 1 (`feat/radar-api`) -> `Closes #<issue>`.

#### M5-02: RadarPanel UI, map discovery pins and promote-to-place

**Owner:** `@f-db` · **Priority:** stretch · **Labels:** `area:frontend` · **Depends on:** `M1-02`, `M1-03`, `M5-01`
**Branches:** `feat/radar-ui`
**Spec references:** §3.9, §6.5, §8.2, §8.4, §9.2
**UI:** `RadarPanel`, `MapView`, `TripPage`

**Goal:** Build the Discover tab UI allowing users to scan visible map bounds for trekking POIs and promote discovered items into saved trip places.

**Acceptance criteria**

- [ ] Typed `getRadar` API client call with Vitest tests covering query serialization (bounds + sorted layers) and `422`/`502` error mapping.
- [ ] `RadarPanel` (Discover tab in `TripPage`) provides trekking layer checkboxes (`shelter`, `water`, `nature`, `trails`, `transit`), `Scan visible area` button, cached/live indicator, clean handling of oversized-area `422` and upstream `502` errors, and list preview with promote-to-place action pre-filling `name`, coords, `suggested_category`, `elevation_m`, and `notes`.
- [ ] `MapView` renders semi-transparent discovery pins visually distinct from saved place markers on both `GoogleMapAdapter` and `LeafletMapAdapter`.
- [ ] All controls have accessible labels and all frontend static gates pass.

**Out of scope:** E2E test flow (`M5-03`) and auto-saving POIs without user click.
**PR plan:** PR 1 (`feat/radar-ui`) -> `Closes #<issue>`.

#### M5-03: E2E flow 5 - Trekking Radar discovery

**Owner:** `@lor3nz03` · **Priority:** stretch · **Labels:** `area:e2e` · **Depends on:** `M0-04`, `M0-06`, `M5-01`, `M5-02`
**Branches:** `test/e2e-flow-5`
**Spec references:** §8.2, §9.3
**E2E:** `flow-5`

**Goal:** Cross-test `@f-db`'s Trekking Radar API and `RadarPanel` discovery flow using a deterministic fake `RadarClient`.

**Acceptance criteria**

- [ ] Gherkin feature + single-page Page Objects (`RadarPanel`, `PlacesPanel`) inject a fake `RadarClient` via `app_factory`, toggle trekking layers, and scan current visible bounds.
- [ ] Verifies discovered fountain/shelter POI items render in `RadarPanel`, promotes one item to trip places, and confirms it persists in `PlacesPanel` with expected category and coordinates.
- [ ] Passes on Ubuntu in CI with zero real network, zero `time.sleep`, user-facing locators only, and zero `expect(...)` inside Page Objects.

**Out of scope:** Real Overpass calls in CI.
**PR plan:** PR 1 (`test/e2e-flow-5`) -> `Closes #<issue>`.

---

### M6 - Mobile, docs & v1.0.0 (Must-have)

#### M6-01: Mobile E2E flow 6, responsive layout and accessibility audit

**Owner:** `@f-db` · **Priority:** must · **Labels:** `area:frontend`, `area:e2e` · **Depends on:** `M0-04`, `M0-06`, `M1-02`, `M1-03`, `M2-05`, `M2-06`, `M3-02`
**Branches:** `test/e2e-mobile-a11y`
**Spec references:** §8.4, §9.3, §10.3
**UI:** `TripListPage`, `TripPage`, `MapView`, `PlacesPanel`, `ItineraryPanel`, `SegmentBuilder`, `TransitForm`, `ElevationProfile`, `ExportMenu`, `ComparePanel`, `RadarPanel`
**E2E:** `flow-6`

**Goal:** Audit responsive breakpoints and accessibility across all delivered components and automate mobile E2E `flow-6` (`@smoke`) with explicit DOM overflow verification.

**Acceptance criteria**

- [ ] Responsive layout verified at all 3 breakpoints (`>= 1024 px` left sidebar, `640–1023 px` overlay sidebar, `< 640 px` collapsible bottom sheet with toggle handle) with zero horizontal overflow at `360 px` and `390 px` widths.
- [ ] Accessibility audit checks `<label>` bindings, accessible names on every interactive control (no unlabeled icon buttons), `aria-hidden` on decorative icons, marker labels, visible `:focus-visible` outlines, and `Escape` closing on all dialogs (includes `ComparePanel`/`RadarPanel` if delivered; never blocked on undelivered stretch).
- [ ] E2E `flow-6` at `390×844` viewport is tagged `@smoke`, executes the explicit DOM assertion `document.documentElement.scrollWidth <= window.innerWidth`, opens/collapses the bottom sheet, and passes on Ubuntu, macOS, and Windows.
- [ ] Zero real network, zero `time.sleep`, user-facing locators only, and zero `expect(...)` inside Page Objects.

**Out of scope:** Native mobile apps or PWA offline caching (§11).
**PR plan:** PR 1 (`test/e2e-mobile-a11y`) -> `Closes #<issue>`.

#### M6-02: README and UI screenshots

**Owner:** `@lor3nz03` · **Priority:** must · **Labels:** `area:docs` · **Depends on:** `M6-01`
**Branches:** `docs/readme`
**Spec references:** §4.4, §10.2, §10.3

**Goal:** Publish a clear English `README.md` enabling anyone to run, test, and try Itinera locally or via Docker/GHCR, accompanied by fresh responsive screenshots.

**Acceptance criteria**

- [ ] English `README.md` accurately describes the delivered scope, architecture stack, and quickstart paths (local dev, `docker compose up --build`, and `ghcr.io/f-db/itinera:latest`).
- [ ] Documents optional `ITINERA_GOOGLE_MAPS_API_KEY` configuration (highlighting zero-key Leaflet fallback) and every verified test/lint/E2E/OpenAPI command from §10.3.
- [ ] Links directly to `docs/spec.md`, `docs/report.md`, `AGENTS.md`, and the GitHub Releases page.
- [ ] Fresh desktop, tablet, and mobile screenshots are committed under `docs/screenshots/` and embedded in `README.md`.

**Out of scope:** Full retrospective/architecture trade-offs (`M6-03`) and release tagging (`M6-04`).
**PR plan:** PR 1 (`docs/readme`) -> `Closes #<issue>`.

#### M6-03: Project report in docs/report.md

**Owner:** `@lor3nz03` · **Priority:** must · **Labels:** `area:docs` · **Depends on:** `M6-01`, `M6-02`
**Branches:** `docs/report`
**Spec references:** §4, §9, §10, §11

**Goal:** Produce the final co-authored exam report documenting design trade-offs, concrete quality evidence, honest AI-agent workflow practices, and known limitations.

**Acceptance criteria**

- [ ] English `docs/report.md` covers goals & delivered scope, architecture, data model, external services, and dual-engine map adapter (`GoogleMapAdapter` + `LeafletMapAdapter`).
- [ ] Documents technical choices & trade-offs (SQLite, pure domain, OpenAPI types, minimal Vitest, omitting `paths-ignore` in `ci.yml` so doc-only PRs pass required checks) plus quality evidence (coverage `>= 90%`, CI 4-OS matrix, BDD/Page Object E2E, Trace Viewer artifacts, Docker/GHCR, cross-platform/responsive).
- [ ] Includes honest AI-agent workflow section (RPAC cycle, `AGENTS.md` index, skills with `disable-model-invocation`, `/clear` context hygiene, fresh-eyes `/self-review`, mandatory human reviews, hand-written boundary tests) and limitations/future work (any cut stretch + SQLite-to-hosted-DB path).
- [ ] Co-authored input: `@f-db` contributes/reviews the sections on maps, trekking/routing, GPX, CI pipeline, and `v1.0.0` release so both members actively own the report for the individual oral exam.

**Out of scope:** Release tagging and final submission audit (`M6-04`).
**PR plan:** PR 1 (`docs/report`) -> `Closes #<issue>`.

#### M6-04: Release v1.0.0 and final traceability audit

**Owner:** `@f-db` · **Priority:** must · **Labels:** `area:ci-cd`, `area:docs` · **Depends on:** `M0-06`, `M1-04`, `M2-07`, `M3-03`, `M6-01`, `M6-02`, `M6-03`
**Branches:** `chore/release-v1.0.0`
**Spec references:** §9.3, §10.1–§10.3, §11

**Goal:** Execute the complete course-rubric and repository audit, apply the cut rule if any stretch milestone is unfinished, tag `v1.0.0`, verify public multi-arch GHCR delivery, and complete final submission.

**Acceptance criteria**

- [ ] Repository & branch protection audit confirms `f-db/itinera` is **public** with topics `unict-sqpd` and `unict-sqpd-2026-2027`, and `main` enforces: Require PR, >= 1 approval, conversation resolution, no force push/deletion, `Do not allow bypassing the above settings`, and all **11 exact required status checks** (`commits`, `lint-backend`, `lint-frontend`, `unit (ubuntu-latest)`, `unit (ubuntu-24.04-arm)`, `unit (macos-latest)`, `unit (windows-latest)`, `e2e (ubuntu-latest)`, `e2e (macos-latest)`, `e2e (windows-latest)`, `docker-build`).
- [ ] Code & test hygiene audit confirms zero disabled lint/type rules (`# noqa`, `type: ignore`, `eslint-disable`, `@ts-ignore`, `any`, `pragma: no cover`), zero skipped tests, backend coverage `>= 90%`, full E2E green on Ubuntu, `@smoke` green on macOS/Windows, and zero open PRs or stale branches.
- [ ] **Cut rule (if `M4` or `M5` unfinished):** reviewed PR moves undelivered stretch features cleanly to `docs/spec.md` §11 (*Future work*), updates `docs/backlog.md`, `README.md`, and `docs/report.md`, and closes skipped stretch milestones as not planned.
- [ ] Creates annotated tag `v1.0.0`; verifies GitHub Release notes, **public** `ghcr.io/<owner>/itinera` visibility with both `linux/amd64` and `linux/arm64` manifest entries (`v1.0.0` + `latest`), and clean `docker compose up --build`.
- [ ] Final submission email sent to Prof. Borzì (`stefano.borzi@unict.it`) with repo URL, `v1.0.0` release link, and group member details.

**Out of scope:** New feature development or post-release changes.
**PR plan:** PR 1 (`chore/release-v1.0.0`) -> `Closes #<issue>`, then push annotated tag `v1.0.0`.

---

## Traceability matrix

### Business rules (`docs/spec.md` §3 — BR-1..BR-42)

| Rule | Topic | Issues |
| :--- | :--- | :--- |
| BR-1 | Timestamps (`now_fn`) and `start_date` | `M0-02` |
| BR-2 | Strict request bodies (`extra="forbid"`) and PATCH semantics | `M0-02`, `M1-01`, `M2-01`, `M2-02`, `M2-04` |
| BR-3 | Contiguous positions, exact-permutation reorder, renumbering | `M2-01`, `M2-02`, `M2-04` |
| BR-4 | Cascading deletes and place-reference nulling | `M0-02`, `M1-01`, `M2-01`, `M2-02`, `M2-04` |
| BR-5 | Coordinate bounds and precision rounding | `M0-02`, `M1-01`, `M2-04`, `M3-01` |
| BR-6 | Default list ordering by `id` | `M0-02`, `M1-01`, `M2-01` |
| BR-7 | Maps config (`Google Maps` optional + `Leaflet` fallback) | `M0-02`, `M1-02` |
| BR-8 | Trip fields, validation ranges, and defaults | `M0-02` |
| BR-9 | Trip PATCH and `404` vs `422` status codes | `M0-02`, `M2-01`, `M2-02`, `M2-04` |
| BR-10 | Place fields, 8 categories, priority `0..3` | `M1-01` |
| BR-11 | Duplicate place detection `< 50 m` | `M1-01` |
| BR-12 | Place list filters and immutable `trip_id` | `M1-01` |
| BR-13 | Local location parser formats (no network) | `M1-01` |
| BR-14 | Geocoding (Photon -> Nominatim fallback) | `M1-01` |
| BR-15 | Scenario fields and hex color validation | `M2-01` |
| BR-16 | Scenario transactional deep duplication | `M2-01` |
| BR-17 | Day & stay fields, trip-ownership check, PATCH/DELETE | `M2-02` |
| BR-18 | Computed BRouter segments, retry, and straight-line fallback | `M2-04` |
| BR-19 | Hand-drawn `manual` tracks with densification & DEM elevation | `M2-03`, `M2-04` |
| BR-20 | Manual public-transport (`transit`) segments | `M2-04` |
| BR-21 | Segment PATCH/DELETE and immutability of geometry/metrics | `M2-04` |
| BR-22 | GPX upload validation (`defusedxml`, 5 MiB limit) | `M3-01` |
| BR-23 | GPX waypoint import | `M3-01` |
| BR-24 | GPX track import & RDP 5 m simplification | `M3-01` |
| BR-25 | GPX 1.1 export (scenario or single day) | `M3-01` |
| BR-26 | Eligible places for coverage/comparison (M4 stretch) | `M4-01` |
| BR-27 | Covered place definition — 500 m trek, stays, transit endpoints (M4) | `M4-01` |
| BR-28 | Scenario totals, priority coverage, `missed_must_see` (M4) | `M4-01` |
| BR-29 | Automatic warnings (`overload`, `no_water`, `logistic_gap`) & order (M4) | `M4-01` |
| BR-30 | Scenario comparison selection (2–3 scenarios) (M4) | `M4-01` |
| BR-31 | Trip sheet export Markdown & HTML content (M4) | `M4-02` |
| BR-32 | Jinja2 autoescape, print CSS, XSS protection (M4) | `M4-02` |
| BR-33 | Trekking Radar bbox validation, area guard & layers (M5 stretch) | `M5-01` |
| BR-34 | Overpass mirror fallback & POI normalization (M5) | `M5-01` |
| BR-35 | Radar 72 h SQLite cache (`radar_cache`) via `now_fn` (M5) | `M5-01` |
| BR-36 | Haversine distance (`R = 6371.0088 km`) | `M2-03` |
| BR-37 | Point-to-segment/polyline equirectangular distance | `M2-03`, `M4-01` |
| BR-38 | Elevation gain/loss (`3 m` threshold) | `M2-03` |
| BR-39 | Walking & road duration rules (`50 km/h` road fallback) | `M2-03` |
| BR-40 | Ramer–Douglas–Peucker simplification (`5.0 m`) | `M2-03`, `M3-01` |
| BR-41 | Polyline densification (`75.0 m` step, `360` max points) | `M2-03`, `M2-04` |
| BR-42 | Numeric precision & rounding rules | `M2-03` |

### API contract (`docs/spec.md` §6 — 34 operations)

| Operation | Scope | Issues |
| :--- | :---: | :--- |
| `GET /api/health` | must | `M0-02` |
| `GET /api/config/maps` | must | `M0-02` |
| `GET /api/trips` | must | `M0-02` |
| `POST /api/trips` | must | `M0-02` |
| `GET /api/trips/{trip_id}` | must | `M0-02` |
| `PATCH /api/trips/{trip_id}` | must | `M0-02` |
| `DELETE /api/trips/{trip_id}` | must | `M0-02` |
| `GET /api/trips/{trip_id}/places` | must | `M1-01` |
| `POST /api/trips/{trip_id}/places` | must | `M1-01` |
| `PATCH /api/places/{place_id}` | must | `M1-01` |
| `DELETE /api/places/{place_id}` | must | `M1-01` |
| `POST /api/parse-location` | must | `M1-01` |
| `GET /api/geocode` | must | `M1-01` |
| `POST /api/trips/{trip_id}/places/import-gpx` | must | `M3-01` |
| `GET /api/trips/{trip_id}/scenarios` | must | `M2-01` |
| `POST /api/trips/{trip_id}/scenarios` | must | `M2-01` |
| `GET /api/scenarios/{scenario_id}` | must | `M2-01` |
| `PATCH /api/scenarios/{scenario_id}` | must | `M2-01` |
| `DELETE /api/scenarios/{scenario_id}` | must | `M2-01` |
| `POST /api/scenarios/{scenario_id}/duplicate` | must | `M2-01` |
| `POST /api/scenarios/{scenario_id}/days` | must | `M2-02` |
| `PUT /api/scenarios/{scenario_id}/days/order` | must | `M2-02` |
| `PATCH /api/days/{day_id}` | must | `M2-02` |
| `DELETE /api/days/{day_id}` | must | `M2-02` |
| `POST /api/days/{day_id}/segments/route` | must | `M2-04` |
| `POST /api/days/{day_id}/segments/transit` | must | `M2-04` |
| `POST /api/days/{day_id}/segments/import-gpx` | must | `M3-01` |
| `PUT /api/days/{day_id}/segments/order` | must | `M2-04` |
| `PATCH /api/segments/{segment_id}` | must | `M2-04` |
| `DELETE /api/segments/{segment_id}` | must | `M2-04` |
| `GET /api/scenarios/{scenario_id}/export` | must (`gpx`) / stretch (`md`,`html`) | `M3-01`, `M4-02` |
| `GET /api/scenarios/{scenario_id}/warnings` | stretch | `M4-01` |
| `GET /api/trips/{trip_id}/compare` | stretch | `M4-01` |
| `GET /api/radar` | stretch | `M5-01` |

### Frontend components (`docs/spec.md` §8 — 11 components)

| Component | Scope | Issues |
| :--- | :---: | :--- |
| `TripListPage` | must | `M1-02`, `M6-01` |
| `TripPage` | must | `M1-02`, `M4-03`, `M5-02`, `M6-01` |
| `MapView` | must | `M1-02`, `M1-03`, `M2-06`, `M5-02`, `M6-01` |
| `PlacesPanel` | must | `M1-03`, `M3-02`, `M6-01` |
| `ItineraryPanel` | must | `M2-05`, `M2-06`, `M3-02`, `M6-01` |
| `SegmentBuilder` | must | `M2-06`, `M6-01` |
| `TransitForm` | must | `M2-06`, `M6-01` |
| `ElevationProfile` | must | `M3-02`, `M6-01` |
| `ExportMenu` | must/stretch | `M3-02`, `M4-03`, `M6-01` |
| `ComparePanel` | stretch | `M4-03`, `M6-01` |
| `RadarPanel` | stretch | `M5-02`, `M6-01` |

### E2E flows (`docs/spec.md` §9.3 — 6 flows)

| Flow | Scope | Description | Issues |
| :--- | :---: | :--- | :--- |
| `flow-1` | must (`@smoke` reduced) | Trip, places (search, paste coords, 50 m duplicate, filters) + Google Maps failover | `M1-04` |
| `flow-2` | must | Itinerary (scenario, days + stay, routed trek, manual hand-drawn trek, transit, totals) | `M2-07` |
| `flow-3` | must | GPX import/export and elevation profile chart | `M3-03` |
| `flow-4` | stretch | Compare scenarios and Markdown/HTML trip sheet | `M4-04` |
| `flow-5` | stretch | Trekking Radar scan (fake Overpass) & promote to place | `M5-03` |
| `flow-6` | must (`@smoke`) | Mobile `390×844` responsive flow with explicit DOM overflow assertion | `M6-01` |

### CI/CD, delivery, and rubric evidence (`docs/spec.md` §10)

| Item / Rubric criterion | Primary issues |
| :--- | :--- |
| `ci.yml` (`commits`, `lint-backend`, `lint-frontend`, `unit` 4-OS, `e2e` 3-OS, `docker-build`) | `M0-06` |
| `docker.yml` (multi-arch `ghcr.io`) & `release.yml` (tag `v*.*.*`) | `M0-05`, `M6-04` |
| Git & collaboration (4 pts) | `M0-01`, `M0-06`, `M6-04` |
| Pipeline (2 pts) | `M0-06`, `M6-04` |
| Lint & type check (2 pts) | `M0-02`, `M0-03`, `M0-06` |
| Unit tests >= 90% coverage (3 pts) | `M0-02`, `M0-03`, `M0-06`, `M1-01`–`M3-02`, `M4-01`–`M5-02` |
| E2E Playwright + BDD + Page Object (3 pts) | `M0-04`, `M0-06`, `M1-04`, `M2-07`, `M3-03`, `M4-04`, `M5-03`, `M6-01` |
| Code structure & quality (2 pts) | `M0-02`, `M0-03`, `M1-01`–`M6-01` |
| Documentation & ease of trying (1 pt) | `M0-01`, `M6-02`, `M6-03`, `M6-04` |
| Docker & delivery (2 pts) | `M0-05`, `M6-04` |
| Agentic engineering (4 pts) | `M0-01`, `M6-03`, `M6-04` |
| Cross-platform & responsive (2 pts) | `M0-04`, `M0-05`, `M0-06`, `M1-02`–`M3-03`, `M6-01` |
| Project technologies (1 pt) | `M0-02`, `M1-01`, `M1-02`, `M2-04`, `M3-01`, `M3-02`, `M4-02`, `M5-01` |
| Report (1 pt) | `M6-03` |

---

## Suggested execution waves

1. **Wave 1 — Foundations (`M0`, must):** `M0-01` -> `M0-02`; then `M0-03`, `M0-04`, `M0-05` -> `M0-06`.
2. **Wave 2 — Trips, Maps & Places (`M1`, must):** `M1-01` (`@lor3nz03`) and `M1-02` (`@f-db`) in parallel -> `M1-03` (`@lor3nz03`) -> `M1-04` (`@lor3nz03`).
3. **Wave 3 — Itinerary, Routing & Manual Tracks (`M2`, must):** `M2-01` (`@lor3nz03`) and `M2-03` (`@f-db`) in parallel -> `M2-02` (`@lor3nz03`) -> `M2-04` (`@f-db`) -> `M2-05` (`@lor3nz03`) -> `M2-06` (`@f-db`) -> `M2-07` (`@f-db` cross-test).
4. **Wave 4 — GPX & Elevation (`M3`, must):** `M3-01` (`@f-db`) -> `M3-02` (`@f-db`) -> `M3-03` (`@lor3nz03` cross-test).
5. **Wave 5 — Stretch (`M4` & `M5`, if time permits):** `M4-01`..`M4-03` (`@lor3nz03`) -> `M4-04` (`@f-db` cross-test); in parallel or after `M4`, `M5-01`..`M5-02` (`@f-db`) -> `M5-03` (`@lor3nz03` cross-test).
6. **Wave 6 — Release (`M6`, must):** `M6-01` (`@f-db`) -> `M6-02` & `M6-03` (`@lor3nz03`, co-authored report) -> `M6-04` (`@f-db`, applying cut rule for any unfinished stretch before tagging `v1.0.0`).
