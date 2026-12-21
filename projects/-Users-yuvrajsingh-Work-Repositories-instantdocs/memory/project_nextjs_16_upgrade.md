---
name: project-nextjs-16-upgrade
description: "Next.js upgrade target is 16.5.3 directly from 14.2.35 (decided 2026-12-21), driven by CVE scanner findings on hosted KBs"
metadata:
  node_type: memory
  type: project
  originSessionId: 9f649930-4d53-429b-814f-bc2f1f1eea3c
  modified: 2026-12-21T10:13:55.576Z
---

On 2026-12-21 the user chose to upgrade instantdocs from Next.js 14.2.35 straight to 16.5.3, skipping a 15.5.x stop.

**Why:** customer ticket #6354 security scanners flag the 14.x line, which no longer gets fixes; 15.5/16 do.

**How to apply:** plan and code for Next 16 semantics (no sync request APIs, Turbopack build default, no `next lint`, `revalidateTag` needs a 2nd arg). Still open for the user: middleware.ts vs proxy.ts rename in the same change, revalidateTag vs updateTag in kb-settings, fate of @xzdarcy/react-timeline-editor. Detailed findings were written to the side-session notes folder as nextjs-upgrade-plan.md.
