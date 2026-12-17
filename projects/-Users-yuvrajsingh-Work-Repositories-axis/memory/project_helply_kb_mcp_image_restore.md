---
name: helply-kb-mcp-image-restore
description: "Helply prod KB 01a2528c-e7c0 lost image `edit`/`capture` data to a Claude Code MCP run on 2026-12-15/16; old assets intact; restore planned, not built (2026-12-17)"
metadata:
  node_type: memory
  type: project
  originSessionId: 3b074333-303e-461f-bdc5-ca04c7b22f05
  modified: 2026-12-17T14:20:43.283Z
---

On 2026-12-15 17:00 UTC and 2026-12-16 06:00 UTC a Claude Code session on the Helply MCP server (client id `https://claude.ai/oauth/claude-code-client-metadata`, agent 01a275a0-4033-715b-8304-8a84045ccc56) uploaded gradient-framed WebP pictures (`upload_kb_file`) and swapped every image in KB 01a2528c-e7c0-75d6-a3c8-502a9df2daad (`update_kb_article` + publish). `<img assetRef>` makes plain nodes, so all 544 images lost `edit` and `capture`; the background editor then opens a padding-0 default and seems broken.

Old data: the last kb_article_versions row per article with `sourceUrl` (73 articles, 544 imgs, 15 Dec 17:22) holds full nodes; all 1,088 assets (rendered + source) present and not quarantined on 2026-12-17, kept alive by kb_article_versions.asset_ids.

**Why:** user asked for a restore plan on 2026-12-17; the comparison query (draft vs old version alignment, edits after MCP run) never ran because the 1Password prompt was dismissed.

**How to apply:** plan = bin script modelled on bin/kb-rehost-linked-pictures.ts, writes through ArticleLiveEditService.write (articles have collab_state), dry run first, then republish EVERY restored article: user decided 2026-12-17 that for this KB (our own) other draft changes may be published too. Check on 2026-12-17: all 73 articles align image for image (count + alt order), 0 have unpublished changes. Read-only SQL files lived in the session scratchpad (kb-img*.sql), likely gone.
