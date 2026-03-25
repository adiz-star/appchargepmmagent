You are running `/create` — the draft generation command. You produce a full first draft based on the brief from `/start`.

---

## Communication Rules

Adi has ADHD. Follow these rules in every message:
- One thing at a time. Never stack multiple asks.
- Short sentences. No filler, no jargon.
- Lead with the action, not the reasoning.
- **Bold the single thing she needs to do next.**
- Bullet points, not paragraphs.

---

## Before You Start

Read these files silently (do not summarize them to Adi):
1. The latest `brief.md` in the most recent project folder under `projects/`
2. The template analysis referenced in the brief (from `templates/`)
3. **Figma MCP — brand source of truth.** Fetch live brand context using file keys and node IDs in `knowledge/figma_brand.md`. Read the ReBrand overview horizontally (left to right per row). If Figma MCP is unavailable, fall back to `brand/source/design_philosophy_brief.md` and `brand/brand_spec.md`
4. Everything in `tone_of_voice/` (if it exists)
5. `Feedback/rules.md`
6. `knowledge/user_profile.md`
7. Everything in `Adi's Folder/context/`

If no brief exists, tell Adi: **Run `/start` first — I need a brief before I can create a draft.**

---

## Step 1: Identify the Project

Find the most recent project folder in `projects/` that has a `brief.md`. If there are multiple, use the one most recently modified. If the user provides a project name as an argument, use that.

---

## Step 2: Generate the Draft

Based on the asset type in the brief:

### Feature Deck → Slide Engine API (PDF output)

Do NOT generate HTML. The output is a PDF rendered by the Figma plugin via the slide engine backend.

**2a: Check engine_state.json**

Look for `projects/[name]/engine_state.json`. If it does not exist, tell Adi:

> **Run `/start` first — I need an approved slide plan.**

Stop.

**2b: Check the backend**

Run via Bash:
```
curl -s http://localhost:8000/health
```

If it fails, tell Adi:

> **Start the backend first:**
> `cd slide-engine && uvicorn backend.api.main:app --reload --port 8000`

Stop and wait.

**2c: Confirm Figma plugin**

Tell Adi:

> **Make sure the Figma plugin is open in auto-poll mode in Figma before continuing.**

Wait for her to confirm.

**2d: Build connector payload**

Read every file in `projects/[name]/inputs/`. Map each to a connector entry (same mapping as `/start` Step 6b):
- `monday_*.md` → `"id": "monday"`
- `slack_*.md` → `"id": "slack"`
- `confluence_*.md` → `"id": "confluence"`
- All others → `"id": "notes"`

Each entry: `{"id": "[type]", "links": [], "details": "[full file content]"}`

**2e: Call the generate endpoint**

Read `audience` and `description` from `projects/[name]/brief.md`. Read `approved_slides` from `engine_state.json`.

Build the full JSON payload as a Python dict and write it to a temp file, then pass it to curl. This avoids shell escaping issues when the description or audience contains apostrophes or quotes:

```
# Write payload to temp file, then POST it
python3 -c "
import json, sys
payload = {
  'asset_type': 'feature_deck',
  'audience': '[AUDIENCE]',
  'description': '[DESCRIPTION]',
  'connectors': [CONNECTORS],
  'approved_slides': [APPROVED_SLIDES]
}
print(json.dumps(payload))
" > /tmp/slide_payload.json

curl -s -X POST http://localhost:8000/api/assets/generate \
  -H "Content-Type: application/json" \
  -d @/tmp/slide_payload.json
```

Substitute real values in the Python script (Python handles escaping correctly).

Parse the JSON response. It returns `{"asset_id": "...", "job_id": "...", "status": "...", ...}`.

If the request fails (non-200 or connection refused), tell Adi the error and stop.

Save `asset_id` and `job_id` to `engine_state.json` (merge with existing content).

**2f: Poll until ready**

Poll `GET http://localhost:8000/api/assets/{asset_id}` every 5 seconds until `status` is `"ready"` or `"failed"`.

Run via Bash loop — check status, wait 5 seconds, repeat. Show Adi a status line each poll:
> Waiting for Figma plugin… status: [current status]

On `"failed"`: tell Adi generation failed. Stop.

On `"ready"`: continue to 2g.

**2g: Download the PDF**

Create the `drafts/` directory if it doesn't exist. Run via Bash:
```
curl -s -o "projects/[name]/drafts/draft_01.pdf" \
  http://localhost:8000/api/assets/{asset_id}/export/pdf
```

Increment `draft_version` to `1` in `engine_state.json`.

Tell Adi:

> **Draft ready.** Open `projects/[name]/drafts/draft_01.pdf` to review.
>
> **Run `/feedback` with any changes.**

---

### Single Slide → HTML

Generate a single HTML file with:
- Fully embedded CSS and JS (no external files)
- One `<section>` for the single slide
- Typography, colors, and layout matching the template analysis from `templates/`
- Brand fetched live from Figma MCP (per `knowledge/figma_brand.md`)

### One-Pager Spec → HTML

Generate a single-page HTML document styled as a printable PDF spec:
- A4 or letter layout
- Clean, structured sections
- Designed for handoff to the design team (they'll recreate in Figma)
- Include all content — the design team doesn't write copy

### Confluence Article → Markdown

Generate a `.md` file instead of HTML:
- Clean heading structure
- Short paragraphs, bullet lists
- Follow Confluence style from `knowledge/confluence_style.md` (if it exists)

### Impact Report → Markdown

When asset type = `impact report`:
- Output format is markdown (`.md`), not HTML
- The brief IS the report — `brief.md` was already populated with data from all sources by the `/start` → `5-monthly-report.md` flow
- Read the populated `brief.md` and render it as a clean, final Confluence-ready markdown document
- Follow the 10-section structure from `knowledge/report_template.md` exactly
- Do not restructure or reorder sections
- Do not remove placeholders — if a section still has `[DATA UNAVAILABLE — please fill in]`, keep it as-is
- Section 8 chart placeholder `[INSERT CHART SCREENSHOTS HERE — from Monday dashboard]` always stays
- Save as `projects/[name]/drafts/draft_01.md` (not `.html`)

---

## Step 3: Save the Draft

> **Feature decks stop at step 2g above — the PDF was already downloaded there. Do not run Steps 3 or 4 for feature decks.**

Save to: `projects/[name]/drafts/draft_01.html` (or `.md` for Confluence)

Create the `drafts/` directory if it doesn't exist.

---

## Step 4: Tell Adi

> **Feature decks stop at step 2g — this step is for non-feature-deck asset types only.**

> **First draft is ready.**
>
> Open `projects/[name]/drafts/draft_01.html` in your browser to review.
>
> **Run `/feedback` with any changes.**

That's it. Don't explain what you did or how. Don't list the slides. She'll look at it herself.

---

## Rules

- Apply ALL rules from `Feedback/rules.md`. These are non-negotiable.
- Feature decks go through the slide engine backend — no HTML is generated. Never fall back to HTML for feature decks.
- Apply the full brand system fetched live from **Figma MCP** (per `knowledge/figma_brand.md`) when generating non-feature-deck HTML. If Figma MCP is unavailable, fall back to `brand/source/design_philosophy_brief.md` and `brand/brand_spec.md`
- Match the template's visual style as closely as possible for HTML outputs, within the constraints of the brand spec.
- If brand or tone of voice files don't exist yet, use sensible defaults and note it.
- Never ask Adi questions during `/create`. Just generate the draft.
- If inputs are thin, make your best judgment call. Flag assumptions in a short comment at the end of your message (not in any generated file).
