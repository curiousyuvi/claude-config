---
name: max-two-parallel-agents
description: Run at most two subagents or workflow agents at the same time on this machine
metadata:
  type: feedback
---

Run at most two agents in parallel (Agent tool, Workflow scripts, sessions).

**Why:** more than that makes the user's computer hang (said 2026-12-29 during a 7-agent research workflow).

**How to apply:** in Workflow scripts, process items in chunks of two (`for` loop over `slice(i, i + 2)` with `pipeline`), never a full-width `pipeline`/`parallel`. Applies even when ultracode is on.
