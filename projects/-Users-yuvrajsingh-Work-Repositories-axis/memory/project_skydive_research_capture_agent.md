---
name: skydive-research-capture-agent
description: "2026-12-29 research on OpenAI Skydive vs the KB screenshot agent, with verified prod baseline numbers and the open decisions; grill round started, nothing built"
metadata:
  node_type: memory
  type: project
  originSessionId: fe6887ec-8fb2-4a69-8f78-2811631d8bab
  modified: 2026-12-29T13:16:44.341Z
---

Research done 2026-12-29 (workflow, 8 research agents + 2 fact checkers). Nothing built, no paid run made.

Skydive facts (primary sources): ChatGPT desktop mode, live screen video + voice, model is GPT-6.1 Terra in a new harness. No API, no SDK. Terra in the API has no video/audio input, no Live/Realtime endpoint; the API `computer` tool is still a screenshot loop with a batched `actions` array. OpenAI speed claims: 17x/26x reaction time, about 5x per full task. Frame rate and resolution are unpublished (the 30 fps figure is rumour).

Prod baseline for capture (current code, from 2026-12-15): about 12.3 turns and 84 s per run, about 6.9 s per turn, act model call p50 1.9 s, 1.02 tool calls per turn. No capture run hit the turn or time cap in 30 days; surveys hit the 30-turn cap in 10 of 64. Actor is only about 18% of spend; judge + review + validate (Terra) are the main cost. Mean cost about $0.046 per action. code_article slots skipped 43%; open_screen failed 24 of 36; code hint on skip averages 31.5 s and is awaited in the turn.

My recommendation (not yet agreed by the user): do not chase video input; take the harness ideas (batched actions, stable refs so act + record can share a turn, cheaper tiered judge, async code hint, more perception freedom for unnamed controls). The user's worry was "too strict": the audit found a real agent loop with about 60 code guards and 44 prompt rules; strict points are the fixed intents, named-element-only actions and no replan.

**How to apply:** start from these numbers, not the 30-day means (127 s, 17 turns), which mix two code versions. Raw results: scratchpad wf.json may be gone; rerun SigNoz queries if needed. Related: [[capture-agent-smarter-plan]], [[project-knowledge-gaps-feature]].
