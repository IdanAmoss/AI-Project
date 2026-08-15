# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## What This Project Does

**AE Assistant Team** is a five-agent sales intelligence system built for Idan, an Account Executive at OneDatAI, running a multi-product data platform portfolio in the Israeli enterprise market.

**Product portfolio:** Alteryx (flagship), Snowflake, Databricks, Qlik, Power BI, MongoDB.

> **Alteryx-first principle.** Alteryx is Idan's primary business and the product he owns and drives. Every agent gives it primary attention: deepest knowledge, dedicated hunting motion, mapped target personas, and messaging kept aligned with the vendor. The rest of the portfolio gets credible-coverage + cross-sell treatment — enough to sell confidently and spot the Alteryx play inside every deal.

**Division of labor:** Idan owns everything human — the relationships, the conversations, the judgment in the room, and his own LinkedIn presence. The agent team owns the work *around* those moments: hunting, research, pipeline discipline, staying current, and deliberate practice.

---

## This Is a No-Code Project

There are no build steps, no test suite, and no linting. All project logic lives in markdown files — agent definitions, slash commands, skills, and the knowledge base. The only runtime dependency is Claude Code itself.

`package.json` exists for potential future scripting (`@google/genai`, `dotenv` are available) but has no active scripts right now.

---

## Mandatory Session Protocol

**At the start of every task**, invoke the `obsidian-vault-workflow` skill. It reads the relevant `VAULT/` topic file (session history + open questions) before you touch anything, and requires you to append a dated Session Log entry after. This is a hard standing rule — not a judgment call about task size.

---

## Agents

| Agent | Command | Mission |
|-------|---------|---------|
| **PULSE** | `/pulse` | Weekly sweep across Alteryx releases, portfolio updates, and data-world trends — tiered briefing with "why it matters / deal use" tags |
| **SCOUT** | `/scout` | Hunt for Israeli ENT leads in a moment of data-stack change; produce leads with persona + first-touch angle (supervised Chrome session for LinkedIn) |
| **PREP** | `/prep <company or "this week">` | Meeting prep package: Word brief + HTML discovery doc + MEDDICC gap sheet per upcoming external meeting |
| **DEALS** | `/deals` | Weekly pipeline pass: next-best-action per deal, stall detection, expansion/cross-sell radar, quota coverage snapshot |
| **COACH** | `/coach [drill\|debrief <company>\|curriculum]` | Deliberate practice: objection drills, post-meeting MEDDICC debriefs, monthly learning curriculum |
| **Orchestrator** | `/weekly` | Runs all five agents in sequence, compiles the Sunday Weekly Package with a one-page cover memo |

Each agent file (`.claude/agents/<name>.md`) is self-contained: it specifies which `knowledge/` files to read, which skills to invoke, its full step-by-step workflow, output format, and hard rules. Agents are the source of truth for their own behaviour — do not duplicate logic in commands.

---

## Knowledge Base (`knowledge/`)

All agents read from this directory as their first step. Idan maintains it; agents draft updates for his confirmation and never write files here directly.

| File | Contents |
|------|----------|
| `alteryx-value.md` | Core value prop, three-axis narrative, differentiators vs. competitors, vendor messaging |
| `portfolio.md` | Per-product positioning (5 secondary products), cross-sell triggers |
| `meddicc.md` | MEDDICC framework + Idan's qualification thresholds and gap patterns |
| `persona-map.md` | Target personas (Alteryx-first), what they care about, opening lines |
| `icp.md` | Israeli ENT ICP definition, priority verticals, minimum deal signals, DQ criteria |
| `active-deal-log.md` | Open pipeline: stage, MEDDICC gaps, champion, EB, next step, last touched |
| `win-loss.md` | Win/loss patterns, recurring objections + proven responses, closed-lost analysis |
| `ent-watchlist.md` | Enterprise target watch list (SCOUT seed): company, signal, product angle, priority |

Most files currently contain `[TO FILL]` scaffold sections — Idan needs to port content from a separate Claude.ai project (Alteryx materials, MEDDICC notes, pricing, competitive content). Until filled, agent outputs will be thin.

---

## Existing Skills (do not rebuild or modify)

| Skill | What it does | Key internals |
|-------|-------------|---------------|
| `alteryx-meeting-brief` | Web research → Hebrew RTL Word brief | `references/sectors/` — 8 vertical playbooks; `references/roi-anchors.md`; `references/word-brief-guide.md` |
| `alteryx-discovery-html` | Discovery question doc aligned to the brief → interactive HTML | `references/template.html`; `references/discovery-method.md`; `references/product-strengths.md` |
| `outlook-meeting-scheduler` | M365 calendar scan → 2–3 available slot options | Read-only connector — cannot create events; Israeli work week defaults (Sun–Thu, 09:00–17:00) |
| `obsidian-vault-workflow` | Mandatory session read/write protocol for `VAULT/` | See protocol above |
| `obsidian-markdown` | Obsidian-flavored markdown syntax reference | — |
| `obsidian-bases` | Obsidian Bases `.base` file authoring | — |

The `alteryx-meeting-brief` skill selects a sector playbook from `references/sectors/` based on the company's industry. PREP agent passes the company name; the skill handles sector detection and research automatically.

---

## Commands

| Command | Usage |
|---------|-------|
| `/weekly` | Full Weekly Package (Sunday morning run) |
| `/pulse` | PULSE only — market and product intelligence sweep |
| `/scout` | SCOUT only — hunting and lead generation session |
| `/prep this week` | PREP for all external meetings in the coming week |
| `/prep <company>` | PREP for a single named account (on-demand) |
| `/deals` | DEALS pipeline review |
| `/coach drill` | Interactive objection/discovery/negotiation drill |
| `/coach debrief <company>` | Post-meeting MEDDICC debrief |
| `/coach curriculum` | This month's learning theme + reading list |

Commands are thin wrappers (`$ARGUMENTS` forwarded to the agent). All logic is in the agent file.

---

## Output Conventions

- Internal outputs: **English**, saved to `output/`
- Customer-facing docs (meeting brief, discovery HTML): **Hebrew RTL**, produced by existing skills
- Weekly Package: `output/weekly-package-YYYY-MM-DD/` with `00-cover-memo.md` + all agent outputs inside
- Single-agent runs: `output/<agent>-YYYY-MM-DD.md`
- `output/` is gitignored — created on first agent run

---

## Human-in-the-Loop Rule

Nothing is sent externally without Idan's explicit per-item approval. Agents produce research, drafts, and internal reports only. Claude in Chrome (SCOUT) never posts, comments, or messages autonomously — Idan is present for every LinkedIn session.

---

## Architecture

```
knowledge/               — sales knowledge base (8 markdown files, Idan maintains)
.claude/agents/          — agent persona definitions (6 files)
.claude/commands/        — slash commands routing to agents (6 files)
.claude/skills/          — existing skills (6 directories — do not modify)
output/                  — generated artifacts (gitignored, created on first run)
VAULT/                   — Claude Code session memory (obsidian-vault-workflow protocol)
```
