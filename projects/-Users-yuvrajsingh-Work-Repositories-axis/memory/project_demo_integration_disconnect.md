---
name: project-demo-integration-disconnect
description: AXIS-5E demo workspace disconnect fix, PR 2773 merged 2026-12-29; the post-deploy production check is still open
metadata:
  type: project
---

PR GrooveHQ/axis#2773 merged 2026-12-29 16:37 UTC (822b5ad203). Remote Albato deletes are skipped for a demo workspace.

**Why:** disconnecting the seeded HubSpot, Pipedrive, Salesforce and Linear on production left soft-deleted rows whose purge jobs failed (Sentry AXIS-5E).

**How to apply:** checked on production 2026-12-29 17:30 UTC: the 17:00 scan ran the three CRM purges on 822b5ad203 with no failure and no new AXIS-5E event. Still open: Linear job 39163 on external_issues failed attempt 6 of 9 at 16:17 UTC, before the deploy. Its next retry is about 22:17 UTC the same day and should succeed. Slack `remove()` probably has the same gap (code read only, not reproduced), proposed as a separate session.
