# Architecture — Index

One reference note per real file in the CreativeAgent project root and `.claude/` config — what it does, who it's associated with, and which other files it relates to. Files described in `CLAUDE.md` that haven't been built yet (agents, `generate.mjs`, skills for Yuval/Yael) are intentionally not covered here — see [[vault-documentation-setup]] Open Questions.

## Topics

- [[claude-md]] — root Claude Code config: describes the whole CreativeAgent architecture (mostly aspirational — see note inside).
- [[readme-md]] — raw Hebrew scratch checklist for building the CEO/Yuval/Yael agents; not a polished README yet.
- [[package-json]] — npm manifest for the Yuval image-generation script (`@google/genai`, `dotenv`).
- [[gitignore]] — excludes `.env`, `node_modules/`, `output/`, `references/` from git.
- [[env-example]] — template listing the one required secret, `GEMINI_API_KEY`.
- [[env-file]] — the real (gitignored) secrets file; holds the actual `GEMINI_API_KEY` value.
- [[settings-local-json]] — this machine's local Claude Code permission allowlist (unusually, tracked in git).
- [[skill-obsidian-bases]] — skill for authoring `.base` files (Obsidian database views).
- [[skill-obsidian-markdown]] — skill for Obsidian-flavored Markdown syntax (wikilinks, callouts, embeds).
- [[skill-obsidian-vault-workflow]] — the mandatory read/write protocol that governs this very vault.
