---
name: project-stripe-webhook-payload-trust
description: "Stripe subscription.created/updated handlers trust the event payload (plan, status, customer); hardening deferred by user on 2026-12-29"
metadata:
  node_type: memory
  type: project
  originSessionId: 5d8b88b9-eb07-47d8-b94c-8a654fbf791f
  modified: 2026-12-29T17:19:10.923Z
---

`handleStripeSubscriptionStatusUpdate` (src/server/helper/subscription.ts) fetches the subscription from Stripe but then uses the event payload's `items`, `status` and `customer`. With a leaked webhook secret, a forged event could set any workspace's plan. The fix is to read those fields from the fetched subscription. The user said "not now" to this hardening on 2026-12-29, after the secret rotation.

**Why:** the webhook secret may have leaked in the Dec 2026 incident. An audit on 2026-12-29 matched 39 of 48 paid workspaces to Stripe. 8 older ones were not checked (the Stripe CLI raises a keychain prompt on every call). Workspace cmxhmudxm00014440j8egdml7 is on PRO with no Stripe link, and its source is unknown.

**How to apply:** bring this up again when someone works on billing or webhooks. Batch Stripe CLI reads into a few list calls, never one call per object.
