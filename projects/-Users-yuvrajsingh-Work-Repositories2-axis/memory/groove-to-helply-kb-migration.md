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

**Production test plan (2027-01-01):** Yuvraj wants a test on prod, then the copies deleted quietly. Our own KBs cover it (the new importer never touches the old migrated copies; give a different `slug`): Groove `cmgw4r39j01cetx34fh9nolcx` (ws `cmgw4qwcb015ktx34e0lgku3z`, password + sign-in, Hindi), Groove `cmj8ucuf901xri6e01c692gs3` (ws `cmj8ucn3h01qni6e0obeuiyf0`, Groove origin), Helply `cmhvt6ehz000ml4g5kgr54oax` (ws `cmhvt5ytu0009tl4vceg2su46`, 312 snapshots, custom domain). Key mismatch between Axis prod and Instant Docs prod fixed 2027-01-01 (1Password plus redeploy; Axis accepts it, 200). Still needs from Yuvraj: an empty Axis prod workspace id, and a yes to about $0.60 of AI indexing (cap $1).

**Prod test running (2027-01-02), must be deleted afterwards:** workspace `test-org-new` (`019e81f7-0efd-7390-a8dc-3354e9602c69`), up to $1 AI approved. Helply copy `helply-import-test.helplydocs.com`, KB `01a2d28f-7cb9-7ecb-965f-ad9a3ca15b24`: 63 pages and 377 files fine, second run 10 s, one source file 404. Groove copies `groove-import-test-a` (password gate works) and `groove-import-test-b` (191 pages, 546 files fine): first runs about 4 min, second 28 s and 23 s, AI cost $0.27 by 19:00 UTC. Found: logos and favicons stored as ICO (and SVG) are refused and stay at the source address. Still to do: Yuvraj signs in to the in-app browser, turn off search indexing on Helply and Groove B, check Hindi behind the password, then list KBs, recordings, templates and contacts to delete and ask first. AI cost: SigNoz traces, sum of `axis.ai.cost_usd` by `org.id`.
