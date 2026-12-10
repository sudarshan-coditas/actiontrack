# ActionTrack — Software Design Document (SDD)

Status: Draft v0.1 (design only — no implementation yet)

## 1. Purpose and scope

ActionTrack is a local CLI that turns Markdown meeting notes into a persistent, queryable list of action items, and can draft (never send) follow-up emails in Gmail.

In scope: `ingest`, `list`, `done`, `followup` commands; duplicate detection; owner and due-date handling; malformed-note tolerance; SQLite persistence; Gmail draft creation.

Out of scope: sending email (forbidden), a web UI, multi-user sync, non-Markdown note formats, calendar integration.

## 2. Requirements

### Functional
- FR1 `ingest <path>`: parse one file or a directory of `.md` notes, extract action items, persist new ones, report counts (new / duplicate / needs-review / skipped).
- FR2 `list`: show items, filterable by status, owner, due window, meeting; output as table or JSON.
- FR3 `done <id>`: mark an item complete (idempotent); `--undo` reopens it.
- FR4 `followup`: group open items by owner and create one Gmail **draft** per owner. `--dry-run` prints the draft instead of calling Gmail.
- FR5 Re-ingesting the same notes must not create duplicates.
- FR6 Ambiguous owners, missing dates and malformed notes must never crash the run or silently drop data.

### Non-functional
- NFR1 Deterministic parsing: no network or LLM calls during ingest.
- NFR2 Local-first: data lives in one SQLite file.
- NFR3 Safety: the program can never send an email (see §10).
- NFR4 Node.js >= 20, TypeScript strict mode, ESM.

## 3. Architecture

```
src/
  cli/          Commander wiring only; no business logic
    index.ts
    commands/{ingest,list,done,followup}.ts
  core/
    parser/     Markdown -> ParsedNote (pure functions)
    owners/     owner resolution
    dates/      due-date parsing
    dedupe/     fingerprinting
    service/    use-cases orchestrating parser + repo
  db/           SQLite connection, migrations, repositories
  integrations/gmail/  draft-only Gmail client behind an interface
  util/         logger, errors, clock
tests/          unit/, integration/, fixtures/notes/
```

Layering rules: `cli` -> `core/service` -> (`core/*`, `db`, `integrations`). `core/parser`, `owners`, `dates`, `dedupe` are pure (no I/O, injectable clock). Only `db/` touches SQLite; only `integrations/gmail` touches the Google API.

Data flow for `ingest`: read file -> `parseNote` -> per item: `resolveOwner`, `parseDueDate`, `fingerprint` -> repository upsert-if-absent -> summary.

## 4. Data model (SQLite)

```sql
CREATE TABLE meetings (
  id INTEGER PRIMARY KEY,
  source_path TEXT NOT NULL UNIQUE,
  title TEXT,
  meeting_date TEXT,          -- ISO yyyy-mm-dd, nullable
  content_hash TEXT NOT NULL,
  ingested_at TEXT NOT NULL
);
CREATE TABLE action_items (
  id INTEGER PRIMARY KEY,
  meeting_id INTEGER NOT NULL REFERENCES meetings(id),
  description TEXT NOT NULL,
  owner_raw TEXT,             -- text as written
  owner_name TEXT,            -- resolved, nullable
  owner_email TEXT,           -- resolved, nullable
  owner_status TEXT NOT NULL CHECK (owner_status IN ('resolved','ambiguous','unassigned')),
  due_date TEXT,              -- ISO date, nullable
  due_raw TEXT,
  due_status TEXT NOT NULL CHECK (due_status IN ('set','missing','unparseable')),
  status TEXT NOT NULL DEFAULT 'open' CHECK (status IN ('open','done')),
  fingerprint TEXT NOT NULL UNIQUE,
  source_line INTEGER,
  created_at TEXT NOT NULL,
  completed_at TEXT
);
CREATE TABLE followups (
  id INTEGER PRIMARY KEY,
  owner_key TEXT NOT NULL,
  gmail_draft_id TEXT,
  created_at TEXT NOT NULL
);
CREATE TABLE followup_items (
  followup_id INTEGER REFERENCES followups(id),
  item_id INTEGER REFERENCES action_items(id),
  PRIMARY KEY (followup_id, item_id)
);
CREATE TABLE schema_migrations (version INTEGER PRIMARY KEY, applied_at TEXT NOT NULL);
```

Default DB path: `./.actiontrack/actiontrack.db`, override with `--db` or `ACTIONTRACK_DB`. Migrations are forward-only, numbered SQL, applied on open inside a transaction.

## 5. CLI commands

Global options: `--db <path>`, `--json`, `--verbose`. Exit codes: 0 success, 1 runtime error, 2 usage error, 3 partial success (some files malformed).

| Command | Synopsis | Notes |
|---|---|---|
| ingest | `actiontrack ingest <path...> [--dry-run] [--roster <file>]` | recursive for dirs, `*.md` only |
| list | `actiontrack list [--status open\|done\|all] [--owner <name>] [--overdue] [--due-before <date>] [--needs-review] [--meeting <id>]` | default: open items, sorted by due date then id |
| done | `actiontrack done <id...> [--undo]` | unknown id -> error naming the id, others still processed |
| followup | `actiontrack followup [--owner <name>] [--dry-run] [--include-unassigned]` | creates drafts only |

## 6. Parsing rules

Input is CommonMark Markdown. An action item is recognised when any of these holds (checked in order, first match wins per line):

