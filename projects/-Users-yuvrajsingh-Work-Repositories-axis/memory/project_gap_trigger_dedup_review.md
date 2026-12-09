---
name: project-gap-trigger-dedup-review
description: "Changelog + GitHub PR gap triggers and cross-source dedup; review findings being fixed 2026-12-09 in worktree ../axis-gap-triggers (ys/fix/gap-trigger-dedup), uncommitted, one PR"
metadata:
  node_type: memory
  type: project
  originSessionId: d3da3657-c365-4f13-9dbf-2949f7aa4d18
  modified: 2026-12-09T09:21:40.608Z
---

Tirth asked (2026-12-08) how the changelog trigger works with GitHub code reading, and that gap triggers from different sources must not open duplicate gaps. User approved ONE PR, then (2026-12-09) asked: strict review in a fresh subagent, fix genuine findings, test, run evals if needed, open the PR, then an auto-fix loop on CI / CodeRabbit / Sonar until green. That request is the user's permission to commit, push and open the PR.

Evals: user REJECTED my eval cost question (release-scan core ~$1.30 is the only existing eval touching a changed prompt; github-pr eval covers triage only). Do not run evals without a fresh yes.

Worktree `/Users/yuvrajsingh/Work/Repositories/axis-gap-triggers`, branch `ys/fix/gap-trigger-dedup` from origin/master 8c390270b. All uncommitted.

Review findings fixed so far (2026-12-09):
- Blocker: known problems keyed by stable `knownKey(gapId)` (K + last 8 hex), not list position; code-agent schemas use `storedKnownRefSchema` (nullish) so old stored runs still parse.
- One changelog router `ChangelogReleasesService` (scanPending: code check if code source on + linked repo + runner available, else text scan; review/abandoned with text fallback). Old `code-changelog.service.ts` deleted.
- Shared `CodeReleaseReviewService` (run, write findings, propose notes, mark scanned + pictures; claim/unclaim/heldUntil; one `RELEASE_CLAIM_MS`). PR review uses it. `codeSourceOn` moved to `KnowledgeGapSettingsService`.
- Picture budget moved into `GapReleasePicturesService.request` (async, per-org per-UTC-day 2, new column `knowledge_gap_releases.pictures_requested_at`), `wanted(orgId)` replaces 3 copies of flagsOutdated.
- Writer: explicit `trigger: GapTrigger` on DetectedGap, `fixedAfter` + `recentlyDismissed` with a `now`, options object for recordReleaseCorrection, "fix changed again" now widens touched_hashes and publishes outbox `knowledge_gap.fix_changed` handled by `GapOutdatedService.fixChanged` (same redraft-or-flag policy as article changes). Writer ctor now (em, OutboxService).
- Bounded release reads: `latestReleases(gapId, 5)` for drafting, `firstReleases` (first changelog + first PR) for detail, loaded in parallel.

NEXT after compact:
1. Check the background typecheck + biome result; fix remaining errors.
2. REGENERATE the migration: entity gained `picturesRequestedAt`. Migration20261208191408 was applied only on a dropped scratch DB, so delete it and restore `.snapshot-axis.json` from origin/master, then `migration:create` against a fresh scratch DB (DB_HOST=localhost, creds from ../axis/apps/backend/.env.local DB_PORT/USER/PASSWORD, DB_NAME=axis_gaptrig, run the mikro-orm CLI via `pnpm run esm ./node_modules/@mikro-orm/cli/cli.js`, not the op-wrapped script), re-add the backfill SQL (insert links from knowledge_gaps.release_id before the drop; down restores release_id from earliest link), test up/down/up + bin/check-schema-drift.ts, drop the scratch DB.
3. Run `db:entities` if entities changed, then tests: knowledge-gaps, billing, ai/telemetry, code-sources, app-capture, github, queue (never DB_NAME=axis).
4. Update wiki sections ("One change, several sources", "Changelog entries") for the router, shared review, picture budget per day, fix_changed event, keys.
5. gitnexus detect_changes, humanize the PR text (no em dashes), commit, push, open PR, bind with ccd_pr, then auto-fix loop (CI, CodeRabbit incl. outside-diff, Sonar). Screenshot of the one web label (GitHub code runs "Checked a release note against the code") is the user's to take.

**Why:** the session is being compacted mid-task.
**How to apply:** resume from NEXT; re-read changed files before editing.
