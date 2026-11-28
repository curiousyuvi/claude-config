---
name: project-code-article-shared-writer-plan
description: "Shared writer for code articles + missing gaps: commit 9fcc618c5 (not pushed) plus a large UNCOMMITTED set (fixes + eval gap work built by 2026-11-29); next = eval runs with cost approval, user app test, commit; state in handoff section 2026-11-29 after the compact"
metadata:
  node_type: memory
  type: project
  originSessionId: 4cfbb9d1-da3f-43ed-8568-7f1b64dc2708
  modified: 2026-11-28T16:08:04.590Z
---

The plan approved 2026-11-27 is built: commit 9fcc618c5 on `ys/feat/article-from-code` in worktree ~/Work/Repositories/axis-gh-integration, not pushed. On top of it, uncommitted: the first round of fixes, and the fix proposal the user approved on 2026-11-28 (read-only draft during pictures, minimal-diff live edits, collab catch-up, capture agent save feedback and repeat refusal, samples from create answers, scope as data in the research, picture rules).

Resume point: section "2026-11-29 state before compact (RESUME HERE)" (the newest one; it follows "2026-11-28 end of day: proposal APPROVED and BUILT") at the end of `.claude/handoffs/github-integration.md` in the main checkout. It lists what was built, what was verified and what is left.

Done since: full code-article eval 20/20 (scope 75% to 90%), eval harness gap fixes (restore pictures graded, saved_once check, 3 new cases). Left: read the capture eval run `capture-saves` (was running at the compact), two open questions to the user (build 3 more eval gap fixes; recreate two Langfuse review queues), the user's own test in the app, then one commit when the user asks.

**Why:** user wants one system for both features, code-judo not hacks, everything in this PR and nothing in a follow-up.
**How to apply:** ask eval cost before any run; never commit without being asked; the user tests in the app before a commit. Related: [[project-github-integration-plan]], [[feedback-ask-before-any-eval-run]].
