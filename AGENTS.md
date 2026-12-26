# Itinera — Agent Index

Itinera is a single-user web app for planning multi-day trekking and multimodal trips on an interactive map (FastAPI + SQLite + React/TypeScript + dual-engine Google Maps/Leaflet).

**Sources of truth:** [docs/spec.md](docs/spec.md) (v2.1 — behavior, contracts, quality rules) and [docs/backlog.md](docs/backlog.md) (v2.1 — milestones, ownership, DoD).

## Documentation index

Read only the document triggered by your current task (do not load everything upfront):

- [.agents/docs/onboarding.md](.agents/docs/onboarding.md) — **Read when** setting up the environment, looking up the §4.2 repo layout, layer boundaries, `ITINERA_*` configuration, §10.3 cross-platform commands (including `export_openapi.py` and `gen:api`), or CI jobs/checks (§10.1).
- [.agents/docs/workflow.md](.agents/docs/workflow.md) — **Read when** planning/executing a task (RPAC, `.agents/plans/` vs `docs/plans/NNN-task.md`), managing context (`/clear`), running `/self-review`, syncing branches (rebase-before-review for `cz check`), opening PRs, updating specs/docs, or checking agent boundaries.
- [.agents/docs/conventions.md](.agents/docs/conventions.md) — **Read when** writing or reviewing backend Python, frontend TypeScript/React, or tests (Clean Code/SOLID, lint/type/coverage bans, `404` vs `422`, accessibility, dual-engine `MapView`, testing rules, and §11 explicit exclusions).

## Skills

| Skill | Invoke | Use when |
| :--- | :---: | :--- |
| [add-endpoint](.agents/skills/add-endpoint/SKILL.md) | auto / user | Adding or modifying a FastAPI endpoint end-to-end |
| [add-domain-function](.agents/skills/add-domain-function/SKILL.md) | auto / user | Adding pure zero-I/O math/parsing/rules under `backend/app/domain/` |
| [update-openapi-contract](.agents/skills/update-openapi-contract/SKILL.md) | auto / user | Regenerating `backend/openapi.json` and `frontend/src/types/api.d.ts` |
| [write-bdd-scenario](.agents/skills/write-bdd-scenario/SKILL.md) | auto / user | Writing Playwright + `pytest-bdd` + Page Object E2E scenarios |
| [conventional-commit](.agents/skills/conventional-commit/SKILL.md) | user only | Staging and creating a Conventional Commit on a feature branch |
| [pr-handover](.agents/skills/pr-handover/SKILL.md) | user only | Running pre-PR verification and drafting the PR handover |

Skills with `disable-model-invocation: true` (`conventional-commit`, `pr-handover`) must only be run when explicitly triggered by a human.

## Non-negotiable guardrails

- **English only** in code, identifiers, UI copy (`i18n/en.ts`), docs, commits, issues, and PRs.
- **Git safety:** Never commit or push directly to `main`, never force-push after review begins, never run `gh pr merge` or `gh pr review`, `git reset --hard`, or `rm -rf`.
- **Quality gates:** Never add `# noqa`, `type: ignore`, `eslint-disable`, `@ts-ignore`, `@ts-expect-error`, `any`, or `pragma: no cover`; never skip tests or lower the `>= 90%` backend coverage gate.
- **Human review:** No AI-assisted code, test, or doc change reaches `main` without human reading, understanding, and verification against `docs/spec.md`.
- **Scope:** Do not implement anything listed in `docs/spec.md` §11 (*Out of scope and future work*).
