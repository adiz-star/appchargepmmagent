# Impact Report Data Gathering

Loaded automatically by `/start` when asset type = Impact Report.
This is not a standalone command — it replaces the standard paste-everything intake for this asset type only.

---

## Communication Rules

Adi has ADHD. Follow these rules in every message:
- One thing at a time. Never stack multiple asks.
- Short sentences. No filler, no jargon.
- Lead with the action, not the reasoning.
- **Bold the single thing she needs to do next.**
- Bullet points, not paragraphs.

---

## Step 1: Determine Target Month

Target month = the prior calendar month.
- If today is any day in March → target month is February
- If today is any day in February → target month is January
- etc.

Derive the target month automatically. Do not ask Adi.
State it once at the start: "Pulling data for [Month Year]."

---

## Step 2: Pull Monday Data

**Board:** `18390925048` | **View:** `225867185`

Use the Monday MCP to fetch data from this board and extract:

- Total requests logged this month (items created or updated in target month)
- Completed count
- On-hold count
- Breakdown by type:
  - Client decks
  - Sales enablement
  - Campaign support
  - One-pager / spec
  - Report / guide
  - Social media
- Deals influenced (look in item descriptions, updates, or custom columns)
- Accounts referenced (client names that appear in item titles or descriptions)
- CI (Competitive Intelligence) items — items with "CI" or "competitive" in title or labels
- Website items — items with "website" or "web" in title or labels
- Stakeholder distribution — which teams or requesters appear most frequently

Save extracted data as `projects/[name]/inputs/monday_impact_data.md`.

If Monday MCP is unavailable or the board fetch fails:
- Insert `[DATA UNAVAILABLE — please fill in]` for all Monday-sourced fields
- Note the failure in the Data Gaps block

---

## Step 3: Pull Slack Data

**Channel:** `C0A55BLUHL5`

Use the Slack MCP to fetch messages from channel `C0A55BLUHL5` posted during the target month.

Extract:
- Weekly priorities content (look for pinned messages or recurring "priorities" posts)
- Any CI mentions (competitive intelligence updates, competitor names, battlecards)
- Any website mentions (website launches, copy updates, SEO work, page edits)
- Any notable highlights or wins mentioned

Save extracted data as `projects/[name]/inputs/slack_impact_data.md`.

If Slack MCP is unavailable or the fetch fails:
- Insert `[DATA UNAVAILABLE — please fill in]` for all Slack-sourced fields
- Note the failure in the Data Gaps block

---

## Step 4: Pull Confluence Data

**Space:** `Marketing` (`/wiki/spaces/Marketing/`)

Use the Confluence MCP to:

1. Fetch all pages in the Marketing space
2. Filter to pages last-modified during the target month
3. For each matching page, extract:
   - Page title
   - Short description (first sentence of body, or page description if set)
   - View count (if accessible via MCP)
4. Separately check Slack channel `C0A55BLUHL5` for links to Confluence pages posted during the target month — these are pages "shared to #productmarketing-updates"
5. Try to fetch unique viewer counts per asset page for Section 10 — if unavailable, mark as `[DATA UNAVAILABLE — please fill in]`

**Note:** Parent page `1476427797` is the publish destination only — do not treat it as a data source.

Save extracted data as `projects/[name]/inputs/confluence_impact_data.md`.

If Confluence MCP is unavailable:
- Insert `[DATA UNAVAILABLE — please fill in]` for all Confluence-sourced fields
- Note the failure in the Data Gaps block

---

## Step 5: Read Asset Index

Read `outputs/_asset_index.md`.
Filter rows where the Date column matches the target month (e.g. `2026-02-*` for February 2026).
Extract: asset name, type, audience for each matching row.

Save extracted data as `projects/[name]/inputs/asset_index_data.md`.

---

## Step 6: Populate Report Template

Read `knowledge/report_template.md`.

Populate all 10 sections using the data gathered in Steps 2–5:

| Section | Primary Source |
|---------|---------------|
| 1. Title | Derived (target month) |
| 2. Executive Summary | AI-written — generate last, after all other sections are filled |
| 3. Delivery Snapshot | Monday data (Step 2) |
| 4. Revenue & GTM Enablement | Asset index (Step 5) + Monday data (Step 2) |
| 5. PMM Asset Engine | Confluence data (Step 4) + Slack data (Step 3) |
| 6. Competitive Intelligence | Monday data (Step 2) + Slack data (Step 3) |
| 7. Website | Monday data (Step 2) + Slack data (Step 3) |
| 8. Monday Board | Monday data (Step 2) — narrative only; chart placeholder stays |
| 9. Confluence Pages Table | Manual — leave all viewer count cells as placeholder |
| 10. [Month] Assets Table | Confluence MCP (Step 4) — use viewer counts if available, otherwise placeholder |

Rules:
- If a data point is missing, insert `[DATA UNAVAILABLE — please fill in]` exactly
- Section 8 chart placeholder `[INSERT CHART SCREENSHOTS HERE — from Monday dashboard]` always stays — never remove it
- Section 9 always stays as manual — never auto-fill viewer counts
- Write Section 2 (Executive Summary) last, synthesising the completed sections

Save the populated template as `projects/[name]/brief.md` (replaces the standard brief format — the report IS the brief for this asset type).

---

## Step 7: Output to Adi

Show Adi:
1. One-line confirmation: "Data pulled for [Month Year]."
2. A bullet list of what was successfully pulled vs. what failed
3. The "Data Gaps" block: list every section that still has a `[DATA UNAVAILABLE — please fill in]` or `[INSERT CHART SCREENSHOTS HERE]` placeholder, and what Adi needs to do

Then:
> **Fill in any gaps above, then run `/create` to generate the report draft.**

---

## Rules

- Never ask Adi to provide data that can be pulled automatically.
- If a pull fails, note it and move on — don't block.
- All placeholders use the exact text: `[DATA UNAVAILABLE — please fill in]`
- Section 8 chart placeholder is always: `[INSERT CHART SCREENSHOTS HERE — from Monday dashboard]`
- Section 9 viewer counts are always manual — never attempt to auto-fill them.
- Do not generate any draft content here. That happens in `/create`.
