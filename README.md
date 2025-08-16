# deno-sqlite-migrator
[![CI](https://github.com/nywton/sql_migrator/actions/workflows/ci.yml/badge.svg)](https://github.com/nywton/sql_migrator/actions/workflows/ci.yml)

A tiny, Rails‑flavored migration system for **Deno + SQLite** with:

* Timestamped migrations (`up`/`down`)
* Schema versioning & automatic `db/schema.sql` dump
* CLI commands: `up`, `down`, `rollback`, `redo`, `status`, `generate`
* Programmatic API for embedding in your apps
* Fully tested with `deno test`

> Works great for side projects, CLIs, and small services where you want simple, deterministic migrations without pulling in a full ORM.

---

## Quick start

```bash
# 1) Clone or copy these files into your project (see file tree below)

# 2) Generate a migration
deno run -A cli.ts generate create_users

# 3) Edit the generated migration file to add SQL to up/down

# 4) Run migrations
deno run -A cli.ts up --db ./development.sqlite3 --dir ./db/migrations --schema ./db/schema.sql

# 5) Check status
deno run -A cli.ts status --db ./development.sqlite3 --dir ./db/migrations
```

---

## File tree (what this repo/module provides) [in progress]

```
.
├── mod.ts                         # Public API (import from here)
├── cli.ts                         # CLI entrypoint (deno run -A cli.ts ...)
├── deps.ts                        # Centralized deps/versions
├── src/
│   ├── db.ts                      # DB open + schema_migrations bootstrap
│   ├── types.ts                   # Migration interface
│   ├── loader.ts                  # Loads/sorts migrations from a dir
│   ├── schema.ts                  # Schema dumper (db/schema.sql + version)
│   ├── generator.ts               # Timestamped migration generator
│   └── migrator.ts                # Migrator class (up/down/rollback/redo/status)
├── db/
│   └── migrations/                # Your migrations live here
│       └── .gitkeep
└── tests/
    ├── generate_test.ts
    └── migrator_test.ts
```

---

## License

[MIT](./LICENSE)
