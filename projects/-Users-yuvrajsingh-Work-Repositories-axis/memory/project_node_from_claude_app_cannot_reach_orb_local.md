---
name: node-from-claude-app-cannot-reach-orb-local
description: "node started from the Claude desktop app gets EHOSTUNREACH on *.orb.local / 192.168.x; use DB_HOST=localhost and precheck with node, not nc"
metadata:
  node_type: memory
  type: project
  originSessionId: 98fdfd9f-7883-4e23-b57b-30d026eebe6d
  modified: 2026-11-28T20:16:32.657Z
---

Seen twice on 2026-11-29 (eval runs `capture-saves` and `eval-gaps`): a node process started from a Claude desktop app session got `connect EHOSTUNREACH` on every private address (`postgres.axis.orb.local` = 192.168.138.6, also the container bridge IPs). In the same shell, Apple's `nc -z` reached those addresses and node reached 127.0.0.1.

My interpretation (not checked in System Settings): the macOS Local Network permission of the Claude app. It worked earlier in the same session, so the permission can go away mid-session.

**Why:** two eval runs died on app boot with `DriverException EHOSTUNREACH`; the second one lost $0.59 because a stage paid for model calls before it touched the database.

**How to apply:**
- `apps/backend/.env.local` has `DB_HOST=postgres.axis.orb.local`, the only private address in it. `axis-postgres` also publishes 5432 on localhost, and process env wins over `.env.local`, so put `DB_HOST=localhost` at the start of an eval or bin command that I start.
- Precheck the database with node, never with `nc` (it passes while node fails).
- The user can also turn Local Network on for Claude in System Settings, Privacy & Security. Do not change it myself.
- Related: [[feedback_ask_before_any_eval_run]].