1. A task-list line under any heading: `- [ ] ...` (open) or `- [x] ...` (already done -> stored as `done`).
2. A list item (or paragraph) starting with `Action:`, `AI:`, `TODO:`, `Action item:` (case-insensitive).
3. Any list item under a heading matching `/action items?|next steps|follow[- ]?ups?|to-?dos?/i`.

Owner extraction from the item text, in priority order: `@Name`, leading `Name:`/`Name -`, `(Name)` suffix, `Owner: Name`, `Name to <verb>` / `Name will <verb>`.
Due-date extraction: `due <date>`, `by <date>`, `(<date>)`, `Due: <date>`, `before <date>`.
Description = item text with owner and due markers removed, whitespace collapsed, trimmed. Empty description -> item skipped and reported as malformed.

Meeting metadata: title from first `# H1` (fallback filename); date from front matter `date:`, then a `Date:` line, then `yyyy-mm-dd` in filename; else null.

Nested sub-bullets are appended to the parent description only if they are not themselves action items.

## 7. Owner resolution and due dates

Owners:
- Optional roster file (`roster.json`: `[{ "name", "email", "aliases": [] }]`).
- Match is case-insensitive on full name, alias, or email. A unique match -> `resolved`.
- First-name-only matching multiple roster entries, or multiple owners listed (`Alice/Bob`, `Alice and Bob`) -> `ambiguous`; `owner_raw` preserved, never guessed.
- No owner text -> `unassigned`.
- Without a roster, a clean single name is `resolved` with a name but no email; follow-up drafts cannot be addressed and are flagged.

Dates (all relative to the meeting date, falling back to today via an injectable clock):
- Supported: ISO `2026-03-14`, `14 Mar 2026`, `March 14`, `3/14`, weekday names (`Friday` = next occurrence after meeting date), `tomorrow`, `next week` (Monday after), `end of week` (Friday), `EOD`, `end of month`.
- Year-less dates resolve to the first occurrence on/after the meeting date.
- `TBD`, `ASAP`, empty -> `due_status=missing` with raw text kept. Anything unrecognised -> `unparseable`, raw kept, flagged for review. Impossible dates (`2026-02-30`) -> `unparseable`.
- Ambiguous numeric formats (`03/04/2026`) are read as `MM/DD/YYYY` by default; `--date-format dmy` switches. Documented, never silent.

## 8. Duplicate detection

`fingerprint = sha256(normalize(description) + '|' + normalize(owner_key) + '|' + meeting source_path)`.
Normalisation: lowercase, strip punctuation and markdown, collapse whitespace. Due date is excluded so an edited deadline updates the existing row rather than creating a duplicate. Re-ingesting an unchanged file is short-circuited by `content_hash`. Within a single note the same item twice yields one row. Cross-meeting near-duplicates are reported as warnings only (same normalised description + owner in a different meeting), not merged.

If a re-ingested item's due date or owner changed, update it in place (unless status is `done`) and count it as `updated`.

## 9. Edge cases (must have fixtures and tests)

Empty file; file with no action items; BOM and CRLF; non-UTF-8 bytes; front matter malformed; unclosed code fences (action-like text inside code blocks is ignored); very long lines; unicode names; duplicate items in one file; same item in two files; checked items `- [x]`; owner is a team (`Team`, `Everyone`) -> ambiguous; multiple owners; missing owner; missing/relative/invalid dates; nested bullets; tables with an Action column; non-md files and unreadable paths (reported, run continues); binary file renamed `.md`; 30+ realistic sample notes under `tests/fixtures/notes/`.

## 10. Gmail integration and safety

- Library: `googleapis`, OAuth2 desktop flow, token stored under the user config dir with 0600 permissions, never in the repo.
- Only `users.drafts.create` is called. Scope: `gmail.compose` (Google offers no draft-only scope; this is the narrowest that permits drafts).
- Safety invariants:
  1. The Gmail wrapper interface exposes only `createDraft`. No `send` method exists.
  2. Source must never reference `messages.send` or `drafts.send`; enforced by a unit test that greps `src/` and by CI.
  3. `followup` defaults to confirmation-free draft creation but supports `--dry-run`; tests use a fake client.
  4. Drafts are addressed to the resolved email; items with ambiguous/unassigned owners are excluded unless `--include-unassigned`, in which case the draft has no recipient.
  5. No secrets, tokens or note content are logged.
- Re-running `followup` does not duplicate drafts for an owner when the set of items is unchanged (tracked in `followups`).

## 11. Security

Parameterised SQL only; paths are resolved and files read as bytes with a size cap (default 5 MB); note content is treated as untrusted text and never executed or interpolated into shell; email body is plain text built from escaped fields (header injection guarded by stripping CR/LF from subject/recipient); credentials via env/OAuth files excluded by `.gitignore`; dependencies audited in CI (`npm audit --omit=dev`).

## 12. Testing strategy

- Vitest. Unit tests for parser, owners, dates, dedupe (table-driven). Integration tests run the CLI against a temp SQLite DB and the fixture notes. Gmail tested via fake client plus the no-send guard test.
- Fixtures: 30+ notes in `tests/fixtures/notes/` covering §9, with expected-output snapshots in `tests/fixtures/expected/`.
- Coverage target: 85% lines on `src/core` and `src/db`.
- CI quality gate: `lint`, `typecheck`, `format:check`, `test`, `build`.

## 13. Tooling decisions

TypeScript strict, ESM, Node 20+; `commander`; `better-sqlite3`; `googleapis`; `vitest`; ESLint (flat config) + Prettier; `tsc` for build to `dist/`; `bin: actiontrack`.

## 14. Open questions

- Whether `followup` should require an explicit `--confirm` before creating drafts.
- Roster format alternatives (CSV).
