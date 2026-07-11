---
tags: [architecture, config, git]
---

# .gitignore

## What it is
Git ignore rules for the repo, added when the repo was first initialized and pushed to `https://github.com/IdanAmoss/AI-Project.git`.

## What it does
Excludes `node_modules/`, `.env`, `output/`, `references/`, `*.log`, and `.DS_Store` from version control — dependencies, secrets, and generated/reference artifacts never get committed.

## Associated with
Project-wide.

## Related
- [[env-file]] — the specific secret this file keeps out of git.
- [[claude-md]] — documents `output/` and `references/` as generated/local-only directories, consistent with this ignore list.
