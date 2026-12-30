# Onboarding

Reference guide for environment setup, repository layout, configuration, cross-platform commands, and CI checks. `docs/spec.md` (v2.1) remains the single source of truth.

## Scope at a glance

- **Must-have (`M0`, `M1`, `M2`, `M3`, `M6`):** walking skeleton, CI/CD & Docker, trips/places with dual-engine Google Maps + Leaflet map and geocoding, scenarios/days/routing with hand-drawn manual tracks + DEM elevation and manual transit, GPX import/export + elevation profile, mobile E2E, README, report, and `v1.0.0` release.
- **Stretch (`M4`, `M5`, in priority order):** `M4` Compare & trip sheet (Markdown/HTML), `M5` Trekking Radar (OSM Overpass with 72 h SQLite cache). If cut before `v1.0.0`, `M6-04` moves undelivered items to `docs/spec.md` §11.
- **Explicit exclusions:** see `docs/spec.md` §11 (never implement non-trekking/Wikipedia radar, Google Routes/Places paid APIs, KML/KMZ, travel-only mode, Plan B, global undo/redo, inbox, JSON backup, reverse geocoding, seed demo data, accounts/login/LAN pairing, hosted cloud deployment, multi-language UI, or PostgreSQL/migrations).

## Repository layout (`docs/spec.md` §4.2)

```text
itinera/
├── AGENTS.md
├── opencode.jsonc               # least-privilege OpenCode shell permissions
├── README.md
├── Dockerfile · .dockerignore · compose.yaml · .env.example
├── .gitignore · pyproject.toml · uv.lock
├── .agents/
│   ├── docs/{onboarding.md, workflow.md, conventions.md}
│   ├── skills/<name>/SKILL.md
│   └── plans/                   # gitignored temporary RPAC drafts
├── .github/
│   ├── workflows/{ci.yml, docker.yml, release.yml}
│   └── pull_request_template.md
├── docs/{spec.md, backlog.md, report.md, plans/}
├── backend/
│   ├── openapi.json
│   ├── scripts/export_openapi.py
│   ├── app/
│   │   ├── main.py · config.py · dependencies.py
│   │   ├── api/                 # FastAPI routers (HTTP + schema validation)
│   │   ├── schemas/             # strict Pydantic v2 models
│   │   ├── services/            # use cases + transactions
│   │   ├── repositories/        # Protocol + parameterized sqlite3
│   │   ├── domain/              # pure stdlib functions, zero I/O
│   │   ├── clients/             # Protocol + httpx external clients
│   │   ├── db/{connection.py, schema.sql}
│   │   └── templates/           # Jinja2 summary templates (M4)
│   └── tests/{conftest.py, unit/, e2e/{app_factory.py,conftest.py,features/,steps/,pages/}}
└── frontend/
    ├── package.json · package-lock.json · tsconfig.json · vite.config.ts
    ├── eslint.config.js · .prettierrc · index.html
    └── src/{main.tsx, App.tsx, api/, components/, pages/, hooks/, i18n/, types/, styles.css}
```

*Note:* Backend, frontend, Docker, and workflow files arrive in `M0-02` through `M0-06`.

## Architecture layers & DI seam

- **Flow:** `api/` -> `services/` -> `repositories/` (`Protocol` + SQLite) & `clients/` (`Protocol` + `httpx`) -> `domain/` (pure zero-I/O stdlib).
- **App factory:** `create_app(settings, routing_client, elevation_client, geocoder, radar_client, now_fn)` wires typed `Protocol` seams so unit and E2E tests inject deterministic fakes and a fixed UTC clock.
- **SQLite:** initialized from `backend/app/db/schema.sql`, `PRAGMA foreign_keys = ON` on every connection, `PRAGMA journal_mode = WAL` at startup. Never commit `.db` files.
- **Frontend serving:** Vite proxies `/api` to `http://127.0.0.1:8000` in dev; FastAPI serves `ITINERA_STATIC_DIR` (`frontend/dist`) in production with `/api/*` taking precedence.

## Configuration (`docs/spec.md` §4.4)

`pydantic-settings` reads `ITINERA_*` variables from environment and `.env` (`extra="ignore"`):

- Core: `ITINERA_HOST` (`127.0.0.1`; `0.0.0.0` in container), `ITINERA_PORT` (`8000`), `ITINERA_DB_PATH` (`data/itinera.db`), `ITINERA_STATIC_DIR` (`frontend/dist`).
- Maps: `ITINERA_GOOGLE_MAPS_API_KEY` (empty by default -> automatic key-free Leaflet fallback in Docker, CI, and E2E).
- External APIs: `ITINERA_ROUTER_URL` (BRouter, 10 s), `ITINERA_ELEVATION_URL` (Open-Meteo DEM, chunk `<= 100` pts, 10 s), `ITINERA_GEOCODER_URL` (Photon, 10 s), `ITINERA_NOMINATIM_URL` (Nominatim fallback, 10 s), `ITINERA_OVERPASS_URLS` (M5, 25 s), `ITINERA_USER_AGENT` (`Itinera/1.0`).

Never commit `.env` or inline API keys; use `.env.example` for placeholders (added in `M0-05`).

## Cross-platform commands (`docs/spec.md` §10.3)

Use `pathlib.Path` and explicit `encoding="utf-8"` / `newline="\n"` everywhere. Do not rely on POSIX-only shell syntax, and **never** use PowerShell `>` redirection to write JSON/UTF-8 files (it emits UTF-16 BOM).

```bash
# Backend
uv sync
uv run uvicorn app.main:create_app --factory --app-dir backend --reload
uv run pytest
uv run ruff check . && uv run ruff format --check . && uv run mypy backend
uv run python backend/scripts/export_openapi.py

# End-to-end
uv run playwright install chromium
uv run pytest backend/tests/e2e --no-cov

# Frontend
npm --prefix frontend ci
npm --prefix frontend run dev
npm --prefix frontend run test
npm --prefix frontend run lint && npm --prefix frontend run format:check && npm --prefix frontend run typecheck
npm --prefix frontend run build
npm --prefix frontend run gen:api

# Container
docker compose up --build
```

## CI overview (`docs/spec.md` §10.1)

`.github/workflows/ci.yml` (added in `M0-06`) runs on every PR and push to `main` with no `paths`/`paths-ignore` filters, 40-char SHA-pinned actions, `fail-fast: false`, and `cancel-in-progress` on PRs.

- **6 jobs:** `commits` (`cz check`), `lint-backend` (`ruff`, `mypy`), `lint-frontend` (`test`, `lint`, `format:check`, `typecheck`, `build`, `gen:api` diff check), `unit` (4 OS/arch runners, `--cov-fail-under=90`), `e2e` (Ubuntu full, macOS & Windows `-m smoke`, `--no-cov`, traces on failure), `docker-build`.
- **11 exact required status checks on `main`:** `commits`, `lint-backend`, `lint-frontend`, `unit (ubuntu-latest)`, `unit (ubuntu-24.04-arm)`, `unit (macos-latest)`, `unit (windows-latest)`, `e2e (ubuntu-latest)`, `e2e (macos-latest)`, `e2e (windows-latest)`, `docker-build`.
