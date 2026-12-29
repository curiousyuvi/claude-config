---
name: kb-settings-tools
description: KB settings tools for MCP + Assist, PR #2759 MERGED 2026-12-29; leftovers inside
metadata:
  type: project
---

PR GrooveHQ/axis#2759 (branch `ys/feat/kb-settings-tools`) adds the KB settings tools. MERGED 2026-12-29.

Leftovers, none started:
- Branding page hints for "Text color" and "Branded text color" are swapped versus the public reader (`--kb-fg` is page text, `--kb-branded-text` is text on buttons).
- Impersonating support staff can change KB wording (the settings route blocks them, the text route does not). Product decision for the user.
- The paid evals were not rerun after their checks were made stricter.

**Why:** these came up in the work and were kept out of the PR.
**How to apply:** before writing a `FIELD_NOTES` entry, check the reader, not the settings page hints. See [[kb-settings-live-preview]]. `bin/sandbox-cleanup` also kills every process whose command holds the repo path (editor Biome server, for one): stop the sandbox's own process tree first and shadow `pgrep`.
