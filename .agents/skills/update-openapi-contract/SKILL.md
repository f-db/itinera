---
name: update-openapi-contract
description: Regenerate backend/openapi.json and frontend/src/types/api.d.ts safely across Windows, macOS, and Linux.
---

# Update OpenAPI Contract

Run this whenever backend routes, query parameters, status codes, or Pydantic schemas change:

1. **Export OpenAPI (UTF-8 LF):**
   `uv run python backend/scripts/export_openapi.py`
   Never use shell redirection (`>`), which produces UTF-16 BOM files on Windows PowerShell.
2. **Regenerate TypeScript types:**
   `npm --prefix frontend run gen:api`
   Never hand-edit `frontend/src/types/api.d.ts`.
3. **Verify backend snapshot:**
   `uv run pytest backend/tests/unit/test_openapi_snapshot.py`
4. **Verify frontend compatibility:**
   `npm --prefix frontend run typecheck && npm --prefix frontend run lint && npm --prefix frontend run test && npm --prefix frontend run build`
5. **Confirm clean contract diff:**
   Run `git diff -- backend/openapi.json frontend/src/types/api.d.ts` to verify only expected changes appear, then commit both generated files in the same PR.
6. **After rebasing on `main`:** Re-run steps 1–2 if `main` changed any API schema before pushing.
