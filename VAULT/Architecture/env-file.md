---
tags: [architecture, config, secrets]
---

# .env

## What it is
The real, local-only secrets file (gitignored via [[gitignore]], never pushed to GitHub).

## What it does
Holds the actual `GEMINI_API_KEY` value used to authenticate calls to Nano Banana 2. Contents are intentionally not reproduced in this note.

## Associated with
Yuval.

## Related
- [[env-example]] — the template this file was copied from.
- [[gitignore]] — the rule that keeps this file out of version control.
