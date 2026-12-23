---
name: groove-to-helply-kb-migration
description: Groove customers move to Helply V2 (Axis); Yuvraj builds the Instant Docs to Axis KB tools, Matt owns the Groove ticket side
metadata:
  type: project
---

As of 2026-12-23, Tirth asked Yuvraj to build the tools and scripts for moving Groove customers to Helply V2 within about a month. The rollout style (mass, one by one, self-serve) was left open. Yuvraj had not yet talked to Matt, who owns Groove.

**Why:** the first brief assumed the ticket migration was not started. It is mostly built: GrooveHQ/Groove#14748 and GrooveHQ/axis#2555. Matt's plan is in Notion: https://app.notion.com/p/406b7d82b70780ac8230f9406ef70fd7

**How to apply:** scope Yuvraj's work to knowledge bases. The Instant Docs importer already exists in `apps/backend/src/modules/knowledge-base/application/import/` (`POST /kb-import`, one KB per call, no safe re-run). In Groove, trust `kb_knowledge_bases.migration_status`, not `migration_ended_at` (a 2018 column) and not Instant Docs' `markedCompleteOnGroove`.
