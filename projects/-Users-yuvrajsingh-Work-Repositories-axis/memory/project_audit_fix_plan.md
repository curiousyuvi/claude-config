---
name: project-audit-fix-plan
description: "Gaps/capture/GitHub audit fixes MERGED 2026-12-08 (#2432, #2433, #2435); deferred items listed inside"
metadata:
  node_type: memory
  type: project
  originSessionId: 5fbbaeb4-3566-4a64-b9ec-82ef78fa1f77
  modified: 2026-12-04T09:34:43.100Z
---

Audit of knowledge gaps, app-capture and GitHub code features is done (refreshed at master 3ea168bc1). On 2026-12-04 the user decided every item: fix all bugs B1-B17 (B13-B15 all sub-items), do C1-C4 and C6, and C5 only after evals show no significant quality drop.

Decisions and the 9-PR order live in `.claude/handoffs/audit-2026-12-02/decisions-2026-12-04.md` (gitignored), findings in `refresh-2026-12-04.md` beside it.

2026-12-04 later: the user said do it all in 1 to 2 PRs. PR A = gaps, code checks, code articles, web (worktree ../axis-audit-pr1, branch ys/fix/gaps-audit-fixes). PR B = capture + GitHub. See the "Change" section of the decisions file.

**Why:** the user wants each fix confirmed and done in the agreed order, structure work only together with the bug fix in the same area.
**How to apply:** start with PR 1 (gap review and publish safety). Before PR 5, inspect the two skip-worktree GitHub files. Ask cost before any eval run (C2, C5) [[feedback_ask_before_any_eval_run]]. C1 needs the Firecrawl rate from the user. Never commit without asking [[feedback_no_git_writes_without_permission]].

**Status 2026-12-08: DONE.** Merged #2432 (a5cce6843), #2433 (f3d6cf017, includes capture-agent tuning), #2435 (6d9936437). Worktrees and branches removed; uncommitted turn-warnings diff backed up in ~/Work/Repositories/axis-local-backups/capture-agent-turn-warnings-uncommitted-2026-12-08.diff.
Deferred, accepted by the user: publish vs withdrawal race (needs one lock order across all publish paths); kept-edit drafting window. Unverified: prod row count for the GapSkippedAndReopened backfill lock, Railway env overrides for the Firecrawl rate, SigNoz alerts filtering on the ArticleScreenshotsService logger. Preview teardown workflow fails: RAILWAY_API_TOKEN secret unauthorized.
