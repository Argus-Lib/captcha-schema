# captcha-schema — Argus CAPTCHA config database schema

Canonical schema for the Argus CAPTCHA shared site-config database (SQLite).
The `argus` CLI pulls this repo to initialize the DB, and the node + rust API
servers read the same file.

## Contents

| File | Purpose |
|---|---|
| `schema.sql` | Canonical, idempotent DDL (`CREATE TABLE IF NOT EXISTS …`) |
| `schema.json` | Metadata the CLI reads (version, tables) |
| `migrations/` | Incremental changes (future) |

## Use from the CLI

```bash
# init pulls the default schema repo (or a local copy) and creates the DB
argus init --schema-repo https://github.com/Argus-Lib/captcha-schema.git

# or point at a local checkout / refresh the cached copy
argus init --schema-repo ./captcha-schema
argus schema pull
argus schema show
```

`argus init --offline` uses the CLI's bundled fallback schema instead of pulling.
