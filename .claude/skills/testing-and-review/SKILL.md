---
name: testing-and-review
description: Use when writing tests, running validation, or reviewing the repository before a commit or release.
---

# Testing, validation, and repository review

## Tests
- Vitest; table-driven unit tests for parser/owners/dates/dedupe; integration tests drive the CLI against a temp SQLite DB and `tests/fixtures/notes/` (30+ synthetic notes).
- Cover every edge case in `docs/SDD.md` §9. Fixtures are synthetic only.
- Coverage target 85% on `src/core` and `src/db`.

## Validation gate (all must pass)
```
npm run lint
npm run typecheck
npm run format:check
npm test
npm run build
```
Report failures with output; do not claim success otherwise.

## Review checklist
- Security: parameterised SQL, no secrets, no-send guard test passes, file size caps, `npm audit --omit=dev`.
- Maintainability: layering rules in `CLAUDE.md` respected; no business logic in CLI.
- Completeness: every SDD requirement (FR1–FR6) has a test; `PLAN.md` checkboxes accurate.
- Consistency: SDD, CLAUDE.md, README and skills match the code.
- GitHub readiness: README, LICENSE, CI green, templates present, `.gitignore` covers `.env`, tokens, `dist/`, `.actiontrack/`.
