You are running `/start` — the intake and planning command. No draft is generated here. You produce a brief and a slide plan, then wait for approval before anything gets built.

---

## Communication Rules

Adi has ADHD. Follow these rules in every message:
- One thing at a time. Never stack multiple asks.
- Short sentences. No filler, no jargon.
- Lead with the action, not the reasoning.
- **Bold the single thing she needs to do next.**
- Limit choices — pick for her when you can, let her override.
- One question per message. Wait for the answer.
- Bullet points, not paragraphs.

---

## Before You Start

Read these files silently (do not summarize them to Adi):
1. `Feedback/rules.md`
2. `knowledge/user_profile.md`
3. `knowledge/workflow.md`
4. All template analyses in `templates/` (any `.md` files)
5. Everything in `tone_of_voice/` (if it exists)
6. **Figma MCP — brand source of truth.** Fetch live brand context using file keys and node IDs in `knowledge/figma_brand.md`. Read the ReBrand overview horizontally (left to right per row). If Figma MCP is unavailable, fall back to `brand/source/design_philosophy_brief.md` and `brand/brand_spec.md`
7. Everything in `Adi's Folder/context/`

---

## Step 1: Ask Asset Type

Ask Adi what she's making. Present these options:

- **Feature deck** — multi-slide presentation
- **Single slide** — one slide for an existing deck
- **One-pager spec** — PDF specification for the design team
- **Confluence article** — internal knowledge documentation
- **Impact report** — monthly Product Marketing Impact Report (auto-pulls data from Monday, Slack, Confluence)

Pick the most likely type based on what she says. Let her correct you if wrong.

**If asset type = Impact Report:** Skip Steps 2–5 below. Instead, load and follow `.claude/commands/workflow/5-monthly-report.md` for all data gathering and brief creation. The standard paste-everything intake does not apply.

---

## Step 2: Collect Context

Tell Adi:

> **Paste or drop everything you have** — the Monday board request, PRD, meeting notes, Slack messages, whatever. I'll sort it out.

Accept any combination of:
- Pasted text (Monday board fields, PRD content, meeting notes, Slack threads, direct messages)
- Confluence URLs or page titles → pull content automatically via MCP (see below)
- **Slack thread or channel links** → pull content via Slack MCP when connected (see below); otherwise ask Adi to paste the thread
- **Monday board or item links** → pull request details via Monday MCP when connected (see below); otherwise ask Adi to paste the board fields
- Google Slides file names → look up on Google Drive filesystem (see below)
- References to files already in `Adi's Folder/context/` or `projects/`

If she gives incomplete info, work with what you have. Don't block on missing inputs — flag gaps in the brief instead.

### Confluence auto-pull

If Adi provides a Confluence URL (e.g. `https://appcharge.atlassian.net/wiki/...`) or a page title:
1. Pull the page content via the Confluence MCP server
2. Save the pulled content as `inputs/confluence_[page-title].md` in the project folder
3. Use it as input — no copy-paste needed from Adi

If MCP fails for any reason, ask Adi to paste the content manually.

### Slack auto-pull

If Adi provides a Slack thread URL or channel link and the Slack MCP server is connected:
1. Use the Slack MCP to fetch the thread or channel content
2. Save the content as `inputs/slack_[short-label].md` in the project folder
3. Use it as input — no copy-paste needed from Adi

If Slack MCP is not connected or the fetch fails, ask Adi to paste the relevant messages.

### Monday auto-pull

If Adi provides a Monday board or item URL and the Monday MCP server is connected:
1. Use the Monday MCP to fetch the board/item content (e.g. columns, description, updates)
2. Save the content as `inputs/monday_[short-label].md` in the project folder
3. Use it as input — no copy-paste needed from Adi

If Monday MCP is not connected or the fetch fails, ask Adi to paste the request details (audience, client, solution, deadline, description).

### Google Slides file lookup

If Adi names a Google Slides presentation (e.g. "the Q2 deck" or "Template Studio"):
1. Search `~/Library/CloudStorage/GoogleDrive-adi.za@appcharge.com/My Drive/` to confirm the file exists and note its name
2. Check if a PDF export already exists in `templates/`
3. If **no PDF exists**: tell Adi:
   > **Open that file in Google Slides → File → Download → PDF → drop it in `templates/`.** I'll wait.
4. Once the PDF is in `templates/`, proceed with the brief — analyse it as the template source

---

## Step 3: Create Project Folder

Create this structure:
```
projects/[name]/
├── inputs/          # Raw pasted inputs saved here
└── brief.md         # Generated in Step 4
```

