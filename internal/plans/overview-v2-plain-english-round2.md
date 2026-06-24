---
type: plan
title: Overview V2 Plain English Round2
owner: cortex
status: queued
created: '2026-06-24T00:00:00.000Z'
local_path: ~/.claude/plans/2026-06-24-overview-v2-plain-english-pass.md
ingested_via: 'mcp:put_page'
ingested_at: '2026-06-24T14:22:00.830Z'
source_kind: 'mcp:put_page'
---

# Overview v2 — plain-English pass (round 2)

Round 1 (Your AI workers + What's working right now) shipped 2026-06-24 in
hermes-dashboard `86eeb12`. Round 2 finishes the rest of the surfaces on `/`
(overview v2) in the same voice: burning banner, goals, timeline, now-block,
agent-pulse, mcp-activity, stories, needs-you, task-detail-drawer, page header.
Includes shared-util extraction (`src/lib/humanize.ts`) so the Python `_job_label`
in `~/.hermes/cortex_port/morning_recap.py` and TS jobLabel stay in sync.

Full plan: `~/.claude/plans/2026-06-24-overview-v2-plain-english-pass.md`.

Triggered by Christian saying "ts needs to be retard maxxed" on the dashboard
screenshot — he can't read his own dashboard because every label is
operator-shorthand. After round 2, the page should be readable by a non-tech
person on his phone with zero "what does X mean" questions.
