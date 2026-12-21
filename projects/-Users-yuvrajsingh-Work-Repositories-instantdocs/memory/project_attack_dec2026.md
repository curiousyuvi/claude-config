---
name: project_attack_dec2026
description: "Dec 2026 attack (SSRF + cross-workspace IDOR) by disposable-email accounts; PR 2690 state, attacker IDs, open follow-ups"
metadata:
  node_type: memory
  type: project
  originSessionId: 38b04050-d873-4be5-9572-de58582a0933
  modified: 2026-12-21T12:30:59.070Z
---

Incident found 2026-12-21 while triaging Sentry. Attacker campaign since 2026-09-04, still active on 12-21 (new account 12:13 UTC).

**Attacker accounts:** ~66 users / 67 workspaces on disposable domains euploading.com, guerrillamailblock.com (+ guerrillamail family), ripelane.com, qmq.me, lnovic.com. Names like "QA2 Tester2", "Pentest", "Cross Test", "Probe". They route API calls through a customer custom domain (help.ethicaljobs.com.au, real customer workspace cmcg2pq1o01qha6y1nkl3zf0q) and created a KB titled "ethicaljobs". Callback infra: requestrepo.com, webhook.site, 85.239.149.27 (sslip.io). An unclear signup wave on Nov 16-18 (bonfarierzepal.com, panwhopticon.app, swiftquilldotnet.com, etc.) was not classified.

**What they hit:** SSRF via Zendesk subdomain / Confluence domain / Freshdesk domain, image re-host (imageUploadFromUrl), signup-domain website fetch, creation.regenerateTranscriptForTrim + public getTranscriptJSONFromFileUrl (tried file://, gopher://127.0.0.1:6379, 169.254.169.254, 169.254.170.2, 127.0.0.1:3000/8080/5432). All internal attempts failed (ECONNREFUSED/unsupported protocol); no evidence secrets leaked (Vercel logs only 1 day retention, Sentry samples). Confirmed cross-workspace bulk unpublish/delete/translate between their own workspaces; their bulk-publish of an ethicaljobs page failed; no customer data changed via BulkAction.

**Fix:** PR kroto-learn/instantdocs#2690, branch ys/fix/ssrf-and-tenant-isolation (commit e04357c2e). New: src/server/helper/outbound-url.ts (guarded axios/fetch, zod domain schemas), workspace-scope.ts (assertPage/Kb/CollectionInWorkspace), blocked-email.ts (ban in signIn + protectedProcedure), scripts/purge-blocked-accounts.ts (dry run; --apply deletes via deleteWorkspaceCascade). ~20 routers + save-page.ts scoped. A whole-PR strict review subagent was running when context was compacted; its findings still need fixing and pushing.

**Still open (user's call):** merge/deploy PR; run purge script after deploy only with explicit yes; getGenerationTaskPublic and getTranscriptJSONFromFileUrl still public; intra-workspace permission gaps (KG mutations open to any member, updateUserRole can grant ADMIN, removed users can edit old comments); asset S3 deletes skip CF_DOMAIN-form keys (old bug); low-impact audit items (collection moves, saveRelatedArticles, getKbPresets, deleteGuideFromGroove). Slack thread: user posted only the first two update messages.

**Access that worked:** Sentry MCP (org helply), PlanetScale MCP read-only (org rosekamallove, db kroton, branch main), Vercel MCP (team team_NeYbtzrx2gKHqMFHDPeXp1Xf, project prj_jAeWeGUyA8t2aHQgwCxC0ducdbZA; Observability Plus off, runtime logs 1 day), Railway MCP (project instantdocs-long-runner 1c9243a2-4f0e-4f00-93c1-ccbc7a5eca19; dns/flows logs). Related: [[feedback_sentry_instantdocs_only]].
