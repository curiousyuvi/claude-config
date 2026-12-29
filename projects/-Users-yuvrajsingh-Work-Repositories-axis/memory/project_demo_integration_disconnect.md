---
name: project-demo-integration-disconnect
description: AXIS-5E demo workspace disconnect fix, PR 2773 merged 2026-12-29; the post-deploy production check is still open
metadata:
  type: project
---

PR GrooveHQ/axis#2773 merged 2026-12-29 16:37 UTC (822b5ad203). Remote Albato deletes are skipped for a demo workspace.

**Why:** disconnecting the seeded HubSpot, Pipedrive, Salesforce and Linear on production left soft-deleted rows whose purge jobs failed (Sentry AXIS-5E).

**How to apply:** still to verify after the deploy: the hourly CRM scan clears the three CRM rows with no new AXIS-5E event. Linear has no scan: job 39163 on the external_issues queue makes its last retry about 2026-12-31 10:15 UTC, then needs a manual retry. Slack `remove()` probably has the same gap (code read only, not reproduced), proposed as a separate session.
