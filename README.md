# Itinera

> **Status:** Repository bootstrap (`M0-01`). Application code, Docker assets, and CI workflows land in `M0-02` through `M0-06`. The full README with UI screenshots will be completed in `M6-02`.

Itinera is a single-user web application for planning multi-day trekking and multimodal trips (walking, road transfers, and public transport) on an interactive map. It runs locally or in a single Docker container, persists data in SQLite, and requires no accounts or paid services.

## Planned highlights

- **Trips & places:** Organize trips, map defaults, walking thresholds, and categorized points of interest with 50 m duplicate warnings, local coordinate/link parsing, and Photon/Nominatim geocoding.
- **Dual-engine map:** Uses Google Maps JavaScript API v3 when optional `ITINERA_GOOGLE_MAPS_API_KEY` is configured, with automatic fallback to key-free Leaflet base layers and CAI hiking trail overlays.
- **Itinerary & routing:** Alternative scenarios, ordered days with stays, BRouter routing (with retry and straight-line fallback), hand-drawn manual tracks with DEM elevation sampling, and manual transit segments.
- **GPX & elevation profile:** Secure GPX 1.0/1.1 import/export (`defusedxml`, 5 MiB cap, RDP simplification) and an interactive SVG elevation profile.
- **Stretch scope (`M4`–`M5`):** Side-by-side scenario comparison, Markdown/HTML trip sheet export, and OSM Overpass Trekking Radar.

## Documentation

- [Technical Specification (`docs/spec.md`)](docs/spec.md) — v2.1 single source of truth for scope, business rules, architecture, data model, API contract, testing, and CI/CD.
- [Delivery Backlog (`docs/backlog.md`)](docs/backlog.md) — v2.1 milestones (`M0`–`M6`), issue ownership, dependencies, and Definition of Done.
- [Agent Index (`AGENTS.md`)](AGENTS.md) — lean cross-agent entry point linking to `.agents/docs/` and `.agents/skills/`.
- [RPAC Plan Template (`docs/plans/000-template.md`)](docs/plans/000-template.md) — template for committed task plans (`docs/plans/NNN-task.md`).

## Planned stack & commands

- **Backend:** Python 3.13 (`uv`), FastAPI, Pydantic v2, `httpx`, `defusedxml`, Jinja2, SQLite.
- **Frontend:** React, TypeScript 5.x (`strict`), Vite, Leaflet / Google Maps JS API v3, Vitest.
- **Testing & CI:** `pytest` (`>= 90%` backend coverage), Playwright + `pytest-bdd` + Page Objects, GitHub Actions across Linux (x86_64/arm64), macOS, and Windows, multi-arch Docker image on `ghcr.io`.

Once `M0-02`–`M0-05` are merged, follow the authoritative cross-platform local commands in [`docs/spec.md` §10.3](docs/spec.md#103-cross-platform--local-commands).

## Course & maintainers

- **Course topics:** `unict-sqpd`, `unict-sqpd-2026-2027`
- **Maintainers:** [@f-db](https://github.com/f-db) and [@lor3nz03](https://github.com/lor3nz03)
