---
name: pr-green-skill
description: Local-only Axis skill /pr-green that runs the "fix CI, CodeRabbit and Sonar until the PR is ready" loop
metadata:
  type: reference
---

The user asked (2027-01-01) for a skill for the loop they request on most Axis PRs: fix failing CI checks, CodeRabbit findings and Sonar findings until the PR is ready to merge. It lives at `.claude/skills/pr-green/SKILL.md` in the axis checkout. `.claude/` is gitignored there, so it is local only; the user said not to push it to git anywhere, so do not copy it into `~/.claude/skills` (that folder is synced to the claude-config repo).

**How to apply:** when the user asks for that loop on an Axis PR, invoke `/pr-green` instead of re-deriving the steps. If the loop teaches a new rule, edit that file. See [[feedback_no_coderabbit_force_resolve]] and [[feedback_sonar_rules]].

`/strict-review [pr|review]` (added 2027-01-02, `.claude/skills/strict-review`): fresh-subagent thermo-nuclear review of the whole change, then fix genuine findings and test. The user asked for it because they kept typing the same request. Commits or opens a PR only with the `pr` argument.
