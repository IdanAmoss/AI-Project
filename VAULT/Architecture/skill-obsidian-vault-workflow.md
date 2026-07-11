---
tags: [architecture, skill, vault, meta]
---

# .claude/skills/obsidian-vault-workflow/SKILL.md

## What it is
The mandatory read/write protocol for this project's long-term memory system — the vault at `VAULT/` (referred to as `vault/` in the skill text; the real folder on disk is uppercase). This very note was created under that protocol.

## What it does
Defines: one topic file per subject (Overview + Open Questions + dated Session Log), four standard folders (`Meeting Notes/`, `Content Briefs/`, `Publishing Log/`, `Brand Guidelines/`), a mandatory `_index.md` per folder, `[status]` tags on every session heading, and a strict "read before, write after" cycle for every coding/content/architecture task.

## Associated with
Project-wide — this is the protocol governing how Claude Code should behave every session, per explicit user instruction (invoke it at the start of every session and every command, not just when a task looks vault-relevant).

## Related
- [[vault-documentation-setup]] — the Meeting Notes session log for the task that built this Architecture folder under this exact protocol.
- [[skill-obsidian-markdown]] — the syntax layer this protocol's notes must follow.
- [[skill-obsidian-bases]] — optional companion for building `.base` views over this vault later.
