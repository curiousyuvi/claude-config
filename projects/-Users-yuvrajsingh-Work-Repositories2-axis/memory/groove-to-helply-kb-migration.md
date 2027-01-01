---
name: groove-to-helply-kb-migration
description: State of the Instant Docs to Axis KB import build (branches, what is done, what is next) and the wider Groove to Helply V2 plan
metadata:
  type: project
---

Tirth asked Yuvraj (Dec 2026) to build tools for moving Groove customers to Helply V2. Matt has the ticket side mostly built (GrooveHQ/Groove#14748, GrooveHQ/axis#2555), so Yuvraj's part is knowledge bases. Matt's plan: https://app.notion.com/p/406b7d82b70780ac8230f9406ef70fd7. As of 2026-12-31 Matt had not answered Yuvraj's Slack questions (order of tickets and KB, who moves which KB, old Groove links). Payments are out of scope for now.

**Shipped 2027-01-01:** Axis importer (`apps/backend/src/modules/kb-import/`, wiki page `kb-import-from-instantdocs.md`) and wider KB file types merged as GrooveHQ/axis#2780 (`961200bee1`), three migrations applied and import routes live in production. Instant Docs paged export live (kroto-learn/instantdocs#2712). Never touch the main instantdocs checkout: it holds other uncommitted work.

**Real import done locally (2026-12-31):** Instant Docs' own KB (kb `cmc0som0q00066nbw88az2xet`, workspace `cmc0shhpx00016nbwq2fyks1z`, read from ID prod) into an isolated stack, compose project `ax-kbimport`, API :13900, web :15900, paid AI off. 155 articles, 837 files, 140 recordings, 0 failures, 4 min; re-run 25 s. It found and fixed: snapshots shifting in the editor (`zoomOriginExact`), list numbers all 1 in the editor, fallbacks closed wrongly, everything seen as edited after a converter version bump, missing file sizes, false zoom fallbacks. **Never touch the old, much-edited InstantDocs KB already in Axis**: import tests go to an isolated database (the shared local `axis-postgres` also has a copy, `instantdocs-eval`).

**Next:** (1) AI indexing of the test import: done 2027-01-01, $0.19 for 139 articles and 552 pictures (about $0.0003 a picture, one at a time per org, about 15 minutes), 139/139 indexed, 11 of 12 test questions ranked the right article first. The dev OpenRouter key is BYOK: `usage.cost` is 0, the real price is `cost_details.upstream_inference_cost`; (2) a pilot customer KB to measure AI cost.

**Decisions by Yuvraj:** build as drafts and publish last; second run updates in place; password wins over sign-in; no article owners; skipped-by-design data (comments, analytics, covers, trash, video projects) is not reported; every fallback is stored; cancel only stops a run; lock and redirect of the source KB and pages outside a KB are left out.

**How to apply:** in Groove trust `kb_knowledge_bases.migration_status`, not `migration_ended_at` (a 2018 column) nor Instant Docs' `markedCompleteOnGroove`. See [[max-two-parallel-agents]].

**Hidden until imported (decided 2027-01-01):** Yuvraj chose to keep `knowledge_bases.import_pending`, which hides a KB (404) until its first import ends. This replaces his earlier "no hidden KB state" decision.

**Next:** a pilot customer KB, chosen by Yuvraj. No customer import has been run.

**Prod test done and cleaned up (2027-01-02):** two Groove KBs and the Helply KB imported into `test-org-new` in about 4 min each, second runs under 30 s, Hindi and snapshot editing checked. All three copies permanently deleted with Yuvraj's approval. 35 recordings stay in storage, because Axis has no way to delete a recording. AI cost $0.89: each article picture is paid for twice when the workspace has a connected app (picture descriptions plus the Screenshot Agent).

**ICO and SVG logos (decided 2027-01-02):** Yuvraj approved accepting ICO for logos, favicons and icons, and turning SVG logos into PNG during import (57 and 84 of 2,241 active source KBs use SVG and ICO). Built on branch `ys/feat/kb-import-ico-svg-logos`; check git for whether it is merged. SVG uploads stay refused because an SVG opened at its own address runs scripts.
