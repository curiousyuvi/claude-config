---
name: project-migration-up-rewrites-snapshot
description: "Running the MikroORM CLI migration:up from a worktree rewrites that worktree's .snapshot-axis.json from the live DB (thousands of lines)"
metadata:
  node_type: memory
  type: project
  originSessionId: 5fbbaeb4-3566-4a64-b9ec-82ef78fa1f77
  modified: 2026-12-04T15:36:47.243Z
---

`pnpm run esm ./node_modules/@mikro-orm/cli/cli.js migration:up` (used 2026-12-04 to migrate sandbox DB copies) rewrote `apps/backend/src/database/migrations/.snapshot-axis.json` in the worktree from the database: ~4k changed lines, even in a worktree with no new migration.

**Why:** the snapshot must only ever change by the generated diff; a DB-derived rewrite drifts (index expressions, check casts).

**How to apply:** after any migration:up from a worktree, run `git diff --stat` on the snapshot. Restore it with `git checkout <base> -- .snapshot-axis.json`; if the branch adds a migration, regenerate with migration:create against axis_test, keep the snapshot, delete the duplicate migration file. Related: [[project-mikroorm-snapshot-local-drift]].