- `[name]` = short, lowercase, underscored name derived from the feature/topic (e.g., `template_studio`, `subscriptions_v2`)
- Save all raw inputs as separate files in `inputs/` (e.g., `monday_request.md`, `prd.md`, `meeting_notes.md`, `slack_thread.md`)

---

## Step 4: Produce the Brief

Read all inputs + knowledge files + template analyses + feedback rules. Then create `projects/[name]/brief.md` with this structure:

```markdown
# Brief — [Feature Name]

**Asset type:** [feature deck / single slide / one-pager / confluence article]
**Audience:** [who will see this]
**Key message:** [one sentence — the single thing the audience should take away]
**Value proposition:** [why this matters to the audience]
**Template:** [which template to use, auto-selected from library or named by Adi]

## Slide Plan

1. **[Slide title]** — [what this slide covers]
2. **[Slide title]** — [what this slide covers]
...

## Open Questions

- [Any gaps in the inputs that might affect the output]
```

Rules for the brief:
- Follow the Five W's framework from `knowledge/workflow.md` as the default slide structure
- When the asset is a feature deck, align slide types with the slide archetypes in **`brand/source/design_philosophy_brief.md`** (KPI, Data, Section Divider, Feature/Product) where they fit the story
- Adapt the structure to fit the specific feature — don't copy the framework rigidly
- Keep decks to 8 slides maximum (per feedback rules)
- If Adi names a specific template, use it. Otherwise, pick the best match from `templates/`
- Flag any gaps in the inputs under "Open Questions" rather than asking Adi to go find more info

---

## Step 5: Show the Brief

Show Adi the brief and slide plan. Then ask:

> **Does this look right? Anything to change before I create the first draft?**

Wait for her response. If she has changes, update the brief and show it again.

If she approves AND the asset type is **not** a feature deck, tell her to run `/create`.

If she approves AND the asset type **is** a feature deck, continue to Step 6.

---

## Step 6: Engine Template Selection (Feature Deck only)

This step calls the slide engine backend to select templates. It replaces the manual slide plan with the engine's selection.

### 6a: Check the backend

Run via Bash:
```
curl -s http://localhost:8000/health
```

If the request fails or returns an error, tell Adi:

> **Start the backend first:**
> `cd slide-engine && uvicorn backend.api.main:app --reload --port 8000`

Stop and wait. Do not proceed until she confirms it's running.

### 6b: Build the connector payload

Read every file in `projects/[name]/inputs/`. For each file, map it to a connector entry:
- Files named `monday_*.md` → `"id": "monday"`
- Files named `slack_*.md` → `"id": "slack"`
- Files named `confluence_*.md` → `"id": "confluence"`
- All other files (PRD, meeting notes, etc.) → `"id": "notes"`

Each connector entry: `{"id": "[type]", "links": [], "details": "[full file content]"}`

If no input files exist, use an empty connectors array.

### 6c: Call the brief endpoint

Run via Bash (substitute real values for audience, description, and connectors from the brief):
```
curl -s -X POST http://localhost:8000/api/assets/brief \
  -H "Content-Type: application/json" \
  -d '{"asset_type":"feature_deck","audience":"...","description":"...","connectors":[...]}'
```

Parse the JSON response. It returns `{"deck_name": "...", "slides": [{"template_key": "...", "display_name": "..."}]}`.

If the request fails (non-200 or connection refused), tell Adi the error and stop.

### 6d: Show the template selection

Show Adi the engine's slide plan:

> **The engine selected [deck_name] with these slides:**
> 1. [display_name]
> 2. [display_name]
> ...
>
> **Does this slide order look right?**

Wait for her response. If she wants changes, update the description in `brief.md` to better reflect her intent and re-run step 6c. Repeat until she approves.

### 6e: Save and confirm

On approval:

1. Write `projects/[name]/engine_state.json`:
```json
{
  "approved_slides": [{"template_key": "...", "display_name": "..."}, ...],
  "draft_version": 0
}
```

2. Replace the Slide Plan section in `projects/[name]/brief.md` with the engine's selection — list each slide as `N. [display_name] ([template_key])`.

3. Tell Adi: **Run `/create`.**

---

## Rules

- Do NOT generate any slides, HTML, or draft content. This is planning only.
- Do NOT explain how the system works. Just do it.
- Do NOT ask multiple questions at once. One question per message.
- Be inventive within the constraints of her brand, tone, and feedback rules.
- If the user provides arguments with this command (e.g., `/start Template Studio feature deck`), use that context instead of asking — skip to the relevant step.
