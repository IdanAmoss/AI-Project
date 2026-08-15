---
tags: [architecture, config, obsidian]
---

# .obsidian/app.json

## What it is
Obsidian's app-level settings file for this vault (editor behaviour, reading/editing defaults, link format, spellcheck, etc.).

## What it does
Currently empty (`{}`), meaning all Obsidian app settings are at factory defaults. No custom editor settings, no enforced link format, no spellcheck overrides.

## Associated with
Project-wide (Obsidian vault configuration). Affects the writing/editing experience in Obsidian but has no bearing on Claude Code behaviour or agent logic.

## Related
- [[obsidian-core-plugins-json]] — sibling config controlling which plugins are on.
- [[obsidian-appearance-json]] — sibling config controlling visual theme.
- [[obsidian-workspace-json]] — sibling config storing the panel layout.
