# ActionTrack — Implementation Plan

Legend: `[ ]` todo, `[x]` done. Update as work progresses. Design reference: `docs/SDD.md`.

## Phase 0 — Repository scaffolding (docs only)
- [x] `docs/SDD.md`
- [x] `CLAUDE.md`
- [x] `PLAN.md`
- [x] `.claude/skills/*` (6 skills)
- [x] README, LICENSE, `.gitignore`
- [x] GitHub Actions CI workflow, issue templates, PR template
- [ ] `git init`, first commit, push to GitHub

## Phase 1 — Project setup (depends on Phase 0)
- [ ] `package.json` (bin, scripts, engines >= 20), `tsconfig.json` (strict, ESM)
- [ ] ESLint flat config, Prettier config
- [ ] Vitest config with coverage
- [ ] Source folder skeleton per SDD §3
- [ ] Verify CI scripts run green on an empty skeleton

## Phase 2 — Parser, owners, dates, dedupe (pure core)
- [ ] Note metadata extraction (title, date, front matter)
- [ ] Action-item detection rules (SDD §6)
- [ ] Owner extraction + roster resolution
- [ ] Due-date parsing with injectable clock
- [ ] Fingerprinting and normalisation
- [ ] 30+ synthetic fixture notes and expected outputs
- [ ] Unit tests for all rules and edge cases (SDD §9)

## Phase 3 — Persistence (depends on Phase 2)
- [ ] DB open + migration runner
- [ ] Repositories: meetings, action items, followups
- [ ] Idempotent upsert via fingerprint; update-in-place logic
- [ ] Integration tests on temp DB

## Phase 4 — CLI commands (depends on Phase 3)
- [ ] CLI entry and global options, exit codes
- [ ] `ingest` (file/dir, `--dry-run`, partial-failure handling)
- [ ] `list` with filters, table and `--json` output
- [ ] `done` (+ `--undo`)
- [ ] End-to-end tests over all fixtures

## Phase 5 — Gmail drafts (depends on Phase 4)
- [ ] `GmailDraftClient` interface (createDraft only) + fake
- [ ] OAuth flow and token storage (0600, outside repo)
- [ ] Draft body/subject builder with header-injection guard
- [ ] `followup` command incl. `--dry-run`, grouping, no-duplicate drafts
- [ ] No-send guard test (greps `src/`)

## Phase 6 — Hardening and release
- [ ] Coverage >= 85% on `src/core`, `src/db`
- [ ] lint, typecheck, format:check, test, build all green in CI
- [ ] Security review (SDD §11), `npm audit`
- [ ] README usage section verified against real CLI
- [ ] SDD, CLAUDE.md, skills reconciled with implementation
- [ ] Tag v0.1.0

## Progress log
- 2026-12-01: Phase 0 scaffolding created (no implementation code).
