---
name: cli-development
description: Use when adding or changing Commander commands (ingest, list, done, followup) in src/cli.
---

# CLI command development

Authoritative rules: `docs/SDD.md` §5.

- One file per command in `src/cli/commands/`, exporting a function that registers it on the Commander program.
- Command handlers only: parse options, call a `core/service` use-case, format output. No business logic or SQL.
- Global options `--db`, `--json`, `--verbose`; `--json` output must be stable and machine-readable (no mixed logs on stdout; logs go to stderr).
- Exit codes: 0 ok, 1 runtime error, 2 usage error, 3 partial success.
- Validate arguments early with clear messages; unknown ids are reported by id and do not abort the rest.
- Make handlers testable: accept injected `stdout`, `stderr`, clock, and service dependencies.
- Every new flag: update SDD §5, README usage, and add an integration test.
