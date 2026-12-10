---
name: sqlite-persistence
description: Use when touching the SQLite schema, migrations, repositories, or duplicate detection in src/db and src/core/dedupe.
---

# SQLite persistence and duplicate detection

Authoritative rules: `docs/SDD.md` §4 and §8.

- Only `src/db/` imports `better-sqlite3`. Repositories take a `Database` handle; services never build SQL.
- Parameterised statements only.
- Migrations: numbered SQL files, forward-only, applied in a transaction, recorded in `schema_migrations`. Never edit an applied migration; add a new one.
- Enable `PRAGMA foreign_keys = ON` and WAL on open.
- Dedupe: `fingerprint = sha256(normalized description | owner key | source path)`; `UNIQUE` index enforces it. Insert with `INSERT ... ON CONFLICT(fingerprint) DO UPDATE` limited to due/owner fields and only when `status = 'open'`.
- `meetings.content_hash` short-circuits unchanged re-ingests.
- Ingest of one file runs in a single transaction; a failure rolls back that file only.
- Tests use temp-file or `:memory:` DBs; never the user's real DB.
