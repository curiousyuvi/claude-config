---
name: feedback_sentry_instantdocs_only
description: "Sentry triage from this repo covers only the instantdocs project; never change axis or other projects' issues"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 38b04050-d873-4be5-9572-de58582a0933
  modified: 2026-12-21T11:24:45.618Z
---

When the user asks to review or clean up Sentry (org `helply`), look at and change only issues in the `instantdocs` project. Do not archive, resolve, or otherwise touch `axis`, `groove`, `helply`, `knowledge-gap` or other projects, even if the request says "all issues".

**Why:** On 2026-12-21 I archived 17 axis issues during a "look at all Sentry issues" request; the user stopped me ("I only want to look into instantdocs things, not touch other things") and I had to revert them.

**How to apply:** Pass `projectSlugOrId: "instantdocs"` on Sentry searches and only update INSTANTDOCS-* issues. Mention other projects only if asked. Related: [[reference_sentry_api_via_cli_token]].
