---
name: project-github-shared-install
description: "One GitHub install shared by several Helply workspaces: rule 1 chosen 2026-12-03, PR GrooveHQ/axis#2408 open (f44ed29d8); includes the pull_request.closed routing fix"
metadata:
  node_type: memory
  type: project
  originSessionId: 2faec606-0b0e-427f-99d0-2ae167fe7b2b
  modified: 2026-12-03T14:58:39.863Z
---

Started 2026-12-03. Customer case: two products' repos in one GitHub org, one Helply workspace per product. GitHub allows one install of an app per account (confirmed with a real prod callback on 2026-12-01: `setup_action=update` + existing `installation_id`, refused only by our own `account_taken` check).

Decisions (user, 2026-12-03):
- Option 1: many workspaces share one install, each keeps its own connection row, repos, links.
- Rule 1 for who may attach another workspace: the recorded installer/approved requester, OR a member holding `knowledge_base.manage_code_sources` in a workspace already live on the install. Repo admin filtering (rule 2) and org-owner check ("Members: read") were rejected.
- The pull_request routing bug goes in the SAME PR (user chose "big PR"). Prod proof: 58 `pull_request.closed` deliveries in 7 days, all routing_target none; the merged-PR code check never started.
- Finish connecting stays unchanged on purpose (held installs still skipped; sharing goes through Connect).

Verified facts: installation tokens of one install share one rate-limit counter (tested 2026-12-03 with the Dev app `helply-development`, install 188638785 on GrooveHQ, still installed). Dev app had 0 installs before the user reinstalled it.

Built (uncommitted, branch `ys/feat/github-shared-install` off origin/master 43b6a3905): migration `Migration20261203134932_GithubSharedInstall` (drops the two partial unique indexes), lifecycle `claim(…, announced)`/`detach`/`otherLiveOrgs`, fan-out intake via `WebhookFanoutIntakeService`, `WebhookEventProcessor.processWebhookEventDelivery`, `sharedInstall` on the overview, web copy, wiki. Unit + DB tests green.

2026-12-03 strict review (fresh subagent) found 10 genuine issues, all fixed: install-scoped advisory lock (`lockGithubInstall`, shared `advisoryLock`) in `leave` and `bind`; bind re-reads the install from GitHub under the lock; `leave` uninstalls inside its transaction; `claim(orgId, installationId, claimant, installer): boolean` and the callback decides REINSTALL vs `awaitConfirmation`; `GithubManagerAuthority.holds`; one `liveOrgIdsOn` helper; split ROUTED_ACTIONS; org-keyed authority mock; forced race test proven to fail without the lock. Left as follow-up: Slack processor keeps its own delivery lifecycle copy (could use `processWebhookEventDelivery` after merge).

LIVE TEST PASSED 2026-12-03 (local, Dev app): CSES Check + new workspace "Second" both bound to install 188663353; one installation_repositories.removed event made 2 deliveries, both completed; disconnecting CSES Check kept the GitHub install, disconnecting Second uninstalled it (Dev app now has 0 installs). Never use the local Seed org for GitHub tests: it holds a fake kroto-learn connection (install 1) for evals, and connecting another account would delete it. The user's other dev server runs from ~/Work/Repositories2/axis and owns the callback hostnames; it must be stopped (ask) before a live test here. Migration20261203134932_GithubSharedInstall is applied to the local `axis` DB.

2026-12-03: committed f44ed29d8 and opened GrooveHQ/axis#2408 (user said "go ahead"). PR body says screenshots of the two text changes (shared Disconnect dialog, account_taken toast) are owed.

2026-12-03: #2408 MERGED and deployed (ec2169dfc). PROD VERIFIED: merging kroto-learn/instantdocs#2687 (bulk publish copy) routed pull_request.closed, ran pull_request_merged + code agent, review opened 0 gaps (log "Code review of 1 pull request(s) opened 0 gap(s)"), no errors. Left: tell the 2026-12-01 customer to retry Connect; same-ms waits edge; Slack processor follow-up.

**Why:** customers with several products in one GitHub org need each product's workspace connected.
**How to apply:** do not re-ask the settled points above. Related: [[project-github-integration-plan]].
