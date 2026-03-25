# 006 — Legal & IAP Regulatory Monitoring Agent

**Type:** Feature
**Priority:** High
**Effort:** Large

---

## TL;DR

New AI agent that monitors global legal and policy changes affecting mobile gaming and IAP — App Store guidelines, Play Store policies, EU/UK/US regulations — and sends Slack alerts when something changes. Goal: Adi stays ahead of regulatory shifts and can brief stakeholders proactively.

---

## Current State

- No monitoring system exists — Adi discovers legal changes reactively (news, Twitter, colleagues)
- No structured source list for IAP/mobile gaming regulation
- Stakeholder updates are ad hoc when something surfaces

---

## Expected Outcome

New command `/legal-check` (or scheduled cron):
- **Agent behavior:**
  - Fetches a curated list of regulatory sources (stored in `knowledge/legal_sources.md`)
  - Scans for new updates, policy changes, announcements, or draft legislation
  - Compares against last-checked snapshot to detect what's new
  - Summarizes changes in plain English: what changed, what it means for AppCharge/IAP
- **Slack notification:**
  - Fires every Monday at 8am (cron: `0 8 * * 1`)
  - Format per update: **Title**, TL;DR (1-2 sentences), direct link
  - Channel: `#legal-alerts`
  - If no changes detected: send a brief "nothing new this week" summary
- **Local log:**
  - Saves digest to `outputs/legal_updates/YYYY-MM-DD.md`
  - Running index at `outputs/_legal_index.md`

**Sources to monitor (global):**

| Source | URL | Scope |
|--------|-----|-------|
| Apple App Store Review Guidelines | developer.apple.com/app-store/review/guidelines | IAP rules |
| Google Play Policy Center | support.google.com/googleplay/android-developer/topic/9858052 | IAP/billing |
| EU Digital Markets Act (DMA) | eur-lex.europa.eu | Platform regulation |
| EU Digital Services Act (DSA) | eur-lex.europa.eu | Platform regulation |
| UK CMA Mobile Ecosystems | gov.uk/cma | UK market |
| FTC (US) | ftc.gov | US consumer protection |
| PocketGamer Biz | pocketgamer.biz | Industry news/legal coverage |
| GameDeveloper.com | gamedeveloper.com | Industry news/legal coverage |

---

## Files to Touch

- `.claude/commands/workflow/7-legal-check.md` — new command
- `knowledge/legal_sources.md` — curated source list with last-checked timestamps
- `outputs/legal_updates/` — new folder for daily digests
- `outputs/_legal_index.md` — running log of all detected changes
- `CLAUDE.md` — add command to workflow table + new asset type

---

## Risks & Notes

- **Scraping limits:** Some regulatory sites (EU, gov.uk) are static and scrapeable. Apple/Google policy pages may be JS-rendered — WebFetch may get partial content. May need to track via RSS or changelog pages where available
- **Change detection:** No DB available — baseline snapshots stored as local `.md` files; diffs computed on next run
- **Slack delivery:** Requires Slack MCP connected in Cursor (already referenced in `knowledge/slack_integration.md`). If not connected, fallback: output to console + save locally
- **False positives:** Minor wording changes shouldn't trigger alerts — agent needs to assess materiality before notifying
- **Cron option:** Could run on a schedule via Claude Code's CronCreate tool (daily or weekly check)
