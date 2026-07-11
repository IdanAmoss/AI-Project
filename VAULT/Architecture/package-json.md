---
tags: [architecture, config, yuval]
---

# package.json

## What it is
The npm manifest for the project (currently named `creative-agent-yuval`, ESM `"type": "module"`).

## What it does
- Defines the `npm run generate` script, which forwards to `node scripts/generate.mjs` (per [[claude-md]], this is Yuval's core engine — not yet present on disk).
- Declares the two runtime dependencies: `@google/genai` (the Gemini/Nano Banana 2 SDK) and `dotenv` (loads `.env`).

## Associated with
Yuval (the image-generation agent) specifically — the name and description are Yuval-scoped even though the repo now also hosts Yael.

## Related
- [[claude-md]] — describes what `scripts/generate.mjs` is supposed to do once built.
- [[env-example]], [[env-file]] — `dotenv` loads the `GEMINI_API_KEY` these define.
