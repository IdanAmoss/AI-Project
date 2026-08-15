---
tags: [architecture, agents, sales]
---

# .claude/agents/ — Agent Definitions

## What it is
Six agent persona definition files — the core of the AE Assistant Team. Each file tells Claude how to behave when that agent is invoked: its mission, which knowledge files to read, which skills to call, its step-by-step workflow, output format, and hard rules.

## Agent Files

| File | Agent | Mission |
|------|-------|---------|
| `pulse.md` | PULSE | Weekly product & market intelligence sweep (Alteryx-first, tiered briefing) |
| `scout.md` | SCOUT | Israeli ENT hunting — leads with persona + product angle (supervised Chrome for LinkedIn) |
| `prep.md` | PREP | Meeting prep — wraps `alteryx-meeting-brief` + `alteryx-discovery-html` + MEDDICC gap sheet |
| `deals.md` | DEALS | Pipeline review — next-best-action per deal, stall detection, quota coverage |
| `coach.md` | COACH | Practice — drill, post-meeting debrief, monthly curriculum |
| `orchestrator.md` | Orchestrator | Weekly Package — runs all five agents in sequence, writes cover memo |

## Associated with
Project-wide — these are the core product. PREP is Alteryx-focused (wraps existing skills). DEALS is the revenue engine. PULSE and SCOUT are intelligence. COACH is development.

## Related
- [[knowledge-base]] — the KB files each agent reads first
- [[commands]] — the slash commands that invoke each agent
- [[skill-obsidian-vault-workflow]], [[claude-md]]
- [[ae-assistant-team-build]] — the session that created all agent files
