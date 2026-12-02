---
name: project-app-session-check-plan
description: Replace keyword-based signed-in detection in app-capture with learned session probes; ONE PR; plan in .claude/handoffs/session-probe-plan.md
metadata:
  node_type: memory
  type: project
  originSessionId: a7fcd25c-69a3-4609-b38d-b7f6702a1df8
  modified: 2026-12-02T15:18:53.353Z
---

**MERGED 2026-12-02 22:42 UTC as 3c3d2272d (PR #2396), deploying.** Follow-up PR #2398 (branch ys/fix/session-check-renewal-race, worktree ../axis-renewal-race): renewal-refused-during-confirm race + probe-less sign-in refused when it comes back to the signed-out landing address with the same sign-in link (user chose this over requiring a probe, since apps with a backend on another site, like Supabase or Firebase, learn no probe). Possible later: narrow the query-skip rule in AppReads (it drops Next.js ?_rsc= reads; InstantDocs fell from 15 probes to 1). Post-deploy: Groove connection re-sign-in, ticket 305 run, SigNoz session-check logs.

Active as of 2026-12-02. Groove org (019edaf0-…) connection kept going "disconnected": Groove ticket 305 held a Slack email with a "Log in" link, `isSignedIn` read the valid session as signed out, `openSignInForm` clicked it, `leftTheApp` masked the real error. Logs proved the session was valid (`/oauth/token: 200`).

User rejected a narrow fix: the whole keyword/URL-regex session detection in `apps/backend/src/modules/app-capture/application/sign-in/app-sign-in.ts` must go. Approved design: a learned session probe (GET that succeeds with session, 401/403/redirect without), request mode (cookie apps) or observed mode (bearer apps), three answers SIGNED_IN / SIGNED_OUT / UNKNOWN, stored sign-in address, new `sessionCheck` jsonb column.

Local spike (`apps/backend/bin/session-probe-spike.local.ts`, output `~/.cache/session-probe-spike/results.txt`) found probes on Groove (7, observed), Helply (34, request), InstantDocs (15, request).

**Why:** keyword rules read customer data and have only two answers, so they mark live sessions dead.

**State 2026-12-03:** session check built + sandbox-tested on 3 apps; in-place mid-run re-login (design approved) mostly built; resume from "Re-login in place: BUILD STATE" at the end of the handoff plan.

**Earlier state 2026-12-02 evening:** BUILT in working tree, uncommitted, all specs green; see "Build state" at the end of the handoff plan. Next: sandbox sign-ins on the 3 apps, eval (ask cost), commit (ask).

**How to apply:** user wants a SINGLE PR on `ys/fix/app-session-check`, six commits, no shadow mode. Step 0 first: confirm a request can be sent from inside the Firecrawl remote browser (CDP `Network.loadNetworkResource`, clean context, or in-page fetch), never from the backend (SSRF). Firecrawl key needs `op run` in the user's terminal tab. Ask cost approval before any eval run. Related: [[project-capture-signin-dead-hold]].
