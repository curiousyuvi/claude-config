---
name: project-audit-fix-plan
description: "Gaps/capture/GitHub audit fix plan, user decisions made 2026-12-04, 9 PRs in order; resume from the decisions file"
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
