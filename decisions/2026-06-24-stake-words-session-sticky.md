---
type: decision
title: 2026 06 24 Stake Words Session Sticky
date: '2026-06-24T00:00:00.000Z'
state: closed
holder: christian
outcome: locked
ingested_via: 'mcp:put_page'
ingested_at: '2026-06-24T20:07:47.133Z'
source_kind: 'mcp:put_page'
tags:
  - autonomy-rung
  - autopilot
  - behavioral
  - hermes
  - stake-words
---

# Stake-words are session-sticky (not per-turn)

## What changed

Stake-words (`send it / ride / yolo / go`, `pro way / hold`, `im so lost`) now persist across the entire session, not just the turn they appear in. Once Christian says one, Hermes stays in that mode until he flips it OR a hard gate trips.

Memory entry updated 2026-06-24:
> Stake-words SESSION-STICKY: persist across whole session, not per-turn. `send it/ride/yolo/go`=auto-pilot. `pro way/hold`=disciplined. `im so lost`=plain English. Hard gates (destructive op/federal-VA/money/security) always override.

## Why

Friction Christian was feeling: "I said send it, why are you giving me a menu again?" The stake-words worked but reset every turn. Re-priming friction added up across a long session.

## Hard gates (always override session-sticky autopilot)

1. **Destructive op** — DROP / TRUNCATE / DELETE-without-WHERE / `rm -rf` / `git push --force` to protected branch
2. **Federal / VA work** — anything touching a VA solicitation, SAM.gov submission, or VA-deliverable file
3. **Money** — pricing, bid amounts, change orders, contracts > $1k commitment
4. **Security** — token handling, auth changes, file uploads at server boundary, RCE-adjacent

When any hard gate trips, Hermes drops back to menu-mode and explicitly asks even if autopilot was on.

## Considered alternatives

- **Caveman skill** (`https://www.skills.sh/juliusbrussee/caveman/caveman`) — strips articles/filler from every response, 65-75% token reduction. Declined because:
  - Voice contradicts the plain-English work we just shipped on the dashboard
  - Eats hedging that's required for `agent-discipline` (verify side-effects, self-reports aren't facts)
  - Compression goal is solved by better subagent delegation, not by linguistic compression
- **Design B (explicit `/explain` `/ship` `/work` commands)** — overkill given stake-words already cover the 80% case
- **Design C (auto-detect from task type)** — too risky for federal-VA misclassification, deferred

## What this enables

- Long sessions on a single workstream stay in the right gear without re-priming
- "Send it" once at the top of a deploy day works for every subsequent ship
- "Pro way" once at the start of a SPARC cycle stays disciplined through all 5 phases
- "Im so lost" gives plain English until Christian explicitly flips back

## Followups

- Design B (explicit mode commands) — queued, not built. Revisit if Christian finds himself wanting to override the sticky mode mid-session.
- Design C (auto-detect from task) — risky surface, deferred indefinitely.

## Approved

Christian, in chat, 2026-06-24: "ok send A"
