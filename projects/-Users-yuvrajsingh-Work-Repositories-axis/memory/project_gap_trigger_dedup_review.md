---
name: project-gap-trigger-dedup-review
description: "2026-12-08 review for Tirth of changelog + GitHub PR gap triggers and cross-source dedup; findings given, nothing built yet"
metadata:
  node_type: memory
  type: project
  originSessionId: d3da3657-c365-4f13-9dbf-2949f7aa4d18
  modified: 2026-12-08T18:21:19.924Z
---

Tirth asked (2026-12-08) how the changelog trigger works with GitHub code reading, and that gap triggers from different sources (changelog, merged PRs, later tickets) must not open duplicate gaps.

Findings given in chat, nothing built yet: changelog scan never reads code; cross-source dedup is only block-hash overlap in `KnowledgeGapWriter.record`; `gap.release` is a single FK (second trigger is not recorded); a newer release merged into a drafted gap is dropped (stale fix); dismissed gaps are not checked; `fixedSinceEvidence` skips change-driven verdicts; changelog re-scrapes linked pages of known entries nightly; UI says changelog finds "new features" but the scan never opens missing-article gaps.

**Why:** next session may be asked to build the fixes.
**How to apply:** re-check these against the code before building; the user decides the order.
