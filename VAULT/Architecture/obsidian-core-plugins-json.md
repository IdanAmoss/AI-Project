---
tags: [architecture, config, obsidian]
---

# .obsidian/core-plugins.json

## What it is
Obsidian's core-plugin enablement map for this vault. Controls which built-in Obsidian features are active vs disabled.

## What it does
Enables a curated set of core plugins: file-explorer, global-search, graph, backlinks, outgoing-link, tag-pane, properties, page-preview, daily-notes, templates, note-composer, command-palette, bookmarks, outline, word-count, file-recovery, sync, and **bases**. Notably disabled: slash-command (intra-Obsidian), markdown-importer, zk-prefixer, audio-recorder, workspaces, webviewer, and publish.

The `bases: true` entry is significant — it enables the Obsidian Bases feature (database-style views over notes), which pairs with [[skill-obsidian-bases]].

## Associated with
Project-wide (Obsidian vault configuration). Not related to Yuval or Yael directly, but `bases` being enabled supports future structured views over vault notes.

## Related
- [[obsidian-app-json]] — companion app-level settings file.
- [[obsidian-appearance-json]] — theme/visual settings for this vault.
- [[obsidian-workspace-json]] — stores the current panel/tab layout.
- [[skill-obsidian-bases]] — the skill for authoring `.base` files whose core plugin is enabled here.
