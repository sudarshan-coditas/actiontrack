# CLAUDE.md — ActionTrack

ActionTrack is a TypeScript/Node.js CLI that extracts action items from Markdown meeting notes, stores them in SQLite, and creates Gmail **drafts** for follow-ups. The source of truth is `docs/SDD.md`; the work plan is `PLAN.md`.

## Current state
Docs and scaffolding only. Implementation proceeds phase by phase per `PLAN.md`. Do not implement beyond the current phase unless asked.

## Commands (once implemented)
- `npm run build` — compile to `dist/`
- `npm run lint` / `npm run format:check` / `npm run typecheck`
- `npm test` — Vitest; `npm run test:coverage`
- `npm run dev -- <command>` — run CLI from source

## Architecture rules
- Layering: `cli` -> `core/service` -> `core/*`, `db`, `integrations`. CLI files only parse args and print; no business logic.
- `core/parser`, `owners`, `dates`, `dedupe` are pure: no I/O, no `Date.now()` (inject a clock).
- Only `src/db/` imports `better-sqlite3`. Only `src/integrations/gmail/` imports `googleapis`.
- Gmail access goes through an interface that exposes `createDraft` only.

## Hard constraints
- NEVER send email. Never call or reference `messages.send` / `drafts.send`. Do not add a send method, flag, or env switch.
- No network or LLM calls during `ingest`.
- Never commit credentials, tokens, `.env`, or real meeting notes. Fixtures must be synthetic.
- SQL is parameterised; never string-concatenate user text into SQL.
- Never silently drop or guess data: ambiguous owners and bad dates are stored with a status and surfaced.
- Do not overwrite existing files without reading them first.

## Coding standards
- TypeScript `strict`, ESM, Node >= 20. No `any` without a justifying comment.
- Small pure functions, explicit return types on exports, typed errors in `src/util/errors.ts`.
- Match surrounding style; keep comments sparse and explain *why*.
- Table-driven Vitest tests; every parser/date/owner rule gets a case. Fixtures live in `tests/fixtures/notes/`.
- Conventional commits (`feat:`, `fix:`, `docs:`, `test:`, `chore:`).

## Workflow
1. Read `docs/SDD.md` and the relevant `.claude/skills/*/SKILL.md` before touching an area.
2. Update `PLAN.md` checkboxes as tasks complete.
3. Before finishing: lint, typecheck, test, build, format check all pass.
4. If implementation diverges from the SDD or skills, update them in the same change.

## Skills (`.claude/skills/`)
- `meeting-notes-parsing` — Markdown parsing and action-item extraction
- `owner-and-due-dates` — owner resolution and date handling
- `sqlite-persistence` — schema, migrations, duplicate detection
- `cli-development` — Commander command conventions
- `gmail-draft-safety` — draft-only Gmail integration
- `testing-and-review` — tests, validation, repo review
