---
name: gmail-draft-safety
description: Use when working on the Gmail integration or the followup command. Enforces draft-only behaviour — emails must never be sent.
---

# Gmail draft-only integration and safety

Authoritative rules: `docs/SDD.md` §10.

## Non-negotiables
- Never send email. Do not call or reference `messages.send` or `drafts.send`; do not add a send method, flag or env var.
- The client interface exposes `createDraft(draft)` only. Production code in `src/integrations/gmail/` implements it with `users.drafts.create`.
- Scope is `gmail.compose` (narrowest scope allowing drafts). Document this honestly: the scope technically permits sending, so safety comes from code, tests and CI.
- A unit test greps `src/` for `send` API usage and fails if found; keep it passing.

## Practices
- Tokens/credentials live in the user config dir (0600), never in the repo or logs.
- Strip CR/LF from subject and recipients (header injection).
- Skip ambiguous/unassigned owners unless `--include-unassigned`; those drafts have no recipient.
- `--dry-run` prints the draft and makes zero network calls.
- Track created drafts in `followups` to avoid duplicates.
- Tests use a fake `GmailDraftClient`; never hit the real API in CI.
