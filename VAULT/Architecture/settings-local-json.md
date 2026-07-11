---
tags: [architecture, config, claude-code]
---

# .claude/settings.local.json

## What it is
Claude Code's local permission allowlist for this project. Committed to git (there is no rule in [[gitignore]] excluding it), which is unusual — most Claude Code setups keep `settings.local.json` local-only. Worth confirming with the user whether that's intentional.

## What it does
Pre-approves a small set of tool calls without prompting: any `node` invocation, `WebSearch`, `WebFetch` to `ai.google.dev` and `blog.laozhang.ai`, `xargs grep`, and one very specific `cat` of `/c/Users/elada/.claude/plugins/cache/claude-plugins-official/*/1.0.0/skills/yuval/*.md`.

## Associated with
Project-wide (Claude Code tooling), though `WebFetch(domain:ai.google.dev)` is Yuval-specific (Gemini docs), and the `elada` path is a strong hint that Yuval's design was originally sourced from an official Claude plugin skill on a different machine/user account.

## Related
- [[claude-md]] — the plugin path referenced here maps to the same "Yuval" concept this file describes as a subagent.
