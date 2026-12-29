---
name: project-help-instantdocs-on-axis
description: "help.instantdocs.com is an Axis KB behind Cloudflare, not served by the instantdocs Vercel app; don't use it to test instantdocs KB behavior"
metadata:
  node_type: memory
  type: project
  originSessionId: 5d8b88b9-eb07-47d8-b94c-8a654fbf791f
  modified: 2026-12-29T13:41:17.396Z
---

help.instantdocs.com is a knowledge base on Axis (the newer product), behind Cloudflare. It is not served by the instantdocs Vercel project, even though `checkIsCustomDomain` in src/helper/middleware.ts still special-cases it. Its `/api/*` paths return Cloudflare 404s. (User confirmed 2026-12-29.)

**Why:** curl checks against it say nothing about instantdocs code or deploys.

**How to apply:** for post-deploy or KB-host tests of instantdocs, use a Vercel-served KB (a customer custom domain whose response has `server: Vercel`, or a `*.instantdocsbase.com` tenant subdomain). Related: [[project-dual-mode-workspaces]].
