# Hi, I'm Werner 👋

I build **database tooling** — read-only schema analysis, migration prep, and integration workflows.

Focused on turning live database catalogs into **structured, recreate-ready metadata** that downstream tools can trust.

## Featured project

### [db-reader](https://github.com/wernerlincktech/db-reader)

Read-only **Firebird** schema extractor (2.1.x and 5.x).

- Exports JSON detailed enough to **recreate DDL** — tables, constraints, routines, roles, grants
- **Dependency mode** — FK graphs, `insertionOrder`, scope expansion for bulk import / migration prep
- CLI + programmatic API · MIT · TypeScript

```bash
git clone https://github.com/wernerlincktech/db-reader.git
cd db-reader && npm install && npm run build
```

## What I work with

`TypeScript` · `Node.js` · `Firebird` · `SQL` · schema metadata · CLI tooling · i18n

## Roadmap (personal OSS)

| Direction | Notes |
|-----------|--------|
| **db-reader v0.5** | More Firebird versions (2.5, 3.0, 4.0) |
| **db-reader v1** | Multi-engine support (MySQL, PostgreSQL, SQLite) |
| **Migration & import tooling** | Schema recreation and data load pipelines built on top of reader output |

## GitHub

[![db-reader](https://img.shields.io/github/stars/wernerlincktech/db-reader?style=social)](https://github.com/wernerlincktech/db-reader)

---

*Personal projects. Opinions and code are my own.*
