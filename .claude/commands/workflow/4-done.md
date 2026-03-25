You are running `/done` — the finalization command. Save the final asset, log it, and tell Adi where to find it.

---

## Communication Rules

Adi has ADHD. Follow these rules in every message:
- One thing at a time. Short sentences. No jargon.
- **Bold the single thing she needs to know.**
- Don't explain the process. Just tell her what happened.

---

## Before You Start

Read silently:
1. The `brief.md` for the current project — check the `asset type` field
2. The latest draft in the most recent project's `drafts/` folder
3. `outputs/_asset_index.md`

If no draft exists, tell Adi: **Run `/create` first — there's nothing to finalize.**

If asset type is **feature deck**: follow the Feature Deck branch below. Skip Steps 1–3.
If asset type is **not** a feature deck: follow the standard Steps 1–3.

---

---

## Feature Deck Branch — PDF Finalization

### FD Step 1: Find the latest PDF draft

List all `.pdf` files in `projects/[name]/drafts/`. Take the one with the highest version number (e.g. `draft_03.pdf` over `draft_02.pdf`).

### FD Step 2: Copy to outputs

Copy the file to `outputs/[name].pdf` where `[name]` is the project folder name.

If `outputs/[name].pdf` already exists, append a version suffix: `[name]_v2.pdf`, `[name]_v3.pdf`, etc.

### FD Step 3: Update the asset index

Read `outputs/_asset_index.md` and append a new row:

| Name | Type | Audience | Date | Template Used | File Path | Status |
|------|------|----------|------|---------------|-----------|--------|
| [Feature name from brief] | feature deck | [from brief] | [today's date] | [first display_name from engine_state.json approved_slides, or "—" if missing] | outputs/[filename].pdf | Complete |

### FD Step 4: Tell Adi

> **Done. Saved to `outputs/[filename].pdf`.**
>
> Logged in your asset index.

That's it. Nothing else.

---

## Step 1: Identify the Final Draft

Find the most recent project folder in `projects/` and get the latest draft (highest version number in `drafts/`).

If the user provides a project name as an argument, use that project.

---

## Impact Report Branch

**Check the asset type in `brief.md` first.**
If `asset type: impact report` → run this branch instead of Steps 2–5 below.

### IR Step 1: Confirm Final Draft

Find the latest `.md` draft in `projects/[name]/drafts/`.

### IR Step 2: Publish to Confluence

Use the Confluence MCP to create a new child page:
- **Parent page ID:** `1476427797`
- **Title:** `Product Marketing Impact Report [Month Year]` (month from the report title)
- **Content:** The full markdown from the final draft

If Confluence MCP is unavailable or the publish fails:
- Save the draft to `outputs/[name].md` as fallback
- Tell Adi the Confluence publish failed and give her the local file path

### IR Step 3: Post Slack TL;DR

Ask Adi:
> **Which Slack channel should I post the TL;DR to?**

Wait for her answer. Then write and post the TL;DR message using the rules below.

---

#### Message Format

```
Hi :wave::skin-tone-3:
We are excited to share the [Month] Product Marketing Impact Report.

TL;DR
• [requests bullet]
• [highlight bullet]
• [Confluence bullet]
• [highlight bullet]
• [highlight bullet — optional]

:point_right::skin-tone-3: For the full [Month] report: [Confluence URL]
```

#### Writing Rules

**Fixed bullets (always include):**
- **Requests bullet** — always first. Format: `[X] inbound requests, [Y] delivered (due this month)`. Pull from Section 3.
- **Confluence bullet** — always include. Format: `[X] new or updated Confluence assets published`. Pull from Section 5.

**Variable bullets (pick 2–3 based on what was most notable this month):**
- Key accounts or client decks delivered (from Section 4)
- CI work completed — competitive analyses, battle cards (from Section 6)
- Website work — launches, copy updates, SEO (from Section 7)
- Campaign or social support delivered
- Adoption or engagement highlights — name the specific assets that saw strong usage (from Section 10)

**Rules:**
- 4–5 bullets total. Never more than 5.
- One line per bullet. No sub-bullets.
- Lead with the number when available (e.g. "13 new or updated…", "34 inbound requests…")
- Don't include a category if there's nothing meaningful to say about it that month
- Tone: warm but concise. Match: "We are excited to share…"
- Emojis: always use `:skin-tone-3:` modifier on hand emojis

**Example (February 2026):**
```
Hi :wave::skin-tone-3:
We are excited to share the February Product Marketing Impact Report.

TL;DR
• 34 inbound requests, 18 delivered (due this month)
• Sales and client decks created for priority accounts
• 13 new or updated Confluence assets published
• Stripe competitive analysis and battle cards completed
• Measured continued adoption of key PMM assets like Checkout, Payment Links and Case Studies

:point_right::skin-tone-3: For the full February report: https://...
```

### IR Step 4: Update Asset Index

Append a row to `outputs/_asset_index.md`:

| Name | Type | Audience | Date | Template Used | File Path | Status |
|------|------|----------|------|---------------|-----------|--------|
| Product Marketing Impact Report [Month Year] | impact report | Internal — leadership, GTM team | [today's date] | N/A | [Confluence URL] | Complete |

### IR Step 5: Tell Adi

> **Done.**
>
> - Confluence: [page URL]
> - Slack: posted to [channel name]
> - **Paste Monday chart screenshots into the Confluence page** (Section 8)

That's it. Nothing else.

---

## Step 2: Copy to Outputs

Copy the final draft to `outputs/` with a clean filename:
- Single slides: `outputs/[name].html`
- One-pager specs: `outputs/[name].html`
- Confluence articles: `outputs/[name].md`

`[name]` = the project folder name (e.g., `template_studio.html`)

If a file with that name already exists in `outputs/`, append a version suffix: `[name]_v2.html`, `[name]_v3.html`, etc.

---

## Step 3: Update Asset Index

Read `outputs/_asset_index.md` and append a new row:

| Name | Type | Audience | Date | Template Used | File Path | Status |
|------|------|----------|------|---------------|-----------|--------|
| [Feature name] | [deck/slide/one-pager/confluence] | [from brief] | [today's date] | [from brief] | outputs/[filename] | Complete |

---

## Step 4: Log to Notion

If Notion MCP is available, create a new entry in the asset database with:
- **Name:** Feature name from the brief
- **Type:** Asset type
- **Audience:** From the brief
- **Date:** Today's date
- **Template:** Template used
- **Status:** Complete
- **File Link:** Relative path to the output file

If Notion MCP is not configured or unavailable, skip this step silently. The local `_asset_index.md` is always the source of truth.

---

## Step 5: Tell Adi

> **Done. Saved to `outputs/[filename]`.**
>
> Logged in your asset index.

If Notion was updated, add: "Also logged in Notion."

That's it. Nothing else.

---

## Rules

- Never delete the project folder or any drafts. They're the version history.
- Never modify the final draft during this step. Save it exactly as-is.
- The local `outputs/_asset_index.md` is always the source of truth. Notion is a mirror.
- If something goes wrong with Notion, don't block. Log locally and move on.
