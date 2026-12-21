---
name: project-kb-ai-edits-mcp-media
description: KB AI lossless text edits (#2709) and MCP picture/snapshot edit tools (#2710), both MERGED 2026-12-21
metadata:
  type: project
---
GrooveHQ/axis#2709 (one replace_text edit engine, hidden data kept) merged 2026-12-21 as e3d6a81d73; #2710 (edit_kb_image / edit_kb_snapshot / get_kb_render) merged as 81e1d07e65, Remotion site redeployed OK.

**Why:** AI edits dropped comments, ids, picture edit data; MCP could not edit pictures in place.
**How to apply:** Open leftovers: a test recording sits in the staging recordings bucket; worktrees ../axis-kb-ai-edits and ../axis-kb-mcp-images may still exist. Pairing rule in kb-mdx-keep-hidden: shared words first, then in-order only within one shape (type, listStyleType, indent). Live diff limit TEXT_DIFF_MAX_EDITS=500 (measured ~9 ms worst). Related: [[project-helply-kb-mcp-image-restore]].
