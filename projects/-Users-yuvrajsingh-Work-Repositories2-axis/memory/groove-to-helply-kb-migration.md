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

**Prod test (2027-01-02), copies must be deleted afterwards:** three of our KBs imported fine into `test-org-new` (`019e81f7-0efd-7390-a8dc-3354e9602c69`): Helply `01a2d28f-7cb9-7ecb-965f-ad9a3ca15b24`, Groove A `01a2d295-82d6-7317-8630-fedc3264a625`, Groove B `01a2d299-9287-7ebf-b44a-b4747dd7a36e`. About 4 min each, second runs under 30 s, all set to noindex. AI cost about $0.95 forecast of a $1 cap: every picture is paid for twice when the workspace has a connected app (picture descriptions plus the Screenshot Agent). Open: check Hindi and the editor, ask before deleting, ICO and SVG logos are refused (about 1 in 10 customer KBs with their own logo). Read first: `/private/tmp/claude-501/s/099302005081/scratchpad/NEXT.md`.
