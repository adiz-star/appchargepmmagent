You are running `/legal-check` — the daily legal and IAP regulatory monitoring command.

**Schedule:** Every day at 8am.
**Output:** Slack digest to `#legal-alerts`. Log saved to `legal/outputs/`.

---

## Step 0 — Load Context

Before fetching anything, read these files:

1. `legal/knowledge/legal_sources.md` — the 8 sources to monitor, their URLs, fetch notes, and last_checked dates
2. All 8 files in `legal/knowledge/legal_snapshots/` — the last-known content for each source
3. All existing files in `legal/outputs/` — to build a dedup list of previously reported updates

Build a working list of sources with: name, URL, fetch notes, slug (for snapshot filename), and current snapshot content.

Build a **dedup list**: extract all headlines, policy changes, and enforcement actions already reported in previous run logs. Any update matching something in this list must be skipped — do not re-report it.

---

## Step 1 — Fetch All Sources

For each of the 8 sources, fetch the URL using WebFetch with this prompt:

> "Extract IAP-relevant content only: policy version numbers, amendments to in-app purchase or payment rules, new obligations or prohibitions for app stores, enforcement actions related to IAP or billing, and news headlines about IAP, App Store payments, Google Play billing, DMA/DSA, or antitrust against app stores. Return as plain text, preserving dates and version numbers exactly."

**Fetch order:**
1. apple-app-store → https://developer.apple.com/app-store/review/guidelines/
2. google-play-policy → https://support.google.com/googleplay/android-developer/answer/9858052
3. eu-dma → https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32022R1925
4. eu-dsa → https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32022R2065
5. uk-cma → https://www.gov.uk/cma-cases/mobile-ecosystems
6. ftc → https://www.ftc.gov/business-guidance/blog
7. pocketgamer-biz → https://www.pocketgamer.biz/news/
8. game-developer → https://www.gamedeveloper.com/business

**If a fetch fails, returns a 403, times out, or returns empty/minimal content:** silently skip that source entirely. Do not mention it in the Slack message, the log, or anywhere. Just move on.

---

## Step 2 — Detect Material Changes

For each successfully fetched source, compare the freshly fetched content against the stored snapshot.

**IAP-only filter — only flag content that directly relates to:**
- In-app purchase rules, payment processing, billing obligations
- App store fee structures, commission changes, or alternative payment policies
- DMA/DSA enforcement actions specifically targeting app store payments or IAP
- Antitrust rulings or investigations about app store distribution or payment
- Regulatory changes affecting mobile game monetisation (loot boxes, subscriptions, refunds)

**Do NOT flag as changed:**
- General gaming industry news with no IAP or payment angle
- Minor wording edits or punctuation changes
- Layout or navigation changes with no substantive content change
- The same story appearing with a slightly different headline
- Fetch returned partial content due to JS rendering

**Dedup check — before flagging any update:**
- Check the update against the dedup list built in Step 0
- If it was already reported in any previous run log, skip it silently

**If this is the first run** (snapshot is empty): mark all sources as "first run — baseline captured" and do NOT flag them as changed. Just save the snapshots.

**Severity classification — assign one tier to each flagged change:**

- 🔴 **Critical** — requires immediate awareness. Examples: new enforcement date announced, new rule with a compliance deadline, Apple/Google policy change that takes effect within 90 days, fine or legal action directly involving IAP or app store payments.
- 🟡 **Important** — material change, monitor closely. Examples: policy amendment without an immediate deadline, new regulatory proceeding opened, significant antitrust ruling, loot box or subscription regulation update.
- ⚪ **Watch** — relevant but not urgent. Examples: industry coverage, regulatory opinion pieces, analyst commentary on upcoming regulation, early-stage investigations.

Use the `severity_default` from `legal/knowledge/legal_sources.md` as the starting point, then upgrade or downgrade based on the specific content.

---

## Step 3 — Compose the Slack Message

Build the Slack message for `#legal-alerts`.

**Message header** (always include):
```
*Legal & IAP Digest — [Day D Mon YYYY, e.g. 22 Mar 2026]*
```

**If changes were found**, group updates into two sections:

**Section 1 — Revenue impact** (use emoji `:moneybag:`)
Include updates that directly affect fees, commissions, pricing structures, or payment terms. Each entry is a bullet point:
```
:moneybag: *Revenue impact*
• <[source URL]|[Topic / company]> — [1–2 sentence TL;DR: what changed, the numbers, effective date, why it matters]
• <[source URL]|[Topic / company]> — [...]
```

**Section 2 — Monitor** (use emoji `:eyes:`)
Include regulatory proceedings, enforcement actions, investigations, and developments to watch — material but not yet a direct fee/pricing change. Each entry is a bullet point:
```
:eyes: *Monitor*
• <[source URL]|[Topic / company]> — [1–2 sentence TL;DR: what's happening, who's involved, current status]
• <[source URL]|[Topic / company]> — [...]
```

**Formatting rules:**
- Omit a section entirely if there are no updates for it
- No severity emoji per entry — category grouping replaces that
- The topic/company name is the hyperlink using Slack's `<URL|text>` format — link to the source article or page
- Keep each entry to 1–2 sentences, lead with the number or key fact
- Blank line between the two sections

**If no changes were found:**
```
✅ No IAP regulatory changes detected today across all monitored sources.
```

**Do not include** any mention of blocked or failed sources.

---

## Step 4 — Send to Slack

Post the composed message to the `#legal-alerts` channel using the Slack MCP tool.

**If Slack MCP is not connected or the send fails:**
- Print the full message to the output so Adi can copy-paste it
- Note in the log: "Slack send failed — manual post required"

---

## Step 5 — Update Snapshots

For each successfully fetched source (skip failed ones):

1. **Sanity check before overwriting** — count the word count of the freshly fetched content and compare it to the existing snapshot content. If the new content is less than 40% of the previous snapshot's word count, treat this as a degraded fetch (bot-detection page, partial load, or redirect). Do NOT overwrite. Log: `SNAPSHOT SKIPPED — [source]: fetched content too short ([N] words vs [M] words in snapshot)`.
2. Open `legal/knowledge/legal_snapshots/[slug].md`
3. Update the header fields:
   - `last_fetched:` → today's date (YYYY-MM-DD)
   - `content_hash:` → a simple hash of the normalized content (first 500 chars lowercased, spaces collapsed) — used as a quick-change indicator on the next run
   - `version:` → extract from the page if detectable (e.g. Apple guidelines version number, EU regulation number). Leave blank if not found.
   - `effective_date:` → extract if detectable (e.g. "effective March 2026"). Leave blank if not found.
4. Replace the content under `## snapshot` with the freshly fetched content (truncate to ~2000 words if very long — keep the most IAP-relevant section)

---

## Step 6 — Save the Run Log

Save a full digest of this run to `legal/outputs/[YYYY-MM-DD].md`.

Format:

```markdown
# Legal Check — [YYYY-MM-DD]

**Run date:** [Today's date]
**Sources checked:** [N successfully fetched]
**Changes detected:** [N]
**Slack sent:** [Yes / No / Failed]

---

## Changes This Run

[List each changed source with: source name, URL, what changed, TL;DR]

## No Changes

[List sources with no material IAP-relevant changes]
```

If no changes: still save the log with "No changes detected" under all sources.

---

## Step 7 — Update the Index

Append one row to `legal/outputs/_index.md`:

```
| [YYYY-MM-DD] | [N fetched] | [N changes] | [Yes/No/Failed] |
```

---

## Done

Tell Adi:
- How many sources were checked
- How many changes were found
- Whether the Slack message was sent

**Keep it to 3 bullet points max.**
