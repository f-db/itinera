---
name: add-domain-function
description: Add pure zero-I/O domain logic under backend/app/domain/ following Itinera math, style, and boundary-test rules.
---

# Add Domain Function

Use this skill for calculations, parsing, validation, or transformations in `backend/app/domain/`:

1. **Read the spec:** Confirm exact formulas, rounding (`BR-42`), and thresholds in `docs/spec.md` §3.
2. **Stay pure:** Import only the Python standard library — no network, filesystem, SQLite, environment, or clock calls. Pass timestamps or parameters explicitly.
3. **Keep signatures clean:** Add full type annotations, extract named `UPPER_SNAKE_CASE` constants for every threshold/unit (no magic numbers), and avoid boolean flag parameters.
4. **Single responsibility:** Split distinct steps into small, focused helpers with concise docstrings only when behavior is non-obvious.
5. **Boundary tests:** Critical pure-logic boundaries (location parser, domain math/densification/RDP, GPX parse/build, coverage/warnings/compare, radar bbox/cache) **must be hand-written** (not AI-generated) and logged in `docs/plans/NNN-task.md`.
6. **Verify test style:** Ensure tests use `# Arrange` / `# Act` / `# Assert`, `@pytest.mark.parametrize`, typed `-> None` signatures, and zero I/O.
7. **Run checks:**
   - `uv run ruff check . && uv run ruff format --check . && uv run mypy backend`
   - `uv run pytest` (no `# noqa`, `type: ignore`, or `pragma: no cover`).
