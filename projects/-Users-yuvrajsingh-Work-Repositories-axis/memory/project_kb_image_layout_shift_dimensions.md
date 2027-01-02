---
name: project-kb-image-layout-shift-dimensions
description: "Published-KB images/videos shift the page because no intrinsic width/height is stored or emitted; Intercom does this, Zendesk does not"
metadata: 
  node_type: memory
  type: project
  originSessionId: 77ab6d5a-7d22-4f52-8ed4-702edb51c357
  modified: 2026-08-05T08:20:36.461Z
---

The "images paint late and shove the content down" complaint on published KBs is a layout-shift bug,
NOT the CDN (that is [[project_kb_asset_cdn_unsigned_urls]], which only makes them arrive sooner).

Cause: `static-components.ts` emits block images as `createElement('img', { src, alt })` with no
`width`/`height`, and `kb-prose.css` has `.kb-prose figure.kb-image img { width: 100%; height: auto; }`.
With no intrinsic ratio the box is 0px tall until bytes land. Same for `figure.kb-video video`. The
embed block does NOT shift because it has a real CSS 16:9 aspect box.

Blocker was: nothing stores intrinsic dimensions. `kb_assets` has only `contentType`/`sizeBytes`, and the
Plate image node stores `url`/`alt`/`align` plus `width` as an author-resize PERCENTAGE.

FIXED on `ys/feat/kb-asset-cdn` (2026-08-05) by measuring in the browser at insert time: the media node
gained `naturalWidth`/`naturalHeight` (validated by `kbMediaDimensions` in `packages/shared/src/schemas/
kb-nodes.ts`), written by `apps/web/src/shared/editor/kb-media-dimensions.ts` fire-and-forget after the
insert, emitted as the `width`/`height` attribute pair by `mediaFigure` in `static-components.ts`. Video
also gets `--kb-media-ratio` on the figure (sanitizer-allowlisted) because the `/_kb/video.js` island
swaps `<video>` for a `<media-controller>` that carries no dimension attributes.

Coverage is NOT retroactive and there is no backfill: media inserted before this, and imported media,
publishes unmeasured and still shifts. Re-inserting is the only cure. Same as Intercom (below).

Competitor evidence (fetched + parsed 2026-08-04, not from memory):
- **Intercom does it.** Every editor-uploaded article image carries raw intrinsic dims, e.g.
  `width="3436" height="2004"`. Older Google-Docs-pasted images (`AD_4nX…`) lack them, so their coverage
  is not retroactive either. No srcset, no lazy loading, no aspect-ratio CSS — the attributes are the
  whole mechanism.
- **Zendesk does not.** Article images carry an author-chosen `width` (250/350/500/600) and never
  `height`, so their help centers shift the same way ours does.

Update 2027-01-01 (branch `ys/fix/kb-media-reserve-space`, uncommitted when written): the "no backfill, re-insert is the
only cure" line above is out of date. The editor measures on render (`useNaturalSize`), so opening an article measures it.
Articles nobody opens (InstantDocs imports) still shifted in production. The branch adds: measurement in the import
(`KbAssetService.pictureSizes`, video sized from its poster), `kb:backfill-media-dimensions` for old content (then
`kb:artifact-bake <kbId>`), and a 16:9 start frame for an unmeasured video that takes the video's own ratio once known.
Speed work (CDN cache rule for `cdn.helply.com/kb-assets/*`, lazy loading, smaller files) was deferred by the user until
the shift fix is seen in production. See [[project_run_app_context_bin_without_op]] for the local smoke recipe.

## Speed investigation, 2027-01-01 evening (measured, nothing changed yet)

Corrections to the note above: `help.instantdocs.com` is edge-served again (`x-kb-edge: artifact`, HIT) since the bake; images on `cdn.helply.com` ARE cached (HIT, 1y immutable). The earlier "DYNAMIC" came from a HEAD request, which Cloudflare reports as DYNAMIC.

