---
type: lesson
title: 2026 06 24 Shipped Day Recap
date: '2026-06-24T00:00:00.000Z'
status: closed
ingested_via: 'mcp:put_page'
ingested_at: '2026-06-24T20:07:42.210Z'
source_kind: 'mcp:put_page'
tags:
  - brain-app
  - cron-discipline
  - hermes
  - hermes-dashboard
  - karpathy
  - plain-english
---

# 2026-06-24 — shipped day recap

A high-velocity day across Hermes, brain-app, hermes-dashboard, and the cron fleet. Filed late as part of the end-of-turn write-back discipline lock-in (per skill `gbrain-write-back`, the rule Christian called out tonight: "the plans / decisions pages are broken because nothing's getting written").

## What shipped

| # | What | Where | Commit |
|---|---|---|---|
| 1 | Overview v2 plain-English round 1 (Your AI workers + What's working right now + split parallel-subagent rows) | hermes-dashboard | `86eeb12` |
| 2 | Morning recap (`~/.hermes/cortex_port/morning_recap.py`) rewritten in plain English — TL;DR headline, `_job_label()` dict, de-dupe-by-label | local | live |
| 3 | brain-guarantee-detector cron — was dumping raw JSON every 15min, now silent-on-no-news + English-when-speaking | local | live |
| 4 | brain-app CLAUDE.md karpathy-trim (318 → 80 lines, architecture moved to docs/, env to .env.example, 6 prescriptive gates added) | brain-app | PR #14 → `8ebe464` |
| 5 | brain-app constitution v1.0 → v1.1 — Rule 21 pointer fix (`see CLAUDE.md` → `see lib/ai/cite.ts + docs/architecture.md § Citation engine`) with proper proposal + archive flow | brain-app | PR #15 → `bbd21d6` |
| 6 | `~/.claude/CLAUDE.md` retrim (40 → 31 lines) | local | live |
| 7 | Overview v2 plain-English round 2 (8 surfaces + shared `humanize.ts` util mirroring Python `_job_label()`) | hermes-dashboard | PR #12 → `6800e06` |
| 8 | `karpathy-subagent-dispatch` skill (SPEC → READ → PATCH → EVAL → COMMIT → REMAINING-RISK template, ≤500 words) | skills | created |
| 9 | `cron-output-must-be-readable` skill (silent-by-default, English-when-speaking) | skills | created |
| 10 | Daily cron-readability watchdog (`1f69d3042db1`, 9am, silent unless drift) | crons | scheduled |

## Decisions made

Filed as separate pages:
- `decisions/2026-06-24-stake-words-session-sticky` — behavioral lock
- `decisions/2026-06-24-vercel-plugin-brain-app-trial` — one-week trial
- `decisions/2026-06-24-caveman-declined` — wrong voice for what we do

## Lessons captured

### The cortex symlink trap

`~/cortex/CLAUDE.md` is a symlink to `AGENTS.md`. When I tried to "fix" CLAUDE.md, the write went through the symlink and clobbered the real file. Recovered by restoring AGENTS.md from memory. **Rule logged into memory: `ls -la` before writing any `.md` — symlinks blow away the target through the link.**

### Counts ≠ state on overview pages (echoes the dashboard sweep lesson)

The pattern: a page that shows "AGENT WORKERS · HEALTH · 8/8 healthy" tells you nothing useful. The same page with "Coder — writes and runs code for you · last run succeeded 2h ago · 8/10 ok" tells you everything. Plain English is not just polish — it's the *attention signal*. Numbers without context train the eye to scroll past.

### Subagent dispatch should be split into edit-phase + ship-phase

The overview-v2-round2 dispatch ran out of API calls (50-cap) after editing 8 of 10 surfaces but before commit/build/PR/handoff. I had to pick up the last 20% manually. Lesson: dispatch the editing as one job, dispatch the shipping (build/screenshot/PR/merge) as a follow-on with the WIP branch as context. Same API budget gets you further.

### CLAUDE.md inflation is the easiest failure mode

Two CLAUDE.md trims today, both went from "trim aggressively" → "almost added new bloated sections" → "caught it, retrimmed." The discipline isn't "what should we add" — it's "what already lives somewhere else." Code is the spec for code. Docs/ is the spec for architecture. Constitution is the spec for invariants. CLAUDE.md is the spec for the *agent* — identity + bookend pattern + repo-local override + privacy. Anything else is bloat.

## Stake-words from today (logged for behavioral tuning)

- "send it" — used twice as session-sticky autopilot trigger (post stake-word-sticky lock)
- "ok send A" — explicit pick from A/B/C menu, action taken
- "ride" — used to greenlight Vercel plugin trial
- "ts needs to be retard maxxed" — translated to "every label on this page should read like a non-tech person could understand it"
- "the plans page is broken nothing has been being written same with decisions" — surfaced today's lesson; this page is the response

## Followups deferred

- Python ↔ TS jobLabel sync rule (`humanize.ts::jobLabel()` ↔ `morning_recap.py::_job_label()`) — documented in plan, needs a CI check
- 3 stale next-server processes piled up during dashboard bounce — worth understanding why `kill $(lsof -ti :4321)` didn't catch all three
- Brain-app PR #14 reviewer flagged `constitution.md` Rule 21 pointer staleness as out-of-scope — closed in PR #15

## What didn't ship

- Overview v2 round 2 final two surfaces almost slipped (needs-you-v2 + task-detail-drawer) — caught and finished
- Mcp-activity-strip had a raw-JSON leak in researcher-payload fallback — caught at screenshot review, patched before final commit
- ~10 decision/lesson pages should have landed in GBrain during the day; only the round-2 plan did. This recap is the partial backfill.
