---
name: project-gap-trigger-dedup-review
description: Changelog code check + cross-source gap dedup: PR GrooveHQ/axis#2509 open, Auto-fix loop on
metadata:
  type: project
---

PR https://github.com/GrooveHQ/axis/pull/2509 (branch ys/fix/gap-trigger-dedup, worktree ../axis-gap-triggers),
opened 2026-12-09, commit 7bbbe10cd on top of origin/master 17381a4da. Auto-fix monitor is on.

State at open: all thermo review findings fixed; migration Migration20261209095901 (link table + backfill,
pictures_requested_at, 'changelog' run kind) tested up/down/up, no drift; 939 tests in affected suites pass;
typecheck + biome clean. firstReleases is one Kysely distinct-on query (two findOne calls tripped the N+1 test guard).

NEXT: the fix loop for CI, CodeRabbit (read every review incl. outside-diff, then `@coderabbitai review`, never
force-resolve) and Sonar until green. Evals NOT run: user declined the eval question; ask again with cost before
any eval. Web label screenshot is the user's to take.

Related: [[project-knowledge-gaps-feature]]

2026-12-09 d0e37ef48: per Sonar, knowledge_gaps.release_id is KEPT (entity prop `legacyRelease`, unused) for one
release. FOLLOW-UP PR after deploy: re-run the link backfill (on conflict do nothing), then drop the column + prop.

2026-12-09: USER ASKED ME TO REMEMBER: open the follow-up PR once #2509 is merged AND deployed to production.
Follow-up = (1) migration: re-run `insert into knowledge_gap_release_links (org_id, gap_id, release_id, created_at,
updated_at) select org_id, id, release_id, created_at, created_at from knowledge_gaps where release_id is not null
on conflict do nothing`, then drop knowledge_gaps.release_id (generate via migration:create after removing the
`legacyRelease` prop from knowledge-gap.entity.ts, then add the insert before the drop); (2) update the wiki line
in system-knowledge-gaps.md about legacyRelease. Bring it up at the start of the next session on this work.
E2E test (2026-12-09) passed on a DB copy; axis_e2e dropped, nothing left over.

2026-12-10: #2509 MERGED (906620b5e) and deploying. Follow-up PR OPENED: https://github.com/GrooveHQ/axis/pull/2524
(branch ys/fix/drop-gap-release-id, commit ddfc10ace, Migration20261209210608). MERGE ONLY after #2509 is fully deployed.

2026-12-10: #2524 (drop release_id) MERGED too. This work is DONE; nothing left except optional evals of the new prompts.
