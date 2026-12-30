---
name: add-endpoint
description: Add or modify a layered FastAPI endpoint in Itinera with strict Pydantic schemas, tests, and OpenAPI sync.
---

# Add Endpoint

Follow `docs/spec.md` §4–§6 and `.agents/docs/conventions.md` in layer order:

1. **Read the spec:** Check the route table (§6), canonical JSON shape (§6.6), and owning `BR-*` rules.
2. **Schema (`backend/app/schemas/`):** Define strict Pydantic v2 models (`extra="forbid"`); PATCH models distinguish omitted vs explicit `null`.
3. **Repository (`backend/app/repositories/`):** Extend the `Protocol` and SQLite implementation with parameterized SQL only; keep `PRAGMA foreign_keys = ON` and transactional `position` renumbering (`BR-3`).
4. **Service (`backend/app/services/`):** Enforce business rules using pure `domain/` helpers and injected `Protocol` clients/`now_fn`. Apply the §4.5 rule: missing path ID -> `404 NotFoundError`; invalid/cross-parent body or query ID -> `422 DomainValidationError`.
5. **Router (`backend/app/api/`):** Keep the handler thin — validate, delegate to the service, and return the canonical schema and status code (`200`/`201`/`204`).
6. **Tests (`backend/tests/unit/`):** Write typed AAA tests (`-> None`) using `tmp_path` SQLite (never `:memory:`), `@pytest.mark.parametrize`, and `respx`/fakes/spies for external calls. Cover `404`, `422`, and edge cases.
7. **Contract sync:** Run the `update-openapi-contract` skill whenever routes or schemas change.
8. **Verify:** Run:
   - `uv run ruff check . && uv run ruff format --check . && uv run mypy backend`
   - `uv run pytest` (coverage must remain `>= 90%`, no `# noqa`, `type: ignore`, or skipped tests).
