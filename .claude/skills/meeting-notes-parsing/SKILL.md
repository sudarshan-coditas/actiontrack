---
name: meeting-notes-parsing
description: Use when writing or changing the Markdown meeting-notes parser or action-item extraction in src/core/parser. Covers detection rules, metadata, and malformed input.
---

# Meeting notes parsing

Authoritative rules: `docs/SDD.md` §6 and §9. Read them first.

## Rules
- Parser is a pure function: `parseNote(text: string, ctx: { filename: string }) -> ParsedNote`. No I/O, no clock.
- Normalise input first: strip BOM, convert CRLF to LF.
- Ignore content in fenced code blocks and HTML comments.
- Detection order per line: task-list (`- [ ]`/`- [x]`), prefix (`Action:`, `AI:`, `TODO:`), list item under an "Action items / Next steps / Follow-ups" heading.
- Extract markers (owner, due) then strip them to form the description; collapse whitespace.
- Return `{ meeting, items, warnings }`. Malformed pieces become warnings with line numbers, never exceptions.
- Items with empty descriptions are skipped and warned.

## Checklist when adding a rule
1. Add a fixture note in `tests/fixtures/notes/` (synthetic data only).
2. Add table-driven unit cases (positive and near-miss negative).
3. Update SDD §6 if behaviour changes.
