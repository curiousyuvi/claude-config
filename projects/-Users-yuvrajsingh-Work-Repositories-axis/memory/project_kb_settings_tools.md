---
name: kb-settings-tools
description: KB settings tools for MCP + Assist, PR #2759 approved and green 2026-12-28; user merges it; leftovers inside
metadata:
  type: project
---

PR GrooveHQ/axis#2759 (branch `ys/feat/kb-settings-tools`) adds the KB settings tools. It was approved and green on 2026-12-28; on 2026-12-29 the user said they will merge it themself.

Leftovers, none started:
- Branding page hints for "Text color" and "Branded text color" are swapped versus the public reader (`--kb-fg` is page text, `--kb-branded-text` is text on buttons).
- Impersonating support staff can change KB wording (the settings route blocks them, the text route does not). Product decision for the user.
- The paid evals were not rerun after their checks were made stricter.
- Sandbox containers `ax-0ad05cf3-*` were left running.

**Why:** these came up in the work and were kept out of the PR.
**How to apply:** check the PR is merged before building on it. Before writing a `FIELD_NOTES` entry, check the reader, not the settings page hints. See [[kb-settings-live-preview]].
