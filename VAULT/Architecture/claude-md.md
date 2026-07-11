---
tags: [architecture, config, meta]
---

# CLAUDE.md

## What it is
The root project-instructions file Claude Code reads automatically every session in this repo. It is the canonical description of the CreativeAgent product: two agents, יובל (Yuval, paid-ad image generation via Nano Banana 2 / Gemini) and יעל (Yael, marketing copywriting that can dispatch Yuval for visuals).

## What it does
- Documents setup (`npm install`, `.env`, `references/` folder conventions).
- Documents both usage paths: Claude Code slash commands (`/yuval`, `/yael`) and the direct CLI (`node scripts/generate.mjs`).
- Lays out the full intended architecture in a table (agents, commands, skills, `generate.mjs`, `references/`, `output/`) and a "Key Behaviour Details" section describing exactly how Yuval and Yael are supposed to operate end-to-end.

## Associated with
Project-wide — governs both Yuval and Yael.

## Current status
Aspirational for most of the architecture table: as of 2026-07-11 only the root config files exist. `scripts/generate.mjs`, `.claude/agents/yuval.md`, `.claude/agents/yael.md`, `.claude/commands/yuval.md`, `.claude/commands/yael.md`, `.claude/skills/nano-banana-maker.md`, `.claude/skills/content-craft.md`, `references/`, and `output/` are all described here but not yet built.

## Related
- [[package-json]] — the npm manifest for the `scripts/generate.mjs` entry point this file describes.
- [[env-example]] — the secret (`GEMINI_API_KEY`) this file's setup instructions ask you to configure.
- [[readme-md]] — the working scratch-notes checklist for actually building the agents this file describes.
