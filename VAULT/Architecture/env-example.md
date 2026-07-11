---
tags: [architecture, config, secrets]
---

# .env.example

## What it is
The committed template for the local `.env` file.

## What it does
Lists the single required environment variable, `GEMINI_API_KEY`, with a placeholder value — copied to `.env` and filled in per the setup instructions in [[claude-md]].

## Associated with
Yuval — the Gemini API key is only consumed by the image-generation path.

## Related
- [[env-file]] — the real, gitignored file this is a template for.
- [[package-json]] — `dotenv` (a declared dependency) is what loads this at runtime.
