# Itinera — Technical Specification

Version: 2.1
Status: baseline for implementation

This document is the source of truth for the Itinera repository: scope, domain rules, architecture, data model, API contract, testing, CI/CD, and delivery. Implementation details not fixed here (such as minor UI copy, internal helper names, or layout styling nuances) are decided during development and documented in code or PR plans. All repository artifacts are written in English.

## Contents

1. Purpose and scope
2. Glossary and domain model
3. Business rules
4. Architecture
5. Data model
6. API contract
7. Architecture flow
8. Frontend
9. Testing strategy
10. CI/CD, delivery, and local deployment
11. Out of scope and future work

---

## 1. Purpose and scope

Itinera is a single-user web application for planning multi-day trekking and multimodal trips (walking, road transfers, and public transport) on an interactive map. It runs locally or in a single Docker container, stores data in SQLite, and requires no accounts or paid services.

### Must-have scope (v1.0 baseline — M0, M1, M2, M3, M6)

- **Trips:** manage trips with map center/zoom, optional start date, and personal walking parameters.
- **Interactive maps (Google Maps + Leaflet fallback):** use **Google Maps JavaScript API v3** (Roadmap, Terrain, Satellite, Street View, CAI hiking overlay) when optional `ITINERA_GOOGLE_MAPS_API_KEY` is provided (covered by Google's free monthly tier), with automatic fallback to key-free **Leaflet** base layers + CAI overlay so Docker, CI, and E2E work with zero keys.
- **Places:** collect and filter places of interest and logistics points via map click, place search (Photon with Nominatim fallback), pasted coordinates/map links (strictly local parsing), or GPX waypoints, with 50 m duplicate warnings.
- **Scenarios, days, and segments:** organize alternative scenarios on the same trip into ordered days (with optional stays) and ordered segments:
  - computed `trek` / `road` routes via BRouter with retry and straight-line fallback;
  - **hand-drawn `manual` routes** on the map for `trek` / `road`, with automatic polyline densification and DEM elevation sampling (graceful fallback if DEM is unavailable);
  - manual `transit` segments (bus, train, ferry).
- **GPX & elevation profile:** secure GPX 1.0/1.1 import (waypoints and tracks via `defusedxml`, 5 MiB limit, RDP simplification), GPX 1.1 export (scenario or single day), and an interactive SVG elevation profile across segment/day/scenario scopes.
- **Responsive UI, quality gates, and delivery:** desktop/tablet/mobile responsive layout, CI pipeline across 4 OS/arch targets, Playwright + `pytest-bdd` + Page Object E2E, multi-arch Docker image on `ghcr.io`, release workflow, README, and report.

### Optional / Stretch scope (M4, M5 — ordered by priority)

- **M4 — Compare & trip sheet:** side-by-side comparison of 2–3 scenarios (totals, priority coverage, missed must-sees, automatic warnings) and printable HTML / Markdown trip sheet export via Jinja2.
- **M5 — Trekking Radar (OSM Overpass):** discover trekking-relevant OSM POIs (`shelter`, `water`, `nature`, `trails`, `transit`) inside the visible map area with a 72 h SQLite cache and one-click promotion to trip places.

If a stretch milestone is not delivered before `v1.0.0`, the release cut rule moves its features and rules to Section 11 in a reviewed PR so `docs/spec.md` always matches the delivered product.

---

## 2. Glossary and domain model

| Term | Definition |
| :--- | :--- |
| **Trip** | Top-level container owning places, scenarios, map defaults, and walking thresholds. |
| **Place** | Map point belonging to one trip, with `category`, `priority` (`0..3`), coordinates, and optional elevation, notes, and source URL. |
| **Category** | `nature`, `history`, `culture`, `hut`, `camp`, `lodging`, `water`, `transit_stop`. |
| **Priority** | Integer `0..3`. `0` = logistics (excluded from coverage); `1..3` = interest stars (`3` = must-see). |
| **Scenario** | Alternative itinerary hypothesis on a trip, owning ordered days. |
| **Day** | Ordered step of a scenario with optional title, notes, overnight stay, and ordered segments. |
| **Segment** | Movement inside a day (`mode`: `trek`, `road`, `transit`; `source`: `routed`, `fallback`, `gpx`, `manual`). |
| **Waypoint / Geometry** | Input `{lat, lng}` clicks vs ordered `{lat, lng, elevation_m}` track points. |
| **Eligible place** | Place with `category` in (`nature`, `history`, `culture`) and `priority >= 1`. |
| **Linked place** | Any place used as a day `stay_place_id`, a transit endpoint (`from_place_id`/`to_place_id`), or within `500 m` of a `trek` segment. |
| **Trek totals** | Distance, ascent/descent, and walking time summed strictly from `mode = "trek"` segments. |

Relationships: `Trip 1..* Place`, `Trip 1..* Scenario`, `Scenario 1..* Day`, `Day 1..* Segment`; optional references `Day.stay_place_id -> Place`, `Segment.from_place_id / to_place_id -> Place`.

---

## 3. Business rules

Rules are numbered `BR-1`..`BR-42`. Values and thresholds here are authoritative for services and tests.

### 3.1 General rules

- **BR-1** `created_at` timestamps are ISO 8601 UTC (`YYYY-MM-DDTHH:MM:SSZ`) from an injectable clock (`now_fn`). Optional `start_date` is `YYYY-MM-DD`; invalid dates return `422`.
- **BR-2** Input models are strict (`extra="forbid"` -> `422`); invalid enums, ranges, or path/query integers return `422`. PATCH accepts partial subsets: omitted fields stay unchanged, explicit `null` clears nullable fields.
- **BR-3** `position` is contiguous `1..n` within its parent (days per scenario, segments per day). Creates append at `count + 1`. Reorder requests must pass the exact permutation of current child IDs (`422` otherwise). Reorder and delete renumber siblings `1..n` in one transaction.
- **BR-4** Delete cascades: deleting a trip removes places, scenarios, days, and segments; deleting a scenario removes days and segments; deleting a day removes segments; deleting a place sets `days.stay_place_id`, `segments.from_place_id`, and `segments.to_place_id` to `NULL`.
- **BR-5** Coordinates satisfy `-90 <= lat <= 90` and `-180 <= lng <= 180`, stored/returned rounded to 6 decimals; elevations rounded to 1 decimal.
- **BR-6** List responses are ordered by `id` ascending unless a positional or explicit order applies.

### 3.2 Map configuration and trips

- **BR-7** `GET /api/config/maps` returns `{"default_provider": "google" | "leaflet", "google_maps_api_key": string | null}` derived from optional `ITINERA_GOOGLE_MAPS_API_KEY`. When unset/blank, `default_provider = "leaflet"` and `google_maps_api_key = null` (zero-secret default for Docker, CI, and E2E). When configured, `default_provider = "google"` while Leaflet remains selectable as a free fallback. Provider selection uses a pure frontend helper and is verified via backend unit, Vitest, and a deterministic E2E failover test (§9.1–§9.3).
- **BR-8** Creating a trip requires `name` (trimmed 1–120), `center_lat`, and `center_lng`. Optional fields and defaults: `area` (`<= 200`, `null`), `zoom` (`1..20`, `9`), `start_date` (`null`), `pace_kmh` (`> 0`, `4.5`), `ascent_mh` (`> 0`, `500`), `descent_mh` (`> 0`, `1000`), `max_daily_walk_min` (`> 0`, `360`), `max_daily_ascent_m` (`> 0`, `1200`).
- **BR-9** `PATCH /api/trips/{trip_id}` applies `BR-8` rules (`name`, if sent, must stay non-empty). Missing URL path resource IDs return `404`; referenced IDs in request bodies or relational query parameters that are missing or belong to another trip/parent return `422` (see crisp rule in §4.5).

### 3.3 Places, location parsing, and geocoding

- **BR-10** A place requires `name` (trimmed 1–120), `category` (8 categories), `lat`, and `lng`; optional `priority` (`0..3`, default `1`), `elevation_m`, `notes` (`<= 2000`), `source_url` (absolute `http://` or `https://`, `<= 2048`).
- **BR-11** On creation, the response includes `possible_duplicate_of`: ID of the closest existing place in the same trip strictly below `0.05 km` (`50 m`, lowest ID on tie), or `null`. Creation is never blocked.
- **BR-12** `GET /api/trips/{trip_id}/places` supports combinable `category` and `min_priority` (`0..3`) filters (`404` missing trip, `422` invalid filter). `trip_id` is immutable on PATCH; DELETE applies `BR-4`.
- **BR-13** `POST /api/parse-location` is strictly local (no network). Empty text -> `422`. Parses: decimal pairs (comma/semicolon/whitespace), DMS pairs (`N/S`, `E/W`), Google Maps URLs (`/@lat,lng`, `!3dLAT!4dLNG`, `!2dLNG!3dLAT`, coordinate query params `q/query/ll/center/daddr/saddr/destination/origin`, `/maps/search/lat,lng`), and URLs embedded in text. Returns `{lat, lng, name, source_url}` (6-decimal coords; `source_url` only for `http(s)`). `name` is extracted from `/maps/place/<name>` or a non-coordinate `q`/`query`/`destination` query param when present (decoding HTML entities and stripping ` - Google Maps`), otherwise `null`. Rejects shorteners (`maps.app.goo.gl`, `goo.gl`, `g.co`), out-of-range coords, and coordinate-less URLs with `422`.
- **BR-14** `GET /api/geocode?q=` trims `q` (length `2..200`, else `422`). Calls Photon (`ITINERA_GEOCODER_URL`, `limit=6`, `lang=en`, timeout 10 s); falls back to Nominatim (`ITINERA_NOMINATIM_URL`, `format=jsonv2`, `limit=6`, `User-Agent`, timeout 10 s) on error or zero results. Maps up to 6 `{name, lat, lng}` (6 decimals). Both empty -> `200 {"results": []}`; both fail -> `502`.

### 3.4 Scenarios and days

- **BR-15** Scenario fields: `name` (trimmed 1–120), optional `description` (`<= 2000`), `color` matching `^#[0-9a-fA-F]{6}$` (default `#2563eb`).
- **BR-16** `POST /api/scenarios/{scenario_id}/duplicate` deep-copies the scenario, all days, and all segments in one transaction with new IDs, preserved positions, and preserved trip place references. Optional `name` (trimmed 1–120; default `"{original} (copy)"`). Returns `201 ScenarioDetail`.
- **BR-17** Day fields (all optional; empty `{}` allowed on create): `title` (`<= 200`), `notes` (`<= 2000`), `stay_type` (`tent|hut|lodging|other|null`), `stay_name` (`<= 200`), `stay_place_id` (must exist and belong to owning trip else `422`), `stay_cost` (`>= 0`), `stay_status` (`idea|booked|confirmed`, default `idea`), `stay_url` (`http(s)`, `<= 2048`). Create appends day with `segments: []`; PATCH clears nullable fields on `null`; DELETE cascades segments and renumbers (`BR-3`, `BR-4`).

### 3.5 Segments (computed routes, hand-drawn manual tracks, and transit)

- **BR-18** Computed route segments (`POST /api/days/{day_id}/segments/route` with non-manual profile): requires `mode` (`trek`|`road`) and `waypoints` (2–50 valid coords). Allowed BRouter profiles: `trek` -> `hiking-beta` (default), `hiking-mountain`, `shortest`; `road` -> `car-eco` (default); any other combination -> `422`. Calls BRouter (`lonlats`, `profile`, `alternativeidx=0`, `format=geojson`, timeout 10 s). If `hiking-beta` fails with HTTP/JSON/short-geometry error (not connection error), retries once with `hiking-mountain`. If routing still fails, falls back to straight-line waypoints (`source="fallback"`, `elevation_m=null`, `ascent_m=0`, `descent_m=0`, Haversine distance); else `source="routed"`. Computes duration via `BR-39` and appends segment (`201`).
- **BR-19** Hand-drawn manual track segments (`POST /api/days/{day_id}/segments/route` with `profile="manual"` on `mode="trek"` or `mode="road"`, 2–50 waypoints): does **not** call BRouter. Stores the user's clicked points in `waypoints`, densifies the polyline (`BR-41`), and queries `ElevationClient` (Open-Meteo `GET ITINERA_ELEVATION_URL` with comma-separated `latitude`/`longitude`, chunked `<= 100` pts/request, timeout 10 s, elevations rounded to 1 decimal). Stores densified points with DEM elevations in `geometry`, computes Haversine distance, ascent/descent (`BR-38`), and duration (`BR-39`), and creates the segment with `source="manual"` (`201`). If `ElevationClient` fails or returns missing/mismatched elevations, keeps `source="manual"` and falls back to the user-clicked points with `elevation_m=null`, `ascent_m=0`, `descent_m=0` (still returning `201`).
- **BR-20** Manual transit segments (`POST /api/days/{day_id}/segments/transit`): requires `transit_line` (trimmed 1–120); optional `transit_from`/`transit_to` (`<= 120`), `departure_time`/`arrival_time` (`HH:MM` 24h), `duration_min` (`>= 0`, default `0`), `cost` (`>= 0`), `notes` (`<= 2000`), same-trip `from_place_id`/`to_place_id` (`422` if missing or wrong trip). Creates `mode="transit"`, `source="manual"`, empty waypoints/geometry, zero distance/ascent/descent (`201`).
- **BR-21** Segment PATCH accepts only `notes`, `cost`, and (only when `mode="transit"`, else `422`) transit fields. `geometry`, `mode`, `source`, and computed metrics are immutable via PATCH. DELETE removes the segment and renumbers siblings (`BR-3`).

### 3.6 GPX import and export (Must-have — M3)

- **BR-22** GPX uploads use `multipart/form-data` `file` (missing -> `422`), max **5 MiB** (`5 * 1024 * 1024` bytes), valid GPX 1.0/1.1 parsed via `defusedxml` (rejecting DTDs, entity declarations, and invalid XML with `400`). XML elements match by local tag name.
- **BR-23** Waypoint import (`POST /api/trips/{trip_id}/places/import-gpx`): preserves XML document order and converts each `<wpt>` to a place (`<name>` or `"GPX waypoint"`, optional `<ele>` rounded to 1 decimal, `<desc>` or `<cmt>` -> `notes`, optional multipart `category` default `nature` and `priority` default `1`, `source_url=null`, coordinates rounded to 6 decimals). Zero `<wpt>` -> `400`. Returns `201 {"created": Place[]}`.
- **BR-24** Track import (`POST /api/days/{day_id}/segments/import-gpx`): uses first `<trk>` (`>= 2` `<trkpt>`) else first `<rte>` (`>= 2` `<rtept>`) else `400`. Simplifies geometry with RDP 5 m (`BR-40`), projects the simplified geometry to `waypoints` (`{lat, lng}`), stores rounded coordinates (6 decimals) and elevations (1 decimal), computes distance, ascent/descent, and walking duration on the simplified geometry, and creates a `mode="trek"`, `source="gpx"` segment (`201`).
- **BR-25** GPX export (`GET /api/scenarios/{scenario_id}/export?format=gpx[&day_id]`): produces GPX 1.1 (`creator="Itinera"`, metadata `<name>` = `"{trip.name} — {scenario.name}"`, UTC `<time>` from `now_fn`), one `<wpt>` per linked place in scope (6-decimal `lat`/`lon`, optional 1-decimal `<ele>`, `<sym>` mapping: `nature` -> `Scenic Area`, `history` -> `Historic Place`, `culture` -> `Museum`, `hut` -> `Shelter`, `camp` -> `Campground`, `lodging` -> `Lodging`, `water` -> `Drinking Water`, `transit_stop` -> `Transit`, and a `<desc>` including category, notes, and source URL when present), and one `<trk>` per non-transit segment with `>= 2` geometry points (`<name>` = `"Day {day.position} – segment {segment.position}"`, `<type>` = `mode`, optional `<desc>` containing segment `notes` when present; routed, manual-drawn, fallback, and GPX tracks all exported; transit skipped). `day_id` scopes to one day (`404` if not in scenario; `422` if passed with `md`/`html`).

### 3.7 Coverage, warnings, and comparison (Stretch — M4)

- **BR-26** Coverage and comparison consider **eligible places** only (`category` in `nature|history|culture`, `priority >= 1`). Priority keys are `"3"`, `"2"`, `"1"`.
- **BR-27** A place is **covered** by a scenario if it is a day's `stay_place_id`, a transit `from_place_id`/`to_place_id`, or within `500 m` (`0.5 km`) of any `trek` segment geometry. `road` and `transit` segments never cover by proximity.
- **BR-28** Scenario totals aggregate `trek_km`, `road_km`, `ascent_m`, `descent_m`, `trek_min`, `road_min`, `transit_min`, and `cost` (all segment costs + day `stay_cost`). Per-priority coverage returns `{covered, total, percent}` (`round(100 * c / t, 1)` or `0.0`); `missed_must_see` lists uncovered priority-3 eligible places as `{"place_id": int, "name": string}` ordered by `place_id`.
- **BR-29** Automatic warnings per scenario (`{"type", "day_id", "detail"}`):
  - `overload`: day `trek` `walk_min > max_daily_walk_min` or `ascent_m > max_daily_ascent_m` -> `detail: {"walk_min": int, "ascent_m": number}`.
  - `no_water`: day `trek_km > 8.0` and no `water` place (any priority) within `300 m` of that day's `trek` geometry -> `detail: {"trek_km": number}`.
  - `logistic_gap`: consecutive days N -> N+1 where end of day N (`stay_place_id` coords if set, else last geometry point of last segment) and start of day N+1 (first geometry point of first segment) both exist and are strictly `> 1.0 km` apart -> `detail: {"next_day_id": int, "distance_km": number}`.
  Deterministic order: per-day warnings in day order (`overload` before `no_water`), then `logistic_gap` in day order.
- **BR-30** `GET /api/trips/{trip_id}/compare?scenario_ids=...` accepts 2 or 3 distinct scenarios belonging to `{trip_id}` (`422` otherwise) and returns them in requested order as `CompareScenario`: `{"scenario_id", "name", "totals", "coverage", "missed_must_see", "warnings"}`.

### 3.8 Trip sheet export — Markdown and HTML (Stretch — M4)

- **BR-31** `GET /api/scenarios/{scenario_id}/export?format=md|html` exports a full English scenario trip sheet (`day_id` rejected with `422`). Both formats share identical structured content: trip/scenario metadata, totals, priority coverage, warnings, linked water points, and ordered day sections (optional ISO date from `start_date`, stay, and ordered segments including an estimate indicator for `source="fallback"`). Exact section layout is decided in `M4-02`.
- **BR-32** Rendered from Jinja2 templates (`summary.md.j2`, `summary.html.j2`) with `autoescape=True` for HTML, self-contained `@media print` CSS (preventing split day sections), and escaped dynamic text.

### 3.9 Trekking Radar — OSM Overpass (Stretch — M5)

- **BR-33** `GET /api/radar` accepts bounding box `south`, `west`, `north`, `east` and comma-separated `layers` (non-empty subset of `shelter`, `water`, `nature`, `trails`, `transit`, deduplicated). Rejects invalid bounds (`south >= north`, `west >= east`, or out-of-range lat/lng), unknown/empty layers, or bbox area `(north - south) * (east - west) > 0.25 deg²` with `422`.
- **BR-34** `OverpassClient` implements `RadarClient` (`Protocol`) sending `POST` form `data=<overpass-ql>` to ordered mirrors (`ITINERA_OVERPASS_URLS`, timeout `25 s` per mirror, configured `User-Agent`). Normalizes trekking POIs into `RadarItem` objects (`osm_id`, `name` with a readable fallback when unnamed, `layer`, `suggested_category`, `lat`, `lng`, `elevation_m`, `tags`), deduplicated and sorted by `osm_id` ascending. Raises `ExternalServiceError` (`502`) only when every mirror fails:

  | Layer | OSM tags queried | `suggested_category` |
  | :--- | :--- | :--- |
  | `shelter` | `tourism=alpine_hut`, `tourism=wilderness_hut`, `amenity=shelter`, `tourism=camp_site` | `hut` or `camp` |
  | `water` | `amenity=drinking_water`, `natural=spring` | `water` |
  | `nature` | `natural=peak`, `natural=saddle`, `tourism=viewpoint`, `waterway=waterfall` | `nature` |
  | `trails` | `information=guidepost`, `information=route_marker`, `highway=trailhead` | `nature` |
  | `transit` | `highway=bus_stop`, `railway=station`, `aerialway=station` | `transit_stop` |
- **BR-35** `radar_cache` SQLite table (added in `M5-01`) caches normalized responses keyed by bbox rounded to 3 decimals + sorted layers for **72 hours** measured against injectable `now_fn`. Responses return `{"cached": bool, "items": RadarItem[]}`; fresh cache hits bypass Overpass completely.

### 3.10 Math and statistics definitions (Pure domain)

- **BR-36** **Haversine distance:** `R = 6371.0088 km`, summed over consecutive geometry points.
- **BR-37** **Point-to-segment distance:** degenerate `A == B` -> Haversine; otherwise local equirectangular projection with `ref_lat = (A.lat + B.lat + P.lat) / 3`, `kx = 111.320 * cos(ref_lat)`, `ky = 110.574`, `t` clamped to `[0, 1]`. Polyline distance is the minimum over segments; threshold checks compare unrounded values.
- **BR-38** **Elevation gain/loss:** anchor algorithm with `3 m` threshold (`diff >= 3` adds to ascent and updates anchor; `diff <= -3` adds `-diff` to descent and updates anchor; `< 2` non-null elevations -> `0`).
- **BR-39** **Duration:**
  - `trek`: `60 * (distance_km / pace_kmh + ascent_m / ascent_mh + descent_m / descent_mh)` -> `0` if all zero, else `max(1, round(value))`.
  - `road`: if BRouter `properties.total-time > 0`, `round(total-time / 60)`; else `max(1, round(distance_km / 50 * 60))` when `distance_km > 0`, else `0` (`50 km/h` road fallback).
- **BR-40** **Ramer–Douglas–Peucker (`simplify_polyline`):** metric equirectangular projection with `5.0 m` tolerance, preserving endpoints and original elevations.
- **BR-41** **Polyline densification (`densify_polyline`):** for manual hand-drawn tracks (`75.0 m` step, `360` max points):
  - returns input unchanged when `< 2` points;
  - inserts evenly spaced intermediate points along segments longer than the effective step while preserving exact endpoints and every user vertex;
  - if total points at `75.0 m` would exceed `360`, scales the effective step proportionally so output length stays `<= 360`.
- **BR-42** **Rounding:** `distance_km` 2 decimals, `ascent_m`/`descent_m`/`elevation_m` 1 decimal, `lat`/`lng` 6 decimals, `percent` 1 decimal, `cost` 2 decimals, `duration_min` integer minutes.

---

## 4. Architecture

### 4.1 Principles

- **Backend:** Python 3.13 (`uv`), FastAPI, Pydantic v2, `httpx`, `defusedxml`, Jinja2, standard-library `sqlite3` with parameterized SQL (no ORM).
- **Frontend:** React + TypeScript 5.x (`strict`) + Vite; dual-engine map (`Google Maps JS API v3` when configured + `Leaflet` via `react-leaflet` fallback); plain `fetch` typed client; simple React state; minimal Vitest tests for API client and pure client helpers.
- **Layering:** `api/` (HTTP + schema validation) -> `services/` (use cases + transactions) -> `repositories/` (`Protocol` + SQLite) & `clients/` (`Protocol` + `httpx`) -> `domain/` (pure stdlib functions, zero I/O).
- **Contract first:** FastAPI emits OpenAPI; `backend/scripts/export_openapi.py` writes UTF-8 `backend/openapi.json`; `frontend/src/types/api.d.ts` is generated via `openapi-typescript` and verified in CI.

### 4.2 Repository structure

```text
itinera/
├── AGENTS.md
├── opencode.jsonc               # optional OpenCode permissions (coordinated with @lor3nz03)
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
│   │   ├── api/{health,config,trips,places,scenarios,days,segments,compare,export,radar}.py
│   │   ├── schemas/{trips,places,scenarios,days,segments,compare,radar}.py
│   │   ├── services/{trip,place,scenario,day,segment,compare,export,radar}_service.py
│   │   ├── repositories/{protocols,trips,places,scenarios,days,segments,radar_cache}.py
│   │   ├── domain/{geo,stats,simplify,gpx,location_parser,coverage,warnings,compare,export}.py
│   │   ├── clients/{protocols,brouter,elevation,geocoder,overpass}.py
│   │   ├── db/{connection.py, schema.sql}
│   │   └── templates/{summary.md.j2, summary.html.j2}
│   └── tests/{conftest.py, unit/, e2e/{app_factory.py,conftest.py,features/,steps/,pages/}}
└── frontend/
    ├── package.json · package-lock.json · tsconfig.json · vite.config.ts
    ├── eslint.config.js · .prettierrc · index.html
    └── src/{main.tsx, App.tsx, api/, components/, pages/, hooks/, i18n/, types/, styles.css}
```

*(Stretch modules `compare`, `export` MD/HTML, and `radar` / `overpass` / `radar_cache` are added only in M4 and M5.)*

### 4.3 Application factory and dependency injection

```python
def create_app(
    settings: Settings | None = None,
    routing_client: RoutingClient | None = None,
    elevation_client: ElevationClient | None = None,
    geocoder: Geocoder | None = None,
    radar_client: RadarClient | None = None,  # added in M5
    now_fn: Callable[[], datetime] | None = None,
) -> FastAPI: ...
```

- Opens `ITINERA_DB_PATH` (creating parent dirs), applies `schema.sql`, sets `PRAGMA foreign_keys = ON` on every connection and `PRAGMA journal_mode = WAL` at startup.
- Default clients bind `httpx`-backed `BRouterClient`, `OpenMeteoElevationClient`, `GeocoderClient`, and (in M5) `OverpassClient`.
- Serves built `frontend/dist` when `ITINERA_STATIC_DIR` exists; `/api/*` routes always take precedence.
- Tests inject deterministic fakes and a fixed UTC `now_fn`.

### 4.4 Configuration

All settings use `pydantic-settings` with `env_prefix="ITINERA_"`, `env_file=".env"`, and `extra="ignore"` so extra `.env` keys never break startup:

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `ITINERA_HOST` | `127.0.0.1` | Bind address (`0.0.0.0` in container) |
| `ITINERA_PORT` | `8000` | HTTP port |
| `ITINERA_DB_PATH` | `data/itinera.db` | SQLite file path |
| `ITINERA_STATIC_DIR` | `frontend/dist` | Built frontend directory |
| `ITINERA_GOOGLE_MAPS_API_KEY` | `""` | Optional Google Maps JS API key (empty -> Leaflet fallback) |
| `ITINERA_ROUTER_URL` | `https://brouter.de/brouter` | BRouter GeoJSON endpoint (timeout 10 s) |
| `ITINERA_ELEVATION_URL` | `https://api.open-meteo.com/v1/elevation` | Open-Meteo DEM elevation endpoint for manual tracks (chunk `<= 100` pts, timeout 10 s) |
| `ITINERA_GEOCODER_URL` | `https://photon.komoot.io/api/` | Primary geocoder (timeout 10 s) |
| `ITINERA_NOMINATIM_URL` | `https://nominatim.openstreetmap.org/search` | Fallback geocoder (timeout 10 s) |
| `ITINERA_OVERPASS_URLS` | OSM Overpass public mirrors (M5) | Comma-separated mirrors for optional Radar (POST `data=`, timeout 25 s) |
| `ITINERA_USER_AGENT` | `Itinera/1.0` | `User-Agent` header for external requests |

### 4.5 Error handling (`404` vs `422` rule)

Error JSON response shapes:
- Business / application errors (`400`, `404`, `422` domain, `502`): `{"detail": "<English message>"}`.
- FastAPI / Pydantic schema validation (`422`): `{"detail": [{"loc": [...], "msg": "...", "type": "..."}]}`.

**Crisp `404` vs `422` rule:**
- **`404 NotFoundError`** — missing primary resource ID in the URL path (`/api/trips/{trip_id}`, `/api/places/{place_id}`, `/api/scenarios/{scenario_id}`, `/api/days/{day_id}`, `/api/segments/{segment_id}`), or `day_id` on `GET /api/scenarios/{scenario_id}/export` that does not belong to `{scenario_id}`.
- **`422 DomainValidationError`** — any referenced ID supplied inside a request body or relational query parameter that does not exist or belongs to a different trip/parent (`stay_place_id`, `from_place_id`, `to_place_id`, `scenario_ids`, reorder `ids`), plus semantic violations (bad permutation, transit field on `trek`/`road`, invalid profile, bbox > `0.25 deg²`, etc.).

| Exception | HTTP status | Meaning |
| :--- | :---: | :--- |
| FastAPI / Pydantic validation | `422` | Invalid field, unknown field, invalid query/path type |
| `NotFoundError` | `404` | Missing URL-path resource ID (or out-of-scenario `day_id` on GPX export) |
| `LocationParseError` / `DomainValidationError` | `422` | Unparseable location, missing/cross-parent referenced ID in body/query, or semantic violation |
| `InvalidGpxError` | `400` | Malformed, DTD/entity, oversized (> 5 MiB), or empty GPX |
| `ExternalServiceError` | `502` | Both geocoders fail, or all Overpass mirrors fail |
| Unhandled exception | `500` | Unexpected server error (generic detail) |

### 4.6 OpenAPI contract workflow (cross-platform UTF-8)

- `backend/scripts/export_openapi.py` writes `backend/openapi.json` directly with `encoding="utf-8"` and `newline="\n"` (avoiding Windows PowerShell `>` UTF-16 BOM corruption):
  ```bash
  uv run python backend/scripts/export_openapi.py
  npm --prefix frontend run gen:api
  ```
- `test_openapi_snapshot.py` asserts parsed JSON equality between `backend/openapi.json` and `create_app().openapi()`.
- CI runs `npm --prefix frontend run gen:api` and fails on `git diff --exit-code -- frontend/src/types/api.d.ts`.

### 4.7 Tooling, Git conventions, and agentic workflow

- **Python (`pyproject.toml` + `uv.lock`):** Python `>=3.13,<3.14`; prod deps `fastapi`, `uvicorn`, `pydantic`, `pydantic-settings`, `httpx`, `defusedxml`, `jinja2`; dev deps `pytest`, `pytest-cov`, `pytest-mock`, `respx`, `playwright`, `pytest-bdd`, `ruff`, `mypy`, `commitizen`.
  - `ruff`: target `py313`, line length 100, rules `E, F, I, B, UP, N, SIM, C90, PT`.
  - `mypy`: `strict = true`, `mypy_path = "backend"`, Pydantic plugin.
  - `pytest`: `pythonpath = ["backend"]`, `testpaths = ["backend/tests/unit"]`, `--strict-markers --strict-config --cov=app --cov-report=term-missing --cov-fail-under=90` (E2E passes `--no-cov`).
  - `commitizen`: types `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`, `build`.
- **Frontend (`frontend/package.json` + `package-lock.json`):** `react`, `react-dom`, `leaflet`, `react-leaflet`; dev deps pinned single-major `typescript` 5.x, `vite`, `@vitejs/plugin-react`, `eslint`, `typescript-eslint`, `prettier`, `openapi-typescript`, `vitest`.
- **Hard quality & Clean Code/SOLID rules:** never disable lint/type rules (`# noqa`, `type: ignore`, `eslint-disable`, `@ts-ignore`, `any`), never skip tests or lower coverage. Follow single-responsibility (SRP) and dependency inversion via `Protocol` (DIP); extract named `UPPER_SNAKE_CASE` constants (no magic numbers), avoid boolean flag parameters, and omit noise comments.
- **Git & branch sync rule (`cz check` safety):**
  - Never commit to `main`; branch naming `type/<slug>` in kebab-case; Conventional Commits in every commit and PR title.
  - Because `ci.yml` enforces `cz check` on `origin/main..HEAD`, branches behind `main` **must update via rebase** (`git fetch && git rebase origin/main && git push --force-with-lease`) **before review** — never `Merge branch 'main' into ...`. Once review starts, address feedback with normal new commits (no destructive force push). PRs merge to `main` via Merge Commit after approval and resolved threads.
- **Agentic workflow (RPAC — `/agentify-project` layout):**
  - Lean `AGENTS.md` index links (never imports) to `.agents/docs/{onboarding.md, workflow.md, conventions.md}` using "read when..." triggers, plus `.agents/skills/<name>/SKILL.md` (English YAML frontmatter `name`/`description`, concise 15–30 line guides). Start with 6 core skills in `M0-01` (with `disable-model-invocation: true` on side-effect skills like `conventional-commit` and `pr-handover`) and refine/add skills during *Consolidate*.
  - Keep temporary RPAC working drafts in `.agents/plans/` (gitignored) and committed task plans in `docs/plans/NNN-task.md`. Run `/clear` between RPAC phases to stay in the context Smart Zone (~100K tokens), and run a fresh-eyes `/self-review` (diff + goal only) before opening PRs.
  - Human review and understanding of every AI-assisted output is mandatory before merge to `main`.
  - `opencode.jsonc` provides least-privilege permissions for OpenCode (denying `gh pr merge`, `gh pr review`, force push, push to `main`, `git reset --hard`, `rm -rf`).
  - **Doc-sync rule:** any PR that makes `docs/spec.md`, `docs/backlog.md`, `AGENTS.md`, skills, `README.md`, or `docs/report.md` obsolete updates it in the same PR.

---

## 5. Data model

Core schema (`backend/app/db/schema.sql`, initialized at startup; never commit `.db` files):

```sql
CREATE TABLE IF NOT EXISTS trips (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  area TEXT,
  center_lat REAL NOT NULL,
  center_lng REAL NOT NULL,
  zoom INTEGER NOT NULL DEFAULT 9,
  start_date TEXT,
  pace_kmh REAL NOT NULL DEFAULT 4.5,
  ascent_mh REAL NOT NULL DEFAULT 500,
  descent_mh REAL NOT NULL DEFAULT 1000,
  max_daily_walk_min INTEGER NOT NULL DEFAULT 360,
  max_daily_ascent_m INTEGER NOT NULL DEFAULT 1200,
  created_at TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS places (
  id INTEGER PRIMARY KEY,
  trip_id INTEGER NOT NULL REFERENCES trips(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  category TEXT NOT NULL CHECK (category IN
    ('nature','history','culture','hut','camp','lodging','water','transit_stop')),
  priority INTEGER NOT NULL DEFAULT 1 CHECK (priority BETWEEN 0 AND 3),
  lat REAL NOT NULL,
  lng REAL NOT NULL,
  elevation_m REAL,
  notes TEXT,
  source_url TEXT,
  created_at TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS scenarios (
  id INTEGER PRIMARY KEY,
  trip_id INTEGER NOT NULL REFERENCES trips(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  description TEXT,
  color TEXT NOT NULL DEFAULT '#2563eb',
  created_at TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS days (
  id INTEGER PRIMARY KEY,
  scenario_id INTEGER NOT NULL REFERENCES scenarios(id) ON DELETE CASCADE,
  position INTEGER NOT NULL,
  title TEXT,
  notes TEXT,
  stay_type TEXT CHECK (stay_type IN ('tent','hut','lodging','other')),
  stay_name TEXT,
  stay_place_id INTEGER REFERENCES places(id) ON DELETE SET NULL,
  stay_cost REAL,
  stay_status TEXT NOT NULL DEFAULT 'idea'
    CHECK (stay_status IN ('idea','booked','confirmed')),
  stay_url TEXT
);

CREATE TABLE IF NOT EXISTS segments (
  id INTEGER PRIMARY KEY,
  day_id INTEGER NOT NULL REFERENCES days(id) ON DELETE CASCADE,
  position INTEGER NOT NULL,
  mode TEXT NOT NULL CHECK (mode IN ('trek','road','transit')),
  source TEXT NOT NULL CHECK (source IN ('routed','fallback','gpx','manual')),
  waypoints_json TEXT NOT NULL DEFAULT '[]',
  geometry_json TEXT NOT NULL DEFAULT '[]',
  distance_km REAL NOT NULL DEFAULT 0,
  ascent_m REAL NOT NULL DEFAULT 0,
  descent_m REAL NOT NULL DEFAULT 0,
  duration_min INTEGER NOT NULL DEFAULT 0,
  cost REAL,
  notes TEXT,
  transit_line TEXT,
  transit_from TEXT,
  transit_to TEXT,
  departure_time TEXT,
  arrival_time TEXT,
  from_place_id INTEGER REFERENCES places(id) ON DELETE SET NULL,
  to_place_id INTEGER REFERENCES places(id) ON DELETE SET NULL
);

CREATE INDEX IF NOT EXISTS idx_places_trip ON places(trip_id);
CREATE INDEX IF NOT EXISTS idx_scenarios_trip ON scenarios(trip_id);
CREATE INDEX IF NOT EXISTS idx_days_scenario ON days(scenario_id, position);
CREATE INDEX IF NOT EXISTS idx_segments_day ON segments(day_id, position);
```

*Stretch extension (added in `M5-01` only when Trekking Radar is implemented):*
`radar_cache(cache_key TEXT PRIMARY KEY, payload_json TEXT NOT NULL, cached_at TEXT NOT NULL)`.

Storage note: `waypoints_json` stores `[[lat, lng], ...]`; `geometry_json` stores `[[lat, lng, elevation_or_null], ...]`; the API serializes them as `{lat, lng}` and `{lat, lng, elevation_m}` objects.

```mermaid
erDiagram
    TRIPS ||--o{ PLACES : contains
    TRIPS ||--o{ SCENARIOS : contains
    SCENARIOS ||--o{ DAYS : contains
    DAYS ||--o{ SEGMENTS : contains
    PLACES ||--o{ DAYS : "stay_place_id"
    PLACES ||--o{ SEGMENTS : "transit endpoint"
```

---

## 6. API contract

Base path `/api`. JSON request/response bodies except GPX multipart uploads and file downloads. Exact schemas are enforced by Pydantic and exported to `backend/openapi.json` -> `frontend/src/types/api.d.ts`.

### 6.1 Health, config, and trips

| Method | Path | Request / Query | Success | Errors |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | — | `200 {"status": "ok"}` | — |
| `GET` | `/api/config/maps` | — | `200 MapConfig` | — |
| `GET` | `/api/trips` | — | `200 Trip[]` | — |
| `POST` | `/api/trips` | `TripCreate` | `201 Trip` | `422` |
| `GET` | `/api/trips/{trip_id}` | — | `200 Trip` | `404`, `422` |
| `PATCH` | `/api/trips/{trip_id}` | `TripUpdate` | `200 Trip` | `404`, `422` |
| `DELETE` | `/api/trips/{trip_id}` | — | `204` | `404` |

### 6.2 Places, location parsing, and geocoding

| Method | Path | Request / Query | Success | Errors |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/trips/{trip_id}/places` | `category`, `min_priority` | `200 Place[]` | `404`, `422` |
| `POST` | `/api/trips/{trip_id}/places` | `PlaceCreate` | `201 PlaceCreated` | `404`, `422` |
| `PATCH` | `/api/places/{place_id}` | `PlaceUpdate` | `200 Place` | `404`, `422` |
| `DELETE` | `/api/places/{place_id}` | — | `204` | `404` |
| `POST` | `/api/parse-location` | `{"text": string}` | `200 {"lat","lng","name","source_url"}` | `422` |
| `GET` | `/api/geocode` | `q` | `200 {"results": [{"name","lat","lng"}]}` | `422`, `502` |
| `POST` | `/api/trips/{trip_id}/places/import-gpx` | multipart `file`, optional `category`, `priority` | `201 {"created": Place[]}` | `404`, `400`, `422` |

### 6.3 Scenarios and days

| Method | Path | Request / Query | Success | Errors |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/trips/{trip_id}/scenarios` | — | `200 ScenarioSummary[]` | `404` |
| `POST` | `/api/trips/{trip_id}/scenarios` | `ScenarioCreate` | `201 ScenarioSummary` | `404`, `422` |
| `GET` | `/api/scenarios/{scenario_id}` | — | `200 ScenarioDetail` | `404` |
| `PATCH` | `/api/scenarios/{scenario_id}` | `ScenarioUpdate` | `200 ScenarioSummary` | `404`, `422` |
| `DELETE` | `/api/scenarios/{scenario_id}` | — | `204` | `404` |
| `POST` | `/api/scenarios/{scenario_id}/duplicate` | optional `{"name"}` | `201 ScenarioDetail` | `404`, `422` |
| `POST` | `/api/scenarios/{scenario_id}/days` | `DayCreate` (default `{}`) | `201 Day` | `404`, `422` |
| `PUT` | `/api/scenarios/{scenario_id}/days/order` | `{"ids": int[]}` | `204` | `404`, `422` |
| `PATCH` | `/api/days/{day_id}` | `DayUpdate` | `200 Day` | `404`, `422` |
| `DELETE` | `/api/days/{day_id}` | — | `204` | `404` |

### 6.4 Segments

| Method | Path | Request / Query | Success | Errors |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/days/{day_id}/segments/route` | `RouteSegmentRequest` (`mode`, `profile` incl. `manual`, `waypoints`) | `201 Segment` | `404`, `422` |
| `POST` | `/api/days/{day_id}/segments/transit` | `TransitSegmentCreate` | `201 Segment` | `404`, `422` |
| `POST` | `/api/days/{day_id}/segments/import-gpx` | multipart `file` | `201 Segment` | `404`, `400`, `422` |
| `PUT` | `/api/days/{day_id}/segments/order` | `{"ids": int[]}` | `204` | `404`, `422` |
| `PATCH` | `/api/segments/{segment_id}` | `SegmentUpdate` | `200 Segment` | `404`, `422` |
| `DELETE` | `/api/segments/{segment_id}` | — | `204` | `404` |

### 6.5 Export, comparison, warnings, and radar

| Method | Path | Request / Query | Success | Errors | Scope |
| :--- | :--- | :--- | :--- | :--- | :---: |
| `GET` | `/api/scenarios/{scenario_id}/export` | `format=gpx\|md\|html`, optional `day_id` (`gpx` only) | `200` file download | `404`, `422` | `gpx` must (M3); `md`/`html` stretch (M4) |
| `GET` | `/api/scenarios/{scenario_id}/warnings` | — | `200 {"scenario_id", "warnings": Warning[]}` | `404` | stretch (M4) |
| `GET` | `/api/trips/{trip_id}/compare` | `scenario_ids` (2–3 IDs) | `200 {"scenarios": CompareScenario[]}` | `404`, `422` | stretch (M4) |
| `GET` | `/api/radar` | `south`, `west`, `north`, `east`, `layers` | `200 {"cached": bool, "items": RadarItem[]}` | `422`, `502` | stretch (M5) |

Export response media types & filenames:
- `gpx`: `application/gpx+xml; charset=utf-8` (`scenario-{id}.gpx` or `scenario-{id}-day-{position}.gpx`)
- `md`: `text/markdown; charset=utf-8` (`scenario-{id}.md`)
- `html`: `text/html; charset=utf-8` (`scenario-{id}.html`)

### 6.6 Canonical JSON shapes

| Shape | Fields |
| :--- | :--- |
| `MapConfig` | `{"default_provider": "google" \| "leaflet", "google_maps_api_key": string \| null}` |
| `Trip` | `{"id": int, "name": string, "area": string \| null, "center_lat": number, "center_lng": number, "zoom": int, "start_date": string \| null, "pace_kmh": number, "ascent_mh": number, "descent_mh": number, "max_daily_walk_min": int, "max_daily_ascent_m": number, "created_at": string}` |
| `Place` | `{"id": int, "trip_id": int, "name": string, "category": Category, "priority": 0\|1\|2\|3, "lat": number, "lng": number, "elevation_m": number \| null, "notes": string \| null, "source_url": string \| null, "created_at": string}` |
| `PlaceCreated` | All `Place` fields plus `"possible_duplicate_of": int \| null` |
| `Waypoint` | `{"lat": number, "lng": number}` |
| `GeometryPoint` | `{"lat": number, "lng": number, "elevation_m": number \| null}` |
| `Segment` | `{"id": int, "day_id": int, "position": int, "mode": "trek"\|"road"\|"transit", "source": "routed"\|"fallback"\|"gpx"\|"manual", "waypoints": Waypoint[], "geometry": GeometryPoint[], "distance_km": number, "ascent_m": number, "descent_m": number, "duration_min": int, "cost": number \| null, "notes": string \| null, "transit_line": string \| null, "transit_from": string \| null, "transit_to": string \| null, "departure_time": string \| null, "arrival_time": string \| null, "from_place_id": int \| null, "to_place_id": int \| null}` |
| `Day` | `{"id": int, "scenario_id": int, "position": int, "title": string \| null, "notes": string \| null, "stay_type": "tent"\|"hut"\|"lodging"\|"other"\|null, "stay_name": string \| null, "stay_place_id": int \| null, "stay_cost": number \| null, "stay_status": "idea"\|"booked"\|"confirmed", "stay_url": string \| null, "segments": Segment[]}` |
| `ScenarioSummary` | `{"id": int, "trip_id": int, "name": string, "description": string \| null, "color": string, "created_at": string}` |
| `ScenarioDetail` | All `ScenarioSummary` fields plus `"days": Day[]` (ordered by `position` asc) |
| `Warning` | `{"type": "overload"\|"no_water"\|"logistic_gap", "day_id": int, "detail": object}` *(per `BR-29`)* |
| `CompareScenario` | `{"scenario_id": int, "name": string, "totals": {"trek_km": number, "road_km": number, "ascent_m": number, "descent_m": number, "trek_min": int, "road_min": int, "transit_min": int, "cost": number}, "coverage": {"3": Bucket, "2": Bucket, "1": Bucket}, "missed_must_see": [{"place_id": int, "name": string}], "warnings": Warning[]}` where `Bucket = {"covered": int, "total": int, "percent": number}` |
| `RadarItem` | `{"osm_id": string, "name": string, "layer": "shelter"\|"water"\|"nature"\|"trails"\|"transit", "suggested_category": Category, "lat": number, "lng": number, "elevation_m": number \| null, "tags": dict[str, string]}` |

---

## 7. Architecture flow

```mermaid
flowchart LR
    UI["React UI + Dual-Engine MapView"] -->|"HTTP /api"| API["FastAPI routers: api/"]
    API --> SVC["Services: services/"]
    SVC --> DOM["Domain: pure functions"]
    SVC --> REPO["Repositories: repositories/"]
    SVC --> CLI["Clients: clients/"]
    REPO --> DB[("SQLite")]
    CLI --> BR["BRouter (routed)"]
    CLI --> DEM["DEM Elevation (manual tracks)"]
    CLI --> GEO["Photon / Nominatim"]
    CLI -.->|"M5 stretch"| OVP["OSM Overpass"]
```

Core user journey: **Create trip -> Add places -> Create scenario & days -> Add segments (routed, hand-drawn manual, transit, or GPX) -> Inspect elevation profile & export GPX -> (Stretch) Compare scenarios, export trip sheet, discover trekking POIs via Radar.**

---

## 8. Frontend

### 8.1 Stack and state

- React + TypeScript 5.x (`strict`) + Vite; plain CSS; `i18n/en.ts` holds all UI copy (`<html lang="en">`).
- Typed `fetch` client in `frontend/src/api/` built against generated `src/types/api.d.ts` (never hand-edited).
- Simple React state (`App.tsx` switches `TripListPage` / `TripPage`; no router or state library). Vite proxies `/api` to `http://127.0.0.1:8000` in dev; FastAPI serves `frontend/dist` in production.

### 8.2 Components

| Component | Scope | Responsibility |
| :--- | :---: | :--- |
| `TripListPage` | must | List, create (with walking defaults), open, and delete trips (with confirmation). |
| `TripPage` | must | Header, tabs (`Places`, `Itinerary`, plus stretch `Compare` / `Discover`), active trip/scenario state. |
| `MapView` | must | Dual-engine map adapter (`GoogleMapAdapter` + `LeafletMapAdapter`), base layers, CAI overlay, place markers, scenario polylines, waypoint/manual drawing clicks (and M5 radar pins). |
| `PlacesPanel` | must | Category/priority filters, place list, add via search/paste/map click/GPX import, duplicate warning, edit/delete. |
| `ItineraryPanel` | must | Scenario CRUD/duplication, ordered days with stays, per-day segment list with reorder/edit/delete and totals, GPX track import. |
| `SegmentBuilder` | must | Mode (`trek`/`road`), profile selector including **`Manual (draw on map)`**, map waypoint picking with preview, undo, cancel, calculate/save, fallback estimate badge. |
| `TransitForm` | must | Manual transit creation (line, stops, times, duration, cost, notes, linked places). |
| `ElevationProfile` | must | Collapsible SVG chart across `Segment` / `Day` / `Scenario` scopes with min/max elevation, distance, ascent/descent, and empty state. |
| `ExportMenu` | must/stretch | GPX downloads (scenario & day — M3 must); Markdown & HTML downloads (M4 stretch). |
| `ComparePanel` | stretch | Select 2–3 scenarios and display side-by-side totals, coverage, missed must-sees, and warnings. |
| `RadarPanel` | stretch | Select trekking OSM layers, scan current map bounds, preview discovered POIs, and promote items to trip places. |

### 8.3 Dual-engine map (`MapView`)

1. On load, the frontend fetches `GET /api/config/maps` and uses a pure provider-selection helper:
   - Selects `"google"` only when `default_provider === "google"`, `google_maps_api_key` is non-empty, the user has not manually switched to Leaflet, and Google Maps has not failed to load. Otherwise selects `"leaflet"`.
   - When `"google"`, **`GoogleMapAdapter`** dynamically loads Google Maps JS API v3 (`roadmap`, `terrain`, `satellite` layers, Street View Pegman, metric scale, Waymarked Trails CAI `overlayMapTypes`). On script load error it switches automatically to Leaflet. The user can still toggle Leaflet at any time.
   - When `"leaflet"`, **`LeafletMapAdapter`** runs with zero API keys using free base layers (Esri Light Gray default, Esri Light Gray no-labels, Esri Topo, Esri Relief, OpenTopoMap, Esri Satellite) and the toggleable **Hiking trails (CAI/OSM)** overlay (`https://tile.waymarkedtrails.org/hiking/{z}/{x}/{y}.png`, off by default).
2. Both adapters expose the exact same React props contract so all panels and E2E tests remain engine-agnostic.

### 8.4 Responsive layout and accessibility

- Breakpoints: `>= 1024 px` fixed left sidebar (~360 px) + map; `640–1023 px` narrower overlaid sidebar; `< 640 px` collapsible bottom sheet + map with zero horizontal overflow at `360 px` and `390 px` widths (`document.documentElement.scrollWidth <= window.innerWidth`).
- Every input has an associated `<label>`, every interactive control has a clear accessible name (no unlabeled icon buttons), decorative icons use `aria-hidden`, map markers expose place names, `:focus-visible` is visible, and dialogs close on `Escape`. Exact UI labels live in `frontend/src/i18n/en.ts` and are shared with Page Objects.

---

## 9. Testing strategy

### 9.1 Backend unit tests (`pytest`)

- **Coverage gate:** `>= 90%` on `backend/app` enforced by `uv run pytest` (`--cov=app --cov-fail-under=90`).
- **Structure & style:** mirrors `backend/app`; typed test signatures (`-> None`, `mocker: MockerFixture`); `# Arrange` / `# Act` / `# Assert`; `@pytest.mark.parametrize` on boundary values.
- **Hand-written critical boundary tests:** location parser (`M1-01`), domain math/densification/RDP (`M2-03`), GPX parse/build (`M3-01`), coverage/warnings/compare (`M4-01`), and radar bbox/cache TTL (`M5-01`) are written by hand (not AI-generated) and logged in the RPAC plan.
- **Google Maps config test:** unit test `GET /api/config/maps` with empty/blank key (`"leaflet"`, `null`) and configured key (`"google"`, key string).
- **Isolation:** temporary SQLite files under `tmp_path` (never `:memory:`, avoiding FastAPI worker-thread issues); fake `RoutingClient`, `ElevationClient`, `Geocoder`, `RadarClient`, and fixed `now_fn`; `respx` verifies real `httpx` clients (including Open-Meteo chunking `<= 100` pts and Overpass mirror fallback) with zero network; `mocker.spy`/`mocker.stub` verify fallback/retry/cache hits and skipped calls on invalid inputs (e.g., BRouter never called on `profile="manual"`); `test_openapi_snapshot.py` verifies `backend/openapi.json`.

### 9.2 Frontend checks (Vitest + static gates)

- Vitest (`vitest run`, `node` environment, colocated `*.test.ts`, mocked `fetch`) tests the typed API client (`frontend/src/api/`) and pure client helpers: URL/query building, error mapping, totals/elevation chart helpers, and the pure map provider-selection helper (covering absent key, set key, manual override, and Google load failure). No jsdom/RTL component tests, no map-adapter rendering tests, and no frontend coverage threshold.
- Full frontend gate in `lint-frontend`: `test`, `lint`, `format:check`, `typecheck`, `build`, and `gen:api` diff check.

### 9.3 End-to-end tests (`Playwright` + `pytest-bdd` + Page Object)

- Chromium driven via `pytest-bdd` (`features/*.feature`, `steps/`, `pages/`).
- `app_factory.py` boots the real FastAPI app on a free localhost port with temporary SQLite, fixed `now_fn`, **no Google Maps key** by default (forcing deterministic `LeafletMapAdapter`), and fake `RoutingClient` / `ElevationClient` / `Geocoder` (/ `RadarClient`).
- `page.route` intercepts external map tiles with a 1×1 transparent PNG and aborts any other external request.
- **Google Maps failover E2E (`M1-04`):** one deterministic scenario boots `app_factory` with fake `ITINERA_GOOGLE_MAPS_API_KEY="test-key"` while `page.route` aborts `maps.googleapis.com` requests, verifying automatic fallback to `LeafletMapAdapter` with zero network errors or unhandled exceptions.
- Locator hierarchy: `get_by_role` -> `get_by_label` -> `get_by_text` -> `get_by_test_id` (4th fallback for dynamic rows/markers); zero `sleep`, zero CSS/XPath selectors.
- Page Object rule: each Page Object knows only its own page — action methods return `None`, while assertions (`expect(...)`) live in steps/tests, never inside Page Objects.
- **Flows:**
  1. `flow-1` *(must, reduced `@smoke`)*: Trip & places (search, paste coords, 50 m duplicate warning, filter) + deterministic Google Maps -> Leaflet failover scenario.
  2. `flow-2` *(must)*: Itinerary (scenario, days + stay, routed trek, **hand-drawn manual trek**, manual transit, totals).
  3. `flow-3` *(must)*: GPX import (waypoints + track), elevation profile chart, GPX download.
  4. `flow-4` *(stretch — M4)*: Compare 2 scenarios (coverage, totals, warnings) + Markdown/HTML downloads.
  5. `flow-5` *(stretch — M5)*: Trekking Radar scan (fake Overpass) + promote POI to trip place.
  6. `flow-6` *(must, `@smoke`)*: Mobile viewport `390×844` basic flow with explicit DOM overflow assertion (`document.documentElement.scrollWidth <= window.innerWidth`).

---

## 10. CI/CD, delivery, and local deployment

### 10.1 GitHub Actions (`ci.yml`)

Triggers on every PR to `main` and every push to `main` with **no `paths`/`paths-ignore` filters**, no optional/skipped required jobs, `fail-fast: false` on matrices, and `cancel-in-progress: ${{ github.event_name == 'pull_request' }}`.

| Job | Runner(s) | Checks |
| :--- | :--- | :--- |
| `commits` | `ubuntu-latest` | `uv sync --locked`; `uv run cz check` on PR range (`origin/main..HEAD`) or last commit on `main` |
| `lint-backend` | `ubuntu-latest` | `uv sync --locked`; `ruff check .`; `ruff format --check .`; `mypy backend` |
| `lint-frontend` | `ubuntu-latest` | Node 22; `npm ci`; `test` (Vitest); `lint`; `format:check`; `typecheck`; `build`; `gen:api` + `git diff --exit-code -- frontend/src/types/api.d.ts` |
| `unit` | `ubuntu-latest`, `ubuntu-24.04-arm`, `macos-latest`, `windows-latest` | Python 3.13; `uv sync --locked`; `uv run pytest` (`--cov-fail-under=90`) |
| `e2e` | `ubuntu-latest` (full), `macos-latest` & `windows-latest` (`-m smoke`) | `uv sync --locked`; frontend build; Playwright Chromium (`--with-deps` on Ubuntu); `uv run pytest backend/tests/e2e --no-cov --tracing retain-on-failure`; upload `test-results/` on failure (`actions/upload-artifact`) |
| `docker-build` | `ubuntu-latest` | `docker build -t itinera:ci .` |

Third-party GitHub Actions in all workflows are pinned to full 40-char commit SHAs (with `# vX.Y.Z` version comments).

**Exact 11 required status checks on `main`:**
`commits`, `lint-backend`, `lint-frontend`, `unit (ubuntu-latest)`, `unit (ubuntu-24.04-arm)`, `unit (macos-latest)`, `unit (windows-latest)`, `e2e (ubuntu-latest)`, `e2e (macos-latest)`, `e2e (windows-latest)`, `docker-build`.

Branch protection on `main` also enforces: Require PR, >= 1 approval, Require conversation resolution, no force push / deletion, and `Do not allow bypassing the above settings`.

### 10.2 Delivery workflows & Docker

- **`Dockerfile` (multi-stage):** Node 22 Alpine builds `frontend/dist`; `python:3.13-slim` installs `uv`, runs `uv sync --frozen --no-dev`, copies backend + `dist`, creates non-root user `app` + `/data` volume, exposes `8000`, `HEALTHCHECK` against `/api/health`, sets container env defaults (`ITINERA_HOST=0.0.0.0`, `ITINERA_PORT=8000`, `ITINERA_DB_PATH=/data/itinera.db`, `ITINERA_STATIC_DIR=/app/frontend/dist`), and runs `uvicorn app.main:create_app --factory --host 0.0.0.0 --port 8000 --app-dir backend`.
- **`.dockerignore` & `.env.example`:** `.dockerignore` excludes `.git`, `.venv`, caches, `.coverage`, `node_modules`, `frontend/dist`, `data`, `*.db`, `.env`. Commit `.env.example` with placeholder keys (e.g. `ITINERA_GOOGLE_MAPS_API_KEY=`) while keeping `.env` in both `.gitignore` and `.dockerignore`.
- **`compose.yaml`:** single service `app`, `restart: unless-stopped`, port `8000:8000`, volume `itinera-data:/data`, passes container env defaults and optional `ITINERA_GOOGLE_MAPS_API_KEY=${ITINERA_GOOGLE_MAPS_API_KEY:-}` from `.env` (no inline secrets).
- **`docker.yml`:** on `main` push and `v*` tags, builds and pushes multi-arch (`linux/amd64`, `linux/arm64`) public image to `ghcr.io/<owner>/itinera` using SHA-pinned `docker/*` actions and `docker/metadata-action` (`org.opencontainers.image.source` OCI label linking package to repo). Tags: `latest` + commit SHA on `main`; `vX.Y.Z` + `latest` on `v*.*.*` tags. Package visibility on `ghcr.io` must be **public** with verified `linux/amd64` and `linux/arm64` manifest entries (`M6-04`).
- **`release.yml`:** on `v*.*.*` tags, creates a GitHub Release with generated notes from Conventional Commits.

### 10.3 Cross-platform & local commands

Use `pathlib` and explicit `encoding="utf-8"` everywhere; no POSIX-only shell dependencies.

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

---

## 11. Out of scope and future work

Explicitly excluded from v1.0 (any addition requires an explicit spec update):

- **Non-trekking Radar layers & Wikipedia radar** (optional Radar M5 covers trekking OSM layers only).
- **Google Routes / Places paid APIs** (only Google Maps JavaScript API v3 map display with optional free-tier key is included).
- **Extra prototype features:** KML/KMZ import, travel-only mode, Plan B segments, global undo/redo, inbox notes, JSON backup/import, reverse geocoding, seed demo data, authentication/accounts/LAN pairing, database settings UI.
- **Multi-language UI** (English only in v1.0; strings isolated in `i18n/en.ts` for future extension).
- **Hosted deployment, PostgreSQL, and schema migration frameworks** (single-user local SQLite initialized from `schema.sql`).