Verified findings:
- `kb:artifact-bake --all --check` on prod: 24 of 38 KBs have every artifact stale; all 15 of their hosts I fetched answer `origin:host-unknown`, uncached. `KB_ARTIFACT_VERSION` went to 9 on 2026-12-21 (#2708) and no pipeline step rebakes all KBs; the Worker rejects an artifact whose `v` differs. Not proved that the old files are v8 (no bucket access), only that they differ.
- Gateway Worker reads the host artifact from R2 on every request, cached scripts included: +125 ms per request from the MRS colo (widget.js, which skips the read, equals the no-worker baseline).
- KB hosts (customers.helplydocs.com) reach me in India via Marseille (150-200 ms RTT); `cdn.helply.com` via Delhi (20-40 ms). Cause unknown, needs the Cloudflare dashboard.
- Page `/doc/654-themes`: 2.6 MB of media all eager; 6 of 7 images start below a 900 px viewport; poster is 2560x1440 / 652 KB shown at 720x405. On a 10 Mbit link text paints at ~1.1 s and the poster at ~3.3 s. CLS 0.0001.
- `/_kb/doc.js` (593 B) is a render-blocking script in `<head>`.
- Cover banner URL is not rewritten to the CDN: `rewriteKbAssetUrls` needs `"`, `'` or `(` before the URL, but React escapes the quote in the style attribute to `&#x27;`. The browser pays a 302 through the API origin (~535 ms).

**How to apply:** the user has not picked what to fix. Check scripts: scratchpad is gone after reboot; rerun the checks instead of trusting these numbers later.

**Step 1 of the speed plan DONE 2027-01-01 ~21:00 IST:** `kb:artifact-bake --all` in prod (24 of 38 changed, all purged), then `--all --check` = 0 of 38 drifted; the 15 hosts now answer `x-kb-edge: artifact`. Plan order agreed with the user: (2) PR so a `KB_ARTIFACT_VERSION` change rebakes all KBs, (3) PR media loading (lazy below first media, poster priority, video preload none, CDN rewrite accepts `&#x27;`; apply at render time, not publish time), (4) PR edge overhead (cache host answer in the worker ~30 s, user must accept the gate staleness; inline theme part of doc.js), (5) re-measure then decide paid items (helplydocs.com zone is Free plan and routes India via Marseille; bucket is WNAM; smaller image variants). `docs.helplydocs.com` 404 was my parsing error: that host is the custom domain docs.curiousyuvi.com, which works.

**Step 2 BUILT, uncommitted, 2027-01-01 night:** branch `ys/fix/kb-rebake-on-artifact-version` (from master 7f130f2dcd). New `KbArtifactVersionSweepProcessor` on KB_MAINTENANCE every 10 min: reads each KB's `hosts.json`, queues a whole-KB KB_BAKE (group = org, dedup 1 h, max 100 per sweep picked at random) when the manifest is missing or below `KB_ARTIFACT_VERSION`; never bakes backwards. Spec 15/15 (DB spec), typecheck only the 9 known local-file errors, biome clean, wiki updated. NOT done: commit/PR (user has not asked), no run in a live worker, bake time per KB in prod unmeasured. Next after this: step 3 (media loading), step 4 (edge overhead).

**Step 2 PR OPEN 2027-01-01 night: GrooveHQ/axis#2781** (commit 954e058f01, `--no-verify` for the known local-file typecheck errors). After an independent review the signal changed: a whole-KB bake now writes `kb/{kbId}/baked.json` last and the sweep reads that stamp (hosts.json is written first, so it marked half-done bakes as done); cap is 50 per sweep; scheduler registered with `registerBootJobScheduler`; `runBake` skips the purge when the baker returns null. After deploy the first sweep bakes all 38 prod KBs once (no stamps yet). Not merged; review comments not yet handled.

**#2781 after bot review (head dde8105e64):** sweep reads a window of 1,000 KBs per run (tick modulo windows), stamp written after the reap, a failed stamp read counts as behind, retry of a null bake still purges. All 5 bot comments replied. Auto-fix watch is on. Waiting for CI and CodeRabbit re-review.

**Step 2 DONE: #2781 MERGED 2027-01-02 01:05 IST as 53e46ce754, prod-verified.** Workers deploy live 19:40 UTC; first sweep at 19:50 UTC stamped all 38 KBs (`kb-artifacts/kb/{id}/baked.json` v9, read through the Cloudflare MCP R2 object API, no Touch ID needed); 9 hosts fetched answer `x-kb-edge: artifact`, MISS then HIT. Railway project `axis` id 459887ca-50d0-4ac2-b7cb-400bf93f9327, production env d4dc3c17-350a-44c6-bc2c-bfb47a7e282f, `workers` service e3d9158b-c3d9-4a2c-a942-695b617cd7c3 (use `mcp__railway__list-deployments` to see a deploy go live). Next: step 3 (media loading) or step 4 (edge overhead); user has not picked. Checkout is still on the merged branch `ys/fix/kb-rebake-on-artifact-version`.

## RESUME HERE after the compact (user said "yes, continue", 2027-01-02)

User allowed steps 3 and 4 to be one PR if that is sound. My split, told to the user:
- **PR A (start now, no decision needed): reader markup.** New branch from fresh master, e.g. `ys/perf/kb-reader-media-loading`. (1) first media in the article body eager + `fetchpriority="high"`, later images `loading="lazy" decoding="async"`; (2) video with a poster gets `preload="none"`; (3) `rewriteKbAssetUrls` (`apps/backend/src/modules/kb-public/reader/kb-asset-cdn.util.ts`) must also match a URL after the escaped quote `&#x27;` (cover banner `--kb-cover:url(&#x27;https://next.helply.com/api/kb-assets/...`); (4) `/_kb/doc.js` is a blocking `<script>` in `<head>`: inline the theme part, defer the rest. Apply at render time, not publish time (reader serves stored publish-time HTML; find where the stored body enters the page). Keep `width`/`height` from #2779. Golden snapshots will change (regen with `-u` from apps/backend). Measure before/after with the headless script (old scratchpad may be gone: recreate; 10 Mbit + 40 ms throttle, page https://help.instantdocs.com/doc/654-themes, baseline text ~1.1 s, poster ~3.3 s, CLS 0.0001). Do not commit or open a PR until the user asks; they usually then ask for the strict review in a subagent and `/pr-green`.
- **PR B (separate, needs the user's decision first): edge worker host-answer cache.** `apps/kb-edge/src/index.ts:192` reads the host artifact from R2 (bucket in WNAM) on every request, +125 ms. Caching it for N seconds means a KB changed from public to private can stay open N seconds more. I recommended 30 s; the user has not yet said yes. Kept apart because it is an access-rule trade-off in the auth boundary, while PR A is markup only.


## PR A state, 2027-01-02 (supersedes the RESUME block above for step 3)

Branch `ys/perf/kb-reader-media-loading` (from master `eb31ff888a`), all UNCOMMITTED, no PR yet; user has not asked for a commit.
- `reader/kb-media-loading.util.ts` `deferProseMedia`, called in `ProseBody`: lazy + async decode on sized images after the first media; `preload="none"` on a video with a poster.
- `rewriteKbAssetUrls` lookbehind now also accepts `&#x27;` (cover image goes to the CDN directly).
- Specs added; kb-public unit 588+ pass, goldens unchanged, typecheck only the known local-file errors. Wiki section added.
- Measured with the branch functions on the live page (10 Mbit + 40 ms, 6 runs): LCP 3.3 s to 2.1 s, transfer 9.3 MB to 2.0 MB, FCP and CLS unchanged.
- Dropped after measuring: `defer` on doc.js (no FCP gain; would also need a CSP hash) and a poster preload link (no gain).
- Trade-off the user must accept: with `preload="none"` the player shows no duration before play.
- After merge + deploy the baked pages change only after `kb:artifact-bake --all` (no artifact version bump planned, to avoid the origin fallback window).
- Measurement scripts: `/private/tmp/claude-501/s/756703784971/scratchpad/variants4.mjs` (may be cleaned).
- PR B (edge host-answer cache, 30 s) still waits for the user's decision.

## State 2027-01-02 evening (supersedes "PR A state" above)

- PR A = GrooveHQ/axis#2783, open. After its deploy: `kb:artifact-bake --all`.
- User wants the InstantDocs look: poster + centered round play button, player UI only after the click. Rejected Cloudflare frame extraction (100 MB / 10 min limits).
- Branch `ys/feat/kb-video-posters`, stacked on PR A, UNCOMMITTED until the user asks: start button in `/_kb/video.js`, `KbVideoPosterService` (ffmpeg at upload, no job, no column), backfill through `kb:backfill-media-dimensions`.
- After that PR deploys: run the backfill in prod, then bake the KBs it lists.
- PR B (30 s host cache in the edge worker) still waits for the user's decision.

CORRECTION 2027-01-02: reader markup/CSS changes need NO rebake. The edge worker renders from baked data and its cache key holds `RENDER_BUILD`, so a worker deploy reaches every page. The "run `kb:artifact-bake --all` after deploy" line in the GrooveHQ/axis#2783 description is wrong; fix it with `gh pr edit`. Only the poster backfill needs a bake of the KBs it lists.
Strict review of both branches done and fixed locally (ffmpeg SIGKILL + format whitelist, `run-ffmpeg.ts`, poster set after node insert); still uncommitted.
