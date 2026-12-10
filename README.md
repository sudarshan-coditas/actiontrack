# ActionTrack

A CLI that turns Markdown meeting notes into a persistent list of action items and drafts (never sends) follow-up emails in Gmail.

> Status: design phase. Docs and project scaffolding exist; implementation follows `PLAN.md`.

## Planned usage

```bash
actiontrack ingest ./notes            # extract and store action items
actiontrack list --status open        # view items
actiontrack done 12                   # mark complete
actiontrack followup --dry-run        # preview Gmail drafts per owner
```

## Tech stack
TypeScript, Node.js >= 20, SQLite (`better-sqlite3`), Commander, Vitest.

## Safety
ActionTrack only ever creates Gmail **drafts**. It has no code path that sends email.

## Documentation
- [Software Design Document](docs/SDD.md)
- [Implementation plan](PLAN.md)
- [Claude Code instructions](CLAUDE.md) and [skills](.claude/skills/)

## Development
Once Phase 1 lands: `npm install`, then `npm run lint | typecheck | test | build`.

## License
MIT
