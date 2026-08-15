# AE Assistant Team — Build

## Overview
Full build of the AE Assistant Team: a five-agent sales intelligence system (PULSE, SCOUT, PREP, DEALS, COACH) plus a weekly orchestrator, built on top of this Claude Code repo for Idan, AE at OneDatAI. The repo was repurposed from the unbuilt CreativeAgent project. No npm code was needed — the entire system is markdown: agent definitions, slash commands, a knowledge base, and the three existing production skills (alteryx-meeting-brief, alteryx-discovery-html, outlook-meeting-scheduler).

## Open Questions
- Knowledge base files are scaffolded but mostly empty — Idan needs to port content from his Claude.ai project (MEDDICC, pricing, competitive content, closed-lost analysis) before agents can use it meaningfully.
- SCOUT's LinkedIn portion requires a supervised Chrome session — not yet tested in a live run.
- COACH curriculum: first month theme not yet set — should be determined in first COACH run.
- output/ directory doesn't exist on disk yet — agents will create it on first run; confirm this works on Windows paths.
- Phase 3 (scheduled Sunday 07:30 run via cron) not yet set up — planned for after first manual run proves the system works.

## Session Log

### 2026-08-15 — initial full build [shipped]
- **What was done:** Rewrote CLAUDE.md and package.json for AE Assistant Team. Created `knowledge/` directory with 8 scaffolded KB files (alteryx-value, portfolio, meddicc, persona-map, icp, active-deal-log, win-loss, ent-watchlist). Built 6 agent definitions in `.claude/agents/` (pulse, scout, prep, deals, coach, orchestrator). Built 6 slash commands in `.claude/commands/` (weekly, pulse, scout, prep, deals, coach). Vault Architecture notes and session log written.
- **Decisions:** Repurposed existing repo (CreativeAgent was never built — clean slate). Knowledge base in `knowledge/` at project root, not inside VAULT (vault = dev memory; knowledge/ = operational data agents read). PREP agent wraps existing skills rather than reimplementing them. SCOUT web search is always available; LinkedIn portion is supervised-session-only. Cover memo hard-capped at 1 page.
- **Notes / Caveats:** The three production skills (alteryx-meeting-brief, alteryx-discovery-html, outlook-meeting-scheduler) were already in `.claude/skills/` with full sector libraries and reference files — confirmed not rebuilt. All knowledge files are scaffolded templates; most `[TO FILL]` sections require Idan to port from his separate Claude.ai project. The system is production-ready structurally but will produce thin outputs until the knowledge base is populated.
- **Related:** [[vault-documentation-setup]], [[obsidian-config-docs]], [[skill-obsidian-vault-workflow]]
