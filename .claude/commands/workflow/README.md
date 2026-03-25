# Workflow Commands

Every time you need to create a new asset, follow these 4 steps in order:

1. **`/1-start`** — Paste your inputs, get a brief and slide plan
2. **`/2-create`** — Generate the first draft from the brief
3. **`/3-feedback`** — Give feedback, get a revised draft (repeat as many times as needed)
4. **`/4-done`** — Finalize, save, and log the completed asset

That's it. Start with `/1-start`, end with `/4-done`.

---

## Utility Commands

These run independently — not part of the asset workflow.

| Command | What It Does |
|---------|-------------|
| `/legal-check` | Fetches 8 global regulatory sources (App Store, Google Play, EU DMA/DSA, UK CMA, FTC, industry news), detects material changes, and posts a Slack digest to `#legal-alerts`. Runs weekly on Monday 8am or on demand |
| `/newsletter` | Generates the monthly 3-2-1 newsletter. Web-searches for 3 D2C/monetization/payments stories; Adi provides the 2 questions and 1 data insight. Outputs HTML email to `outputs/newsletters/` |
