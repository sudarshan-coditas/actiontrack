---
name: owner-and-due-dates
description: Use when implementing or changing owner resolution (roster, aliases, ambiguity) or due-date parsing in src/core/owners and src/core/dates.
---

# Owner resolution and due dates

Authoritative rules: `docs/SDD.md` §7.

## Owners
- Statuses: `resolved`, `ambiguous`, `unassigned`. Never guess between candidates.
- Roster match is case-insensitive on name, alias, or email; a unique match resolves.
- Multiple names, team words (`team`, `everyone`, `all`), or a first name matching several roster entries -> `ambiguous`, keep `owner_raw`.
- No owner text -> `unassigned`.

## Dates
- Signature: `parseDueDate(raw: string, ref: Date, opts) -> { status, date?: string }` where `ref` is the meeting date or an injected clock.
- Statuses: `set`, `missing` (empty/TBD/ASAP), `unparseable` (unknown or impossible, e.g. 2026-02-30).
- Year-less dates -> first occurrence on/after `ref`. Weekday -> next occurrence after `ref`.
- Numeric `a/b/yyyy` defaults to MM/DD; `--date-format dmy` flips. Always preserve `due_raw`.
- Use UTC date arithmetic only; output ISO `yyyy-mm-dd`.

## Tests
Table-driven with a fixed `ref`. Include leap days, month/year rollover, and invalid dates.
