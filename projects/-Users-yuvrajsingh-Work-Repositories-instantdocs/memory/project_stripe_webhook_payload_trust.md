---
name: project-stripe-webhook-payload-trust
description: "Stripe subscription handlers trust the event payload, and prod has fake paid workspaces; the user said not to pursue either (2026-12-31)"
metadata:
  node_type: memory
  type: project
  originSessionId: edac4575-652e-44ac-9afc-f6a2fbd321db
  modified: 2026-12-31T12:34:49.596Z
---

`handleStripeSubscriptionStatusUpdate` (src/server/helper/subscription.ts) uses the event payload's `items`, `status` and `customer` instead of the subscription it fetches from Stripe. On 2026-12-31 the user said not to worry about this. They also said not to match paid workspaces in the DB against Stripe: they put fake test data into production themselves, so mismatches are expected. Example: PRO workspace cmxhmudxm00014440j8egdml7 has no Stripe link.

**Why:** the user decided it, after the Dec 2026 secret rotation and a partial audit.

**How to apply:** do not raise the payload-trust hardening or a DB-vs-Stripe billing audit again unless the user asks. Separately, never run the Stripe CLI once per object: every live call raises a macOS keychain prompt, so use a few list calls.
