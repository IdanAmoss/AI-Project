---
tags: [architecture, commands, sales]
---

# .claude/commands/ — Slash Commands

## What it is
Six slash command files that route user invocations to the corresponding agent. Each command file is a thin wrapper — all logic lives in the agent definition, not the command.

## Commands

| Command | File | Invokes | Usage |
|---------|------|---------|-------|
| `/weekly` | `weekly.md` | orchestrator | Full Sunday Weekly Package |
| `/pulse` | `pulse.md` | pulse | PULSE only |
| `/scout` | `scout.md` | scout | SCOUT only |
| `/prep` | `prep.md` | prep | `/prep this week` or `/prep <company>` |
| `/deals` | `deals.md` | deals | DEALS pipeline review |
| `/coach` | `coach.md` | coach | `/coach drill`, `/coach debrief <co>`, `/coach curriculum` |

## Associated with
Project-wide routing layer. Commands forward `$ARGUMENTS` to the agent.

## Related
- [[agents]] — the agent definitions these commands invoke
- [[claude-md]] — lists all commands in the project reference
- [[ae-assistant-team-build]] — the session that created all command files
