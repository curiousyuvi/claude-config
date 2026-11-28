---
name: node-from-claude-app-cannot-reach-orb-local
description: "node started from the Claude desktop app gets EHOSTUNREACH on *.orb.local / 192.168.x; a worktree's evals must run on ITS sandbox database (source .dev-session.env + DB_HOST=localhost), prechecked with node"
metadata:
  node_type: memory
  type: project
  originSessionId: 98fdfd9f-7883-4e23-b57b-30d026eebe6d
  modified: 2026-11-28T20:34:05.710Z
---

Seen on 2026-11-29 (eval runs `capture-saves`, `eval-gaps`, `eval-gaps-2`): a node process started from a Claude desktop app session got `connect EHOSTUNREACH` on every private address (`postgres.axis.orb.local` = 192.168.138.6, also the container bridge IPs). In the same shell, Apple's `nc -z` reached those addresses and node reached 127.0.0.1.

My interpretation (not checked in System Settings): the macOS Local Network permission of the Claude app.

Second trap found the same night: `localhost:5432` is `axis-postgres`, the MAIN checkout's dev database. It does not have a worktree branch's newer migrations (the app boot failed with `relation "workflow_sources" does not exist`). Never migrate it from a worktree.

**Why:** three eval starts failed; one lost $0.59 because a stage paid for model calls before it touched the database.

**How to apply:**
- A sandbox worktree (for example `axis-gh-integration`) has its own Postgres, Redis, OpenSearch and Qdrant on the ports in `<worktree>/.dev-session.env` (DB 15432 there), with its own `DB_PASSWORD`. Start an eval or bin command for that worktree as `DB_HOST=localhost sh -c '. <worktree>/.dev-session.env && pnpm -C <worktree>/apps/backend ...'` (keep `EVAL_APPROVED_USD=<n>` first for evals). Process env wins over `.env.local`.
- Precheck with node, never with `nc`: connect, and also check that the latest row of `mikro_orm_migrations` matches the newest migration file.
- The user can also turn Local Network on for Claude in System Settings, Privacy & Security. Do not change it myself.
- Related: [[feedback_ask_before_any_eval_run]], [[feedback_backend_tests_never_dev_db_name]].
