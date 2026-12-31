---
name: project-demo-integration-disconnect
description: AXIS-5E demo workspace disconnect fix, PR 2773 merged 2026-12-29; production verified, all four connections cleared
metadata:
  type: project
---

PR GrooveHQ/axis#2773 merged 2026-12-29 16:37 UTC (822b5ad203). Remote Albato deletes are skipped for a demo workspace.

**Why:** disconnecting the seeded HubSpot, Pipedrive, Salesforce and Linear on production left soft-deleted rows whose purge jobs failed (Sentry AXIS-5E).

**How to apply:** done. The three CRM purges completed at 2026-12-29 17:00 UTC and the Linear purge at 22:17 UTC, all on 822b5ad203, with no later AXIS-5E event. Only leftover: Slack `remove()` probably has the same gap (code read only, not reproduced), proposed as a separate session.
