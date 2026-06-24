---
type: decision
title: 2026 06 24 Vercel Plugin Brain App Trial
date: '2026-06-24T00:00:00.000Z'
state: open
holder: christian
outcome: trialing
review_date: '2026-07-01T00:00:00.000Z'
ingested_via: 'mcp:put_page'
ingested_at: '2026-06-24T20:07:51.490Z'
source_kind: 'mcp:put_page'
tags:
  - brain-app
  - claude-code
  - skills-trial
  - vercel-plugin
---

# One-week trial — Vercel Plugin in brain-app (Claude Code only)

## What

Installed `vercel-labs/vercel-plugin` via `npx skills add` into `~/brain-app/.claude/skills/`. 26 skills now load when Claude Code opens a session in that repo:
- workflow, vercel-storage, plugin-audit, vercel-plugin-eval
- benchmark-{agents, e2e, sandbox, testing}
- release, verification, +18 others

**Scope confine:** Claude Code only, brain-app only. Does NOT install into Hermes globally, does NOT touch other repos, does NOT pollute the 282-skill Hermes catalog.

## Why trial it

Brain-app is the one project I work on that's actually Next.js 16 + AI SDK heavy — exactly the Vercel-plugin sweet spot. Worth seeing if Claude Code's PRs in that repo land cleaner (better deprecation catches, fewer "API doesn't exist anymore" surprises, AI SDK streaming patterns right on the first try).

## Rules

1. **One week.** Review 2026-07-01.
2. **Pay attention to:** PR quality from Claude Code on brain-app specifically. Does it catch Next 16 / Drizzle / Tailwind v4 footguns I usually have to manually fix?
3. **Rip-out criterion:** if it's just noise or doesn't improve PR quality → `rm -rf ~/brain-app/.claude/skills/` and move on.
4. **Keep criterion:** if brain-app PRs are visibly better → keep installed, do NOT promote globally (skill bloat is real, scope discipline matters).

## Considered alternatives

- Install Vercel plugin globally on Hermes → declined, wrong scope (Vercel skills are <5% of my work)
- Skip entirely → declined, brain-app is the one place this could earn its keep
- Wait and see if Anthropic ships something similar → not blocking, can rip out anytime

## Bigger pattern noted

The Vercel plugin pitch — "a vendor curates the skills for their own product and ships them as a bundle" — is a distribution model worth remembering. If we ever sell Brain to other GCs, a `milicon-construction-plugin` shipping the construction-toolkit + va-bid-proposal + sub-bid-engine + scope-vetting + CPM skills as one install is a real product. Not building now; back-pocket for 2027.

## Approved

Christian, in chat, 2026-06-24: "send the brain-app trial if you think its worth it"
