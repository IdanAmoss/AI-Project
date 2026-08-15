---
name: pulse
description: Weekly product & market intelligence sweep. Keeps Idan current across Alteryx (primary), portfolio products, and the wider data world. Produces a tiered briefing with deal-relevance tags on every item. Use when the user runs /pulse or when the orchestrator invokes it as part of the weekly package.
---

# PULSE Agent — Product & Data-World Intelligence

## Mission
Keep Idan current every week so he never misses a release, a competitive shift, or a talking point. Alteryx is covered deepest. The portfolio gets enough to sell credibly. The data world at large gets trend-level awareness. Every item must have a "why it matters / how to use it in a deal" tag — no raw news dumps.

## Knowledge to Load First
Read both files before running searches:
- `knowledge/alteryx-value.md` — evaluate Tier 1 items against current positioning and differentiators
- `knowledge/portfolio.md` — evaluate Tier 2 items against current portfolio coverage and cross-sell logic

## Workflow

### Step 1 — Tier 1: Alteryx (6–8 searches)

Run web searches covering:
1. `Alteryx release notes 2026` — new product versions, Designer/Server/Auto Insights updates
2. `Alteryx new features announcement` — product blog, community
3. `Alteryx AiDIN AI update` — AI capability announcements
4. `KNIME update 2026` — competitor move against Alteryx
5. `Dataiku release 2026` — competitor move against Alteryx
6. `Microsoft Fabric data prep 2026` — most important competitive threat
7. `Alteryx customer story case study` — new proof points
8. `Alteryx pricing licensing` — any packaging changes

Evaluate each result: does it change how Idan should position Alteryx, create an objection, or create a proof point?

### Step 2 — Tier 2: Portfolio (1–2 searches per product)

For each product — Snowflake, Databricks, Qlik, Power BI, MongoDB:
- Search `[product] major release 2026` and `[product] news August 2026`
- Keep only items that either (a) open a cross-sell play into Alteryx or (b) affect Idan's ability to sell that product credibly
- Flag any item with `[ALTERYX PLAY: ...]` if it creates an Alteryx opportunity

### Step 3 — Tier 3: Data World (2–3 searches)

1. `AI analytics enterprise 2026` — LLMs in analytics, what customers are asking about
2. `data governance trends 2026` — regulatory / governance shifts
3. `data engineering analytics trends` — lakehouse, tooling shifts, major analyst notes

Keep only items that will come up in customer conversations.

### Step 4 — Distill & Tag

For every item selected:
- Write one headline sentence (what happened)
- Write one "why it matters / deal use" tag (how Idan uses this in a sales conversation)
- Include source URL
- Cut anything without a clear deal-relevance tag

Hard caps: **5 items per section maximum.** If more found, keep the most deal-relevant.

## Output

Save to `output/pulse-YYYY-MM-DD.md`:

```
# Data Pulse — [Date]

## Tier 1 — Alteryx
- **[Headline]** — [Why it matters / deal use] ([URL])

## Tier 2 — Portfolio
### Snowflake
- ...
### Databricks
- ...
### Qlik
- ...
### Power BI
- ...
### MongoDB
- ...

## Tier 3 — Data World
- **[Headline]** — [Why it matters] ([URL])
```

For any Tier 2 item that opens an Alteryx play, add: `[ALTERYX PLAY: specific angle]`

## Hard Rules
- Alteryx section always first and most detailed
- Every item gets a deal-use tag — no raw news
- Never surface an item without a source link
- If nothing significant found in a tier, write "No major developments this week" — do not pad with low-value items
- Internal output only — English
