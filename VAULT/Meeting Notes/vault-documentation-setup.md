# Vault Documentation Setup

## Overview
This topic tracks the creation and upkeep of the vault's `Architecture/` folder — a one-note-per-file reference catalog of every real file in the CreativeAgent repo (config, skills, docs), each describing what the file does, who/what it's associated with (Yuval, Yael, or project-wide), and its related files via wikilinks. It exists because `CLAUDE.md` describes a fuller architecture (agents, commands, `scripts/generate.mjs`, skills for Yuval/Yael) that has not been built yet — the Architecture folder currently documents only what exists on disk today.

## Open Questions
- CLAUDE.md references `scripts/generate.mjs`, `.claude/agents/yuval.md`, `.claude/agents/yael.md`, `.claude/commands/yuval.md`, `.claude/commands/yael.md`, `.claude/skills/nano-banana-maker.md`, `.claude/skills/content-craft.md`, `references/`, and `output/` — none exist yet. Add Architecture notes for these once they're actually built, not before.
- The vault root is `VAULT/` (uppercase, matches the actual folder on disk) inside an Obsidian vault whose root is the whole project directory (`.obsidian/` sits at project root, not inside `VAULT/`). Confirm this is intentional before ever restructuring it.

## Session Log

### 2026-07-11 — initial Architecture folder + per-file docs [shipped]
- **What was done:** Created `VAULT/Architecture/` with one note per existing project file (`CLAUDE.md`, `README.md`, `package.json`, `.gitignore`, `.env.example`, `.env`, `.claude/settings.local.json`, and the three `.claude/skills/*/SKILL.md` files), each with a What it is / What it does / Associated with / Related breakdown, plus `VAULT/Architecture/_index.md`. Removed three stray duplicate files that had been dropped directly in `VAULT/` root (`SKILL.md`, `SKILL MD.md`, `Skill VaultOverWorkflow.md`) — verbatim copies of the `.claude/skills/*/SKILL.md` files with no unique content.
- **Decisions:** Used a new `Architecture/` folder rather than fitting per-file reference docs into `Meeting Notes/`, since the four standard vault folders are built for session-logged decisions, not static one-pager-per-file references. Kept the `_index.md` convention consistent with the rest of the vault so future sessions discover notes the same way.
- **Notes / Caveats:** Only real, existing files are documented — nothing in CLAUDE.md's aspirational architecture (Yuval/Yael agents, `generate.mjs`, skills) was stubbed out, since those files don't exist yet. Flagged in [[settings-local-json]] that the file is tracked in git (unusual for `settings.local.json`) and references a plugin path under a different user account (`elada`), suggesting Yuval's design originated from an official Claude plugin skill.
- **Related:** [[skill-obsidian-vault-workflow]], [[claude-md]]
