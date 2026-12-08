---
name: project-gap-trigger-dedup-review
description: "Changelog + GitHub PR gap triggers and cross-source dedup; BUILT 2026-12-09 in worktree ../axis-gap-triggers (ys/fix/gap-trigger-dedup), uncommitted, one PR"
metadata:
  node_type: memory
  type: project
  originSessionId: d3da3657-c365-4f13-9dbf-2949f7aa4d18
  modified: 2026-12-08T19:34:59.237Z
---

Tirth asked (2026-12-08) how the changelog trigger works with GitHub code reading, and that gap triggers from different sources must not open duplicate gaps. User approved building all fixes in ONE PR.

Built 2026-12-09, uncommitted, in worktree `/Users/yuvrajsingh/Work/Repositories/axis-gap-triggers` on `ys/fix/gap-trigger-dedup` (from origin/master 8c390270b): `knowledge_gap_release_links` (gap has many releases, `release_id` dropped with backfill, migration Migration20261208191408), known-problems context for release scan + PR review + new changelog code check (`known` number on findings), writer rules (dismissed recently, fixed after change, named known gap merges and marks drafted fix outdated), changelog reads only new entries' pages, `CodeChangelogService` (run kind `changelog`, falls back to text scan). Weekly code verify deliberately gets NO known list (its check status counts every problem).

Checks run: backend + web typecheck, biome errors clean, 3356+ tests pass, migration up/down + drift check clean on scratch DB. Not done: commit/PR (ask), screenshot of one web label (user verifies UI), evals (ask with cost first).

**Why:** next session may resume to commit and open the PR.
**How to apply:** ask before commit; run humanizer on PR text; no em dashes.
