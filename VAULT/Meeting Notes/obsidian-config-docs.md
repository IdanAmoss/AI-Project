# Obsidian Config Documentation

## Overview
Adding Architecture reference notes for the four `.obsidian/` config files (`core-plugins.json`, `app.json`, `appearance.json`, `workspace.json`) that were missing from the vault's per-file documentation. These files govern the Obsidian vault setup but have no bearing on agent logic.

## Open Questions
- none

## Session Log

### 2026-08-15 — document .obsidian config files [shipped]
- **What was done:** Created four new Architecture notes (`obsidian-core-plugins-json.md`, `obsidian-app-json.md`, `obsidian-appearance-json.md`, `obsidian-workspace-json.md`). Updated `VAULT/Architecture/_index.md` to list all four. User also instructed to always invoke `obsidian-vault-workflow` at the start of every session — saved to memory.
- **Decisions:** Kept the same template format as existing Architecture notes (What it is / What it does / Associated with / Related). Noted that `workspace.json` is ephemeral and `app.json`/`appearance.json` are currently empty.
- **Notes / Caveats:** All four `.obsidian/` files are project-wide (no Yuval/Yael association). The `bases: true` entry in `core-plugins.json` is the most meaningful — it enables the Obsidian Bases feature tied to [[skill-obsidian-bases]].
- **Related:** [[vault-documentation-setup]], [[skill-obsidian-vault-workflow]], [[obsidian-core-plugins-json]]
