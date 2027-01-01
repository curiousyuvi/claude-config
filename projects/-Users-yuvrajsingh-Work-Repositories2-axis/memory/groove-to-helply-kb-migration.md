---
name: groove-to-helply-kb-migration
description: State of the Instant Docs to Axis KB import build (branches, what is done, what is next) and the wider Groove to Helply V2 plan
metadata:
  type: project
---

Tirth asked Yuvraj (Dec 2026) to build tools for moving Groove customers to Helply V2. Matt has the ticket side mostly built (GrooveHQ/Groove#14748, GrooveHQ/axis#2555), so Yuvraj's part is knowledge bases. Matt's plan: https://app.notion.com/p/406b7d82b70780ac8230f9406ef70fd7. As of 2026-12-31 Matt had not answered Yuvraj's Slack questions (order of tickets and KB, who moves which KB, old Groove links). Payments are out of scope for now.

**Built, uncommitted (2026-12-31):**
- Axis, main checkout, branch `ys/feat/instantdocs-kb-migration`: new module `apps/backend/src/modules/kb-import/`, migration `Migration20261231142928_KbImportTables`, rebuilt BlockNote converters, MP4 remux in the recorder, old importer deleted, wiki page `kb-import-from-instantdocs.md`.
- Instant Docs, separate worktree `/Users/yuvrajsingh/Work/Repositories/instantdocs-axis-export`, branch `ys/feat/axis-kb-export-v2`: paged export under `src/server/helper/axis-export/`. Never touch the main instantdocs checkout: it holds other uncommitted work.
- Reviewed, 13 defects fixed.

**Real import done locally (2026-12-31):** Instant Docs' own KB (kb `cmc0som0q00066nbw88az2xet`, workspace `cmc0shhpx00016nbwq2fyks1z`, read from ID prod) into an isolated stack, compose project `ax-kbimport`, API :13900, web :15900, paid AI off. 155 articles, 837 files, 140 recordings, 0 failures, 4 min; re-run 25 s. It found and fixed: snapshots shifting in the editor (`zoomOriginExact`), list numbers all 1 in the editor, fallbacks closed wrongly, everything seen as edited after a converter version bump, missing file sizes, false zoom fallbacks. **Never touch the old, much-edited InstantDocs KB already in Axis**: import tests go to an isolated database (the shared local `axis-postgres` also has a copy, `instantdocs-eval`).

**Next:** (1) AI indexing of the test import: done 2027-01-01, $0.19 for 139 articles and 552 pictures (about $0.0003 a picture, one at a time per org, about 15 minutes), 139/139 indexed, 11 of 12 test questions ranked the right article first. The dev OpenRouter key is BYOK: `usage.cost` is 0, the real price is `cost_details.upstream_inference_cost`; (2) a pilot customer KB to measure AI cost.

**Decisions by Yuvraj:** build as drafts and publish last (no hidden KB state); second run updates in place; password wins over sign-in; no article owners; skipped-by-design data (comments, analytics, covers, trash, video projects) is not reported; every fallback is stored; cancel only stops a run; lock and redirect of the source KB and pages outside a KB are left out.

**How to apply:** in Groove trust `kb_knowledge_bases.migration_status`, not `migration_ended_at` (a 2018 column) nor Instant Docs' `markedCompleteOnGroove`. See [[max-two-parallel-agents]].

**State (2027-01-01):** wider KB file types built (same checkout, same branch); two fresh reviews done and every genuine finding fixed; fresh real import equal to the earlier one article by article. The AI index of the test KB was lost when the local test database was reset by mistake. Not tested: saving an edited snapshot (AWS render) and a production build. Next: a pilot customer KB; commits and PRs only when asked. Details: `/private/tmp/claude-501/s/112928947598/scratchpad/NEXT.md`.
