You are running `/newsletter` — the monthly 3-2-1 newsletter command.

**Output:** HTML email file saved to `newsletter/outputs/YYYY-MM.html`. Logged to `newsletter/outputs/_index.md`.

---

## Step 0 — Load Context

Before doing anything, read these files if they exist:

1. `Feedback/rules.md` — dos and don'ts from all previous sessions
2. `tone_of_voice/` — all files in this directory
3. `knowledge/user_profile.md` — who Adi is and her audience

Keep these loaded throughout. They govern tone, formatting, and all content decisions.

---

## Step 1 — Get Adi's Content

Ask Adi for:

> **Paste your 2 questions and 1 data insight.**
> - Question 1:
> - Question 2:
> - Data insight:

Wait for her response before proceeding. Do not generate or suggest these — they always come from Adi.

---

## Step 2 — Search for 3 News Stories

Web-search for the 3 most relevant news stories from the **last 30 days** across these topics:

- Direct-to-consumer (D2C) in mobile gaming
- Mobile game monetization
- In-app payments and alternative payment methods

**Search queries to run (pick the most relevant 3 stories across all results):**

1. `direct to consumer mobile gaming news site:pocketgamer.biz OR site:gamesindustry.biz OR site:gamedeveloper.com`
2. `mobile game monetization D2C payments news 2026`
3. `in-app payments alternative billing mobile gaming regulation 2026`

**Story selection criteria — pick stories that are:**
- Published within the last 30 days
- Relevant to D2C strategy, monetization, or payments in mobile gaming
- Of genuine interest to senior decision-makers at major gaming studios
- Not press releases or sponsored content

**For each story, extract:**
- Headline (concise, not the full article title if it's too long)
- 2–3 sentence summary — sharp, insider tone, lead with the key fact or number
- Source name and URL

---

## Step 3 — Compose the 3-2-1 Structure

Assemble the newsletter content in this order:

**3 — Top Stories**
Three news items. For each:
- Bold headline
- 2–3 sentences. Lead with the fact. No filler.
- Source attribution with link

**2 — Questions to Ask Your Team**
Adi's two questions, formatted with a short one-line framing sentence before each (sets context, does not explain the question — just grounds it). Keep framing to 1 sentence max.

**1 — Data-Backed Insight**
Adi's data insight, formatted as:
- A short bold headline (6 words max)
- 1–2 sentences expanding the insight — what it means for the reader

Apply all tone rules from `Feedback/rules.md` and `tone_of_voice/` throughout.

---

## Step 4 — Render and Save HTML Output

Generate a single self-contained HTML file for the newsletter.

**Layout requirements:**
- Clean, minimal email-style layout — single column, max-width 600px, centered
- AppCharge brand colors: dark navy `#24293F` header, white body, accent blue `#338DFF`
- Gellix or system sans-serif font stack: `"Gellix", "Inter", sans-serif`
- Clear visual hierarchy: section labels (3 / 2 / 1) are large and prominent
- Each story separated by a subtle divider
- No decorative flourishes — editorial, not marketing
- Responsive (works in any email client or browser)

**Save to:** `newsletter/outputs/YYYY-MM.html` — use the current year and month (e.g. `newsletter/outputs/2026-03.html`).

---

## Step 5 — Log to Index

Append one row to `newsletter/outputs/_index.md` (create the file with a header row if it doesn't exist yet):

```
| [Month YYYY] | [YYYY-MM-DD] | newsletter/outputs/[YYYY-MM].html |
```

Header row (if creating for the first time):
```
| Issue | Date | File |
|-------|------|------|
```

---

## Done

Tell Adi:
- The file is saved and where to find it
- How many news stories were included and which sources they came from
- One sentence on what to do next (open the file in a browser to review)

**Keep it to 3 bullet points max.**
