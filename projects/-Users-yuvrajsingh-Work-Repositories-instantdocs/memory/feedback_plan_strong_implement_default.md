---
name: feedback-plan-strong-implement-default
description: "User plans/analyzes with the strongest model but implements with the default model (Opus), so plans must be executable without extra reasoning"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 9f649930-4d53-429b-814f-bc2f1f1eea3c
  modified: 2026-12-21T10:51:19.446Z
---

The user uses the strongest model (high effort) only for planning and analysis. The actual implementation runs on the default model, Opus.

**Why:** stated on 2026-12-21 during the Next.js 16 upgrade planning ([[project-nextjs-16-upgrade]]); cost and speed for the bulk work.

**How to apply:** write plans as self-contained hand-over documents: exact files and lines, ordered steps, the command that verifies each step, every decision already resolved or listed as an explicit question for the user, and known traps spelled out. Do not leave judgment calls implicit for the implementing session.
