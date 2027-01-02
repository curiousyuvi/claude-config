# Memory index

## Gap trigger dedup (done)
- [Changelog + PR triggers dedup: #2509 + follow-up #2524 MERGED 2026-12-10](project_gap_trigger_dedup_review.md) — done; evals of the new prompts never run

## Helply KB image restore (DONE 2026-12-18)
- [Helply KB images lost edit data to an MCP run; reframed on saved wallpapers, verified + baked 2026-12-18](project_helply_kb_mcp_image_restore.md) — script uncommitted in ../axis-kb-reframe; MCP tool fix still open

## KB AI edits + MCP media (done)
- [#2709 + #2710 MERGED 2026-12-21](project_kb_ai_edits_mcp_media.md) — leftovers: staging test recording, two worktrees

## Audit fixes (done)
- [Audit fixes: #2432, #2433, #2435 MERGED 2026-12-08](project_audit_fix_plan.md) — deferred races and unverified prod checks listed inside

## App session check (ACTIVE, resume here)
- [Learned session probe replaces keyword sign-in detection: ONE PR, step 0 = Firecrawl spike](project_app_session_check_plan.md) — plan in .claude/handoffs/session-probe-plan.md; PR #2396 MERGED 2026-12-02 (3c3d2272d); follow-up #2398 MERGED 2026-12-03 (c36514367); next = post-deploy checks

## GitHub shared install (ACTIVE, resume here)
- [GitHub shared install: PR GrooveHQ/axis#2408 MERGED + prod-verified 2026-12-03](project_github_shared_install.md) — includes the pull_request.closed routing fix

## Knowledge gaps article-edits redesign (ACTIVE, resume here)
- [Gap fixes: #2288, #2292, GitHub PR #2295 merged; NEXT = note-plan middle-path PR](project_gap_edit_screenshots_regression.md) — resume from the last NEXT block inside (rethink first)
- [Cleanup PR #2245 MERGED; prod GitHub testing next](project_gap_legacy_cleanup_pr.md) — prod GitHub App public since 2026-11-23; PR replay bin script offered
- [Gap redesign: whole-article block edits, no sections (ACTIVE, resume here)](project_gap_article_edits_redesign.md) — user approved 2026-11-20; plan + 12-step build order + 2 open questions inside; goes into PR #2181

## KB edge render redesign (ACTIVE, resume here)
- [Bake data, render at the edge — full handoff](project_kb_edge_render_redesign.md) — spike passed (171 KB gzip, 0.4–53 ms/render); next: strict plan review, then ONE PR on ys/fix/kb-template-rebake-on-deploy

## KB settings preview redesign (NEXT, resume here)
- [Preview mode dialog with side settings](project_kb_settings_preview_redesign.md) — PR #1683 open (ys/feat/kb-settings-preview-mode)

## KB settings live preview (merged)
- [Settings live preview + /search removal](project_kb_settings_live_preview.md) — PR #1648 MERGED

## Recorder apps (active)
- [Helply recorder repos + axis API contract](project_helply_recorder_repos.md) — GrooveHQ/helply-recorder-{extension,app}, R2 update bucket, /recorder/* endpoints pending in axis
- [Windows signing = `smctl sign --simple`](project_windows_signing_keylocker.md) — signtool/KSP path never works; cert expires 28 Jan 2027

## Who I am
- [Timezone is IST, UTC+5:30](user_timezone_ist.md) — report times in IST; logs/Railway/GitHub are UTC, convert first

## How I work (feedback)
- [Ask before ANY eval run, with a cost estimate](feedback_ask_before_any_eval_run.md) — user decides; use --no-grader/--only for A/B
- [Run `op` myself via the terminal tab, user approves with Touch ID](feedback_op_commands_user_runs.md) — changed 2026-11-15; ask first, never print secrets
- [Never attribute AI as author anywhere](feedback_no_claude_author.md)
- [Always run prose through the humanizer skill](feedback_always_use_humanizer_skill.md) — PRs, reviews, docs, PDFs; draft then humanize
- [Never commit/push/merge without explicit permission](feedback_no_git_writes_without_permission.md) — finish + run checks, then stop
- [Local /pr-green and /strict-review skills for Axis](reference_pr_green_skill.md) — `.claude/skills/`, gitignored; never copy into ~/.claude/skills
- [Never force-resolve CodeRabbit](feedback_no_coderabbit_force_resolve.md) — read every review incl. outside-diff section, fix, then `@coderabbitai review`
- [Never visually verify UI myself](feedback_no_visual_verification.md) — user does the looking; measuring via headless browser is fine
- [Minimum comments in code, usually zero](feedback_minimal_comments.md)
- [Comment budget is hook-enforced](feedback_comment_budget_hook.md) — PreToolUse guard re-injects the rule
- [Branch names prefixed ys/](feedback_branch_naming.md) — `ys/feat/<slug>`
- [Backend tests NEVER with DB_NAME=axis](feedback_backend_tests_never_dev_db_name.md) — test setup DROPs its base DB; wiped the dev DB twice
- [Run pnpm check + typecheck after significant changes](feedback_run_lint_typecheck.md) — note pre-existing failures, don't fix silently
- [Run diff-based gates AFTER committing](feedback_diff_checks_after_commit.md) — react-doctor/Sonar diff committed refs, not working tree
- [Never reference instantdocs code as precedent](feedback_no_instantdocs_precedent.md) — "precedent" = GrooveHQ repos; report what I checked
- [Refactors must be zero-regression, proven by me](feedback_refactor_no_regressions.md)
- [Check library options before hand-rolling](feedback_prefer_library_options.md) — read the `.d.ts` first
- [No magic-string enums](feedback_no_magic_string_enums.md) — `as const` companions, compare via named members
- [No arbitrary [Npx] Tailwind values](feedback_tailwind_no_arbitrary_px.md) — px/4 scale or named token
- [Revert a migration BEFORE regenerating it](feedback_never_delete_applied_migration.md) — deleting an applied migration file breaks down/up
- [SonarCloud rules that fire here](feedback_sonar_rules.md) — Maintainability gates too; fetch findings via check-run annotations API
- [Query production SigNoz from a session](project_signoz_api_access.md) — key via `pbpaste > ~/.config/signoz/api-key` (Service Accounts, Viewer, 1 day); header SIGNOZ-API-KEY; v3 autocomplete + v4 query_range work, v1 dashboards/metrics do not
- [Sonar API token lives in ~/.claude.json](project_sonar_api_token_and_duplication.md) — use it when MCP tools won't load; duplication needs the measures API, not annotations
- ["instantdocs project" = standalone repo](feedback_instantdocs_project_reference.md) — internal KB search there, not the axis connector

## KB caching / R2 Worker plan (active)
- [KB access & publishing task (active planning)](project_kb_access_publishing_task.md) — Authenticated mode + per-article access; Review & Publish OUT of scope; no contact auth exists yet; bake-reap merge is a prerequisite; DECIDED: rip out KbGuest completely first (standalone cleanup PR)
- [Edge architecture AS SHIPPED — read this first](project_kb_edge_current_state.md) — slices 1-7; public pages ARE edge-cached (24h + purgeTags); JS/SEO/redirects/embed now edge too; Redis gone
- [Public KB page cache headers](project_kb_public_page_cache_headers.md) — `max-age=30, s-maxage=86400`; SWR was built then deliberately removed, don't re-add without reading why
- [Published KB caching = R2 + route Worker (LOCKED, corrected 2026-08-08)](project_kb_published_r2_worker_caching.md) — work order in repo-root `KB-CACHING-IMPLEMENTATION-HANDOFF.md`; 11 proposal defects logged; Option A (ctx.props) chosen
- [Reader composes via template + parts — slice 1 DONE](project_kb_reader_template_parts_split.md) — render once then split; React 19 hoists head tags so head slot needs `<meta>` sentinels; goldens stayed green through that bug, only the invariance test caught it
- [KB artifact bake pipeline — slice 2 DONE](project_kb_artifact_bake_pipeline.md) — 664 pages baked on dev DB, reconciler clean; one streaming builder for bake+reconcile; artifact keys are an auth boundary (no percent decoding, no `//` collapse)
- [A re-bake never deletes orphans](project_kb_bake_never_deletes_orphans.md) — FIXED on `ys/feat/kb-edge-static-surface` (unmerged); until then unpublished routes keep serving
- [KB edge static surface](project_kb_edge_static_surface.md) — every host baked, robots/sitemap + reader JS from R2; artifact v4
- [Gated KBs at edge + Redis removal — slices 5/6 LOCKED plan](project_kb_gated_edge_and_redis_removal.md) — gates split by need (IP/pw pure edge, member = cached backend recheck); host artifact written FIRST; Redis kept only for host resolving + rate limits
- [Published KB reader serves STORED publish-time HTML](project_kb_reader_serves_stored_html.md) — re-publish to see renderer changes
- [.kb-prose is white-space: pre-wrap](project_kb_prose_prewrap_invariant.md) — keep HTML minified everywhere
- [Reader CSS edits break 12 golden snapshots](project_kb_prose_css_golden_snapshot.md) — regen with `-u` from apps/backend only when intentional
- [Connected KB cards = per-node Redis meta cache](project_kb_connected_card_node_meta_cache.md) — placeholder + read-time rewrite
- [KB custom domains = Cloudflare for SaaS design](project_kb_custom_domains_design.md) — resolver seam, provider port, PSL parsing

## KB features / designs
- [Recorder snapshots plan (ACTIVE, step 1 started 2026-09-21)](project_recorder_snapshots_plan.md) — Remotion local render at save; build order + open questions; PDF in ~/Downloads
- [Snapshot rendering on Remotion Lambda + observability: DONE end to end, 6 SigNoz alert rules live (2026-09-30)](project_snapshot_render_lambda_migration.md) — separate `remotion/` TF root incl. replication; sites CLI-deployed; replica backfill gotchas inside
- [SigNoz collector CANNOT read CloudWatch: its receiver is a stub](project_signoz_cloudwatch_receiver_stub.md) — poll from `ops/signoz/cloudwatch` (otel-contrib 0.153.0); prove emission with a fake key + 403; heartbeat on AWS/Usage CallCount
- [Remotion Lambda sizing: 2048MB kills the compositor](project_remotion_lambda_sizing.md) — prod is mem10240/disk10240/900s; the "disk space is low" hint is boilerplate; read CloudWatch
- [Local snapshot rendering needs a real recordings bucket](project_local_snapshot_render_needs_public_bucket.md) — RECORDINGS_BUCKET_* in .env.local; tunnelling MinIO does not work; .env.local gets literals not op:// refs
- [KB collaborative editing = own KbYjsPlugin (@slate-yjs/core) over custom Ably provider](project_kb_collab_editing_architecture.md) — collabState bytea, kbcollab:* publish-only channel, extendEditor is a config prop, peersMustRefetch rule, homepage version:null
- [KB Review & Publish approval gate](project_kb_review_publish_feature.md) — approval invalidated by EDITS not consumed by publish; settings jsonb; one row per subject
- [KB reader mobile responsiveness (CSS-only @768)](project_kb_reader_responsive_mobile.md)
- [Verify KB reader offline](project_kb_reader_offline_render_verify.md) — pure KbPageRenderer fixtures, no Docker
- [KB asset GC design](project_kb_asset_gc_design.md) — Postgres-derived refs, GIN, two-phase quarantine
- [KB article pre-publish preview](project_kb_article_prepublish_preview.md) — authed app-origin route, RenderContext.preview
- [Ticket KB panel = published-only](project_kb_panel_published_only.md)
- [KB custom homepage = publishable Plate doc](project_kb_custom_homepage_design.md)
- [Shared KB translation-panel + publish-popover helpers](project_kb_translation_publish_shared_helpers.md) — compare Plate docs with plateContentDiffers, never JSON.stringify
- [YouTube Error 153 = iframe referrerpolicy](project_kb_youtube_error153_referrer.md) — strict-origin-when-cross-origin in both files
- [KB "HTML" block = sandboxed srcdoc iframe](project_kb_html_block_design.md)
- [KB embeds unified: one iframe path](project_kb_embed_unified_architecture.md) — provider URLs must be Embed nodes (KbVideoToEmbedKit)
- [KB interlink durability = id references](project_kb_interlink_durability.md) — resolve at write/publish, no slug-redirect reliance
- [KB markdown export: managed vs hand-rolled](project_kb_markdown_serialization_managed_vs_hand_rolled.md)
- [KB enum magic-string cleanup](project_kb_enum_magic_strings_cleanup.md) — settings enums done; iconType + node type open
- [KB image/video layout shift = intrinsic dimensions](project_kb_image_layout_shift_dimensions.md) — #2779 + #2781 MERGED and prod-verified (auto rebake on artifact version change, all 38 KBs stamped 2027-01-02); speed plan steps 3 (media loading) and 4 (edge overhead) not started
- [KB asset CDN = public Tigris + unsigned immutable URLs](project_kb_asset_cdn_unsigned_urls.md) — per-object ACL by key prefix
- [KB comments architecture](project_kb_comments_architecture.md) — locked plan, @platejs/comment anchor, Ably outbox
- [KB comments panel = AppShell right-rail portal](project_kb_comments_panel_island_portal.md)
- [KB article templates](project_kb_article_templates_feature.md) — copy-not-link, client-side apply via importContent
- [Second Plate instance must drop DndKit](project_kb_second_plate_instance_dnd.md) — `kbSecondaryEditorPlugins`
- [KB editor autosave flush invariant](project_kb_editor_autosave_flush.md) — flush must await in-flight + coalesced rerun
- [KB AI agents live in src/ai/agents](project_kb_ai_agents_location.md)
- [InstantDocs→Axis KB import contract](project_kb_import_instantdocs_contract.md)
- [InstantDocs stores no published-blocks snapshot](project_instantdocs_published_body_no_blocks.md) — HTML rebuild reverted, don't retry

## Gotchas / environment
- [node from the Claude app cannot reach *.orb.local](project_node_from_claude_app_cannot_reach_orb_local.md) — EHOSTUNREACH on private IPs while nc works; run a worktree's evals on its sandbox DB: source .dev-session.env + DB_HOST=localhost (localhost:5432 is the MAIN checkout's DB)
- [Popover inside a Dialog must keep z-50](project_popover_zindex_under_dialog.md) — a lower z-* wins via tailwind-merge and hides it behind the dialog; count popper wrappers to tell "hidden" from "never opened"
- [Radix Tooltip needs its own provider](project_radix_tooltip_needs_provider.md) — no global one in apps/web; missing it blanks the subtree and looks like dead buttons
- [dns-cache broke IPv6 literal listen (EBADNAME)](project_dns_cache_ipv6_literal_listen.md) — reproduce app-only bugs with the instrumentation preload flags, not `pnpm run esm`
- [/watch skill ready with Groq key; Loom needs Whisper](project_watch_skill_loom_transcripts.md) — yt-dlp Loom subs 400; re-run on downloaded mp4 with `--detail transcript`
- [claude-config repo misses symlinked skills](project_claude_config_repo_symlinked_skills.md) — ~/.claude/skills/* mostly point into ~/.agents/skills, git stores only the link
- [Backend full suite needs streaming output](project_backend_full_suite_needs_streaming_output.md) — ~145s; redirecting only to a file gets the bg job killed at 120s
- [`--checkers` typecheck error = stale local TS 5.9 shim](project_backend_typecheck_gate_tsgo.md) — delete apps/backend/node_modules/.bin/tsc + tsserver
- [`railway variables` is not the full env](project_railway_vars_incomplete_op_run.md) — deploy also injects .env.production via op run
- [`pnpm deploy` is shadowed by pnpm](project_pnpm_run_deploy_shadowed.md) — use `pnpm run deploy` in kb-edge
- [Sonar PR gate flags pre-existing issues](project_sonar_pr_attributes_old_issues.md) — check master + git blame before "fixing"
- [SigNoz OpenSearch metrics are EMPTY: ingester elasticsearch receiver 403s every minute](project_signoz_ingester_opensearch_403.md) — since ≥26 Aug 2026; likely missing cluster:monitor perms; unfixed
- [KB edge serving is LIVE](project_kb_edge_serving_live.md) — freshness now depends on purgeTags; s-maxage=86400 is only a backstop
- [Local verify login](project_local_verify_login.md) — https://inbox.helply.localhost · your-email@example.com / password · Playwright ignoreHTTPSErrors
- [Shared schema imported by backend: bare `shared/...` sibling imports](project_shared_schema_backend_import_style.md) — strip-types won't map relative `.js`
- [OpenAPI gen needs response types re-exported from *.dto.ts](project_openapi_dto_glob.md)
- [MikroORM snapshot regen = machine drift accepted](project_mikroorm_snapshot_local_drift.md) — replica DB for clean migrations; --no-verify OK
- [migration:up from a worktree rewrites .snapshot-axis.json](project_migration_up_rewrites_snapshot.md) — check git diff --stat after; restore from base, regenerate via migration:create
- [Master pull corrupts .snapshot-axis.json](project_mikroorm_snapshot_merge_corruption.md) — rebuild deterministically from master snapshot + your tables
- [Migration Drift gate: hand-added CHECKs must be on the entity](project_migration_drift_entity_checks.md) — `checks:[...]` like note.entity
- [Generated column gotchas](project_generated_column_drift_and_ordering.md) — varchar needs `::text`; functions before schema
- [MikroORM partial-load fields type as optional](project_mikroorm_partial_load_optional_types.md) — the `?` is ORM-required
- [Backend Build red ≠ your PR: tsc heap ceiling](project_backend_build_heap_ceiling.md) — tsc needs ~2.33GB; tsgo never catches OOM
- [Raw-SQL KB deletion leaves stale reader host cache](project_kb_delete_host_cache.md) — also DEL the kbpub host key
- [KB instant/⌘K search client needs built island bundle](project_kb_search_island_build.md) — `pnpm --filter web build:kb-search`
- [register-oauth-client creates duplicate rows](project_register_oauth_client_dups.md)
- [Portless local TLS](project_portless_local_tls.md) — NODE_EXTRA_CA_CERTS=$HOME/.portless/ca.pem
- [SPA helmet CSP breaks assets in deployed envs only](project_spa_helmet_csp_deployed_only.md) — app.middleware.ts directive
- [KB editor Playwright gotchas](project_kb_editor_playwright_automation.md) — real mouse carets, ~5s autosave wait
- [`APP_ENV=production` on a bin script reads the LOCAL dev DB](project_env_database_vs_db_prefix.md) — .env.production sets DATABASE_* but the app reads DB_*; do NOT just rename (deploy runs op run, would override Railway); use `railway run`
- [Boot app-context bin script without `op`](project_run_app_context_bin_without_op.md) — DB_* + few env vars via `pnpm run esm`
- [`op run` masks short vault secrets in prose](project_op_run_masks_prose_in_bin_output.md)
- [Railway Tigris bucket object ACLs inert](project_railway_tigris_bucket_object_acl.md) — account-side toggle
- [Regenerate TanStack route tree](project_regen_tanstack_route_tree.md) — boot `pnpm exec vite` briefly
- [Replicate axis PR CI locally](project_run_axis_ci_locally.md) — 11 ci.yml jobs; OrbStack Postgres username/password
- [CI skips packages/shared tests](project_ci_skips_shared_tests.md) — put shared unit tests in the backend
- [React Doctor CI headline = whole-app baseline](project_react_doctor_ci_baseline_score.md) — the gate is the diff scan
- [Local react-doctor MUST use @latest](project_react_doctor_version.md)
- [Knowledge gaps + screenshot agent (ACTIVE)](project_knowledge_gaps_feature.md) — plan in repo-root KNOWLEDGE-GAPS-PLAN.md; me=gaps+screenshots, JJ=topics, GitHub deferred
- [Screenshot agent stuck runs: causes, PR #1954, local A/B recipe](project_capture_agent_stuck_runs.md) — count chat spans in SigNoz traces; E2E orgs locally hit the real InstantDocs app
- [Local prod snapshot of Helply + InstantDocs (ACTIVE)](project_local_prod_snapshot_workflow.md) — test #1980 locally on the prod copy, one PR at the end; login yuvraj@snapshot.test / password
- [Article review + wrong-step + planner-sees-pictures design (ACTIVE, resume here)](project_capture_article_review_design.md) — same PR as model config, build order 0,2,3,1
- [Groove signs out ~75 min after sign-in (ACTIVE, resume here)](project_capture_signin_dead_hold.md) — hold shipped in #2046; confirm root cause and fix BEFORE more Groove runs; 13 gaps held, 9 not reset
- [Unified KB block model for capture (FOLLOW-UP PR, designed)](project_capture_unified_block_model.md) — reviewer point 1 on #2026; options on kbMdxBlocks, mdast `<block>` wrap, needs full eval
- [Screenshot agent smarter plan (NEXT, resume here)](project_capture_agent_smarter_plan.md) — explore-before-write FIRST, repeat guard, perception layers, write freedom (default reversible), revise-after-capture; user wants a broader human-like plan before building
- [Gaps x Topics lifecycle + #1810 follow-ups](project_gaps_topics_lifecycle_todo.md) — JJ+Konrad approved; Konrad/JJ follow-up list inside; REMIND user to message JJ (text inside) once #1810 merges
- [Shared writer for code articles + missing gaps: fixes and eval gap work BUILT, all uncommitted; NEXT = ask cost approval and run the 3 new/failed eval sets, user test, commit (resume here)](project_code_article_shared_writer_plan.md) — state in handoff "2026-11-29 after the compact"
- [GitHub integration: PR #2349 approved, option 2 pushed (6a57894ef), all visual checks done; MERGED 2026-12-01 as fb52903d6; worktree + sandbox removed, local-only files backed up in ~/Work/Repositories/axis-local-backups/gh-integration-2026-12-01.tar.gz; NEXT = optional SigNoz duration panels (ask first)](project_github_integration_plan.md) — resume from handoff section "2026-12-01 NIGHT" in .claude/handoffs/github-integration.md
- [Eval harness (MERGED 2026-11-14, #2124)](project_eval_harness_plan.md) — self-hosted Langfuse + InstantDocs set; next is the backlog PR; typecheck with tsc not tsgo
- [Backlog PR #2126 (MERGED 2026-11-17)](project_post_eval_pr_backlog.md) — capture backlog + multi-article gap fixes; leftovers and cleanup list at the end
- [Gaps stacked branches](project_gaps_stacked_branches.md) — phase 7 on ys/feat/screenshot-agent (stacked on #1792); #1792 fixes in worktree ../axis-gaps then merge upward
- [Plain-words explainer in ~/Downloads](project_knowledge_gaps_explainer_doc.md) — update knowledge-gaps-explained.md on every feature change
- [Track JJ's Topics merges on master](feedback_track_jj_topics_merges.md) — fetch + merge master into ys/feat/knowledge-gaps before each work block/commit
- [Demo app is the UI north star for gaps](feedback_demo_app_is_ui_north_star.md) — match helply-prototype components/gaps exactly until Tirth sends Figma
- [pnpm 12 tool install leaves a placeholder bin](project_pnpm12_native_binary_placeholder.md) — ENOEXEC on pnpm switch; run its install.js, keep the _tmp folder
- [No KB article redirect feature, never build one](feedback_no_kb_redirect_feature.md) — retire/merge just unpublish
- [Use the existing review flow per article](feedback_use_existing_review_flow.md) — no design questions about review

## KB settings tools (MCP + Assist)
- [KB settings tools: #2759 MERGED 2026-12-29](project_kb_settings_tools.md) — swapped Branding hints, impersonation on wording, evals not rerun

## Demo workspace disconnect (done)
- [AXIS-5E: #2773 MERGED 2026-12-29](project_demo_integration_disconnect.md) — prod verified, all four connections cleared; leftover: likely same gap in Slack remove()
