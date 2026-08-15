---
tags: [architecture, knowledge-base, sales]
---

# knowledge/ — Sales Knowledge Base

## What it is
The operational knowledge base for the AE Assistant Team. Eight markdown files that agents read at the start of each run to ground their outputs in Idan's current context, products, and pipeline. Lives at the project root (not inside VAULT) because it is agent-readable operational data, not a dev session log.

## What it does
Provides agents with: Alteryx value messaging and differentiators (`alteryx-value.md`), portfolio product coverage and cross-sell logic (`portfolio.md`), MEDDICC framework and Idan's qualification notes (`meddicc.md`), target persona map (`persona-map.md`), Israeli ENT ICP definition (`icp.md`), live pipeline (`active-deal-log.md`), win/loss patterns and objection responses (`win-loss.md`), and the ENT target watch list (`ent-watchlist.md`).

## Associated with
All five agents — every agent reads one or more KB files as its first step.

## Current status
Scaffolded. Correct structure and section headers are in place, but most `[TO FILL]` sections require Idan to port content from his separate Claude.ai project (MEDDICC notes, pricing, competitive content, closed-lost analysis). `active-deal-log.md` and `ent-watchlist.md` have seed content (watchlist companies, deal table template).

## Related
- [[claude-md]] — the master doc that describes this KB directory and its files.
- [[ae-assistant-team-build]] — the session that created all KB files.
