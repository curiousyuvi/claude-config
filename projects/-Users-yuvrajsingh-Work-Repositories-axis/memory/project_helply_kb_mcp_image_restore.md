---
name: helply-kb-mcp-image-restore
description: "Helply prod KB 01a2528c-e7c0 lost image `edit`/`capture` data to a Claude Code MCP run on 2026-12-15/16; old assets intact; restore planned, not built (2026-12-17)"
metadata:
  node_type: memory
  type: project
  originSessionId: 3b074333-303e-461f-bdc5-ca04c7b22f05
  modified: 2026-12-17T17:25:58.580Z
---

On 2026-12-15 17:00 UTC and 2026-12-16 06:00 UTC a Claude Code session on the Helply MCP server (client id `https://claude.ai/oauth/claude-code-client-metadata`, agent 01a275a0-4033-715b-8304-8a84045ccc56) uploaded gradient-framed WebP pictures (`upload_kb_file`) and swapped every image in KB 01a2528c-e7c0-75d6-a3c8-502a9df2daad (`update_kb_article` + publish). `<img assetRef>` makes plain nodes, so all 544 images lost `edit` and `capture`; the background editor then opens a padding-0 default and seems broken.

Old data: the last kb_article_versions row per article with `sourceUrl` (73 articles, 544 imgs, 15 Dec 17:22) holds full nodes; all 1,088 assets (rendered + source) present and not quarantined on 2026-12-17, kept alive by kb_article_versions.asset_ids.

ON HOLD (2026-12-17): wait until the custom-wallpaper background editor work (another clone/agent, branch likely ys/feat/kb-custom-backgrounds) is merged. Then the restore must not just revert: it restores `edit`/`capture` AND sets each edit's background to the gradient/wallpaper the MCP user wanted, as a proper custom wallpaper, and re-renders. Wanted backgrounds REBUILT 2026-12-17 and approved as "good enough": 4 wallpapers (orange 282 pics, purple 128, green 74, blue 60), none of them built-in, in ~/Work/Repositories/axis-local-backups/helply-kb-wallpapers-2026-12-17/ with image-wallpapers.csv (article, position, node id, asset id, alt to wallpaper). Rebuilt from visible edges plus a Laplace gap fill and synthetic grain; not pixel-exact.

NEW GOAL (2026-12-17, after #2679 custom backgrounds merged as f1d5d84c4): not a plain restore. Upload the 4 wallpapers as saved background images (kb_canvas_background_images, KbCanvasBackgroundImageService.create; renderer accepts KB asset URLs), then for each image take the old `edit` (crop, elements) + `capture`, set background {type:image, imageUrl: that asset}, frame as the MCP pictures had it, re-render, write url+edit+capture via ArticleLiveEditService, publish all, bake. MCP frame measured: padding 12 (old 8), radius ~3.5 (old 3), shadow ~2.5-3x darker than old (calibrate shadowAmount with test renders). Old nodes exported 2026-12-17 to the backup folder as old-image-nodes.csv (544, all old frames = padding 8, radius 3, border none, shadow 5, wallpaper bg; 490 have a click ring). MCP kept the old crop shape for 543/544 (median 0.27% aspect diff); only article 01a2528c-fb7e-7192-b0c7-11b867440bdc position 5 differs (old aspect 1.6, MCP 2.52, the wide 1360x632 one). Shadow calibrated by drawing the FramedCanvas math in Python: shadowAmount 6 matches the MCP pictures best (5 close). Preview sheet preview.jpg in the backup folder (old rendered inner + rebuilt wallpaper, padding 12, radius 3.5, shadow 6). Earlier note: export of old nodes (old-image-nodes.csv, SQL in scratchpad kb-img8.sql; Touch ID timed out twice) to check whether MCP kept the old crops/rings.

**Why:** user asked for a restore plan on 2026-12-17; the comparison query (draft vs old version alignment, edits after MCP run) never ran because the 1Password prompt was dismissed.

**How to apply:** plan = bin script modelled on bin/kb-rehost-linked-pictures.ts, writes through ArticleLiveEditService.write (articles have collab_state), dry run first, then republish EVERY restored article: user decided 2026-12-17 that for this KB (our own) other draft changes may be published too. Check on 2026-12-17: all 73 articles align image for image (count + alt order), 0 have unpublished changes. Read-only SQL files lived in the session scratchpad (kb-img*.sql), likely gone.
