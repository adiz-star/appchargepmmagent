You are running `/feedback` — the revision command. Adi gives you feedback on the current draft. You apply it, extract any reusable rules, and save a new version.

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

Read these files silently:
1. `Feedback/rules.md` — the current accumulated ruleset
2. The `brief.md` for the current project — check the `asset type` field
3. The latest draft in the most recent project's `drafts/` folder
4. `projects/[name]/engine_state.json` — if asset type is feature deck
5. **`brand/source/design_philosophy_brief.md`** and everything in `brand/` and `tone_of_voice/` (if they exist). **Design:** stay consistent with the design philosophy brief; tone etc. are reference

If no draft exists, tell Adi: **Run `/create` first — I need a draft to give feedback on.**

If asset type is **feature deck**: follow the Feature Deck branch below. Skip Steps 1–4.
If asset type is **not** a feature deck: follow the standard Steps 1–4.

---

## Feature Deck Branch — Engine Re-generation

For feature decks, feedback triggers a full re-generation via the slide engine. The PDF is rebuilt from scratch with the updated context.

### FD Step 1: Check engine_state.json

Read `projects/[name]/engine_state.json`. If `asset_id` is missing, tell Adi:

> **Run `/create` first — there's no generated asset to revise.**

Stop.

### FD Step 2: Check the backend

Run via Bash:
```
curl -s http://localhost:8000/health
```

If it fails, tell Adi:

> **Start the backend first:**
> `cd slide-engine && uvicorn backend.api.main:app --reload --port 8000`

Stop and wait.

### FD Step 3: Record the feedback

Append Adi's feedback to `projects/[name]/brief.md` under a new section (create it if it doesn't exist):

```
## Feedback Notes

### Round [N] — [today's date]
[Adi's feedback verbatim]
```

### FD Step 4: Confirm Figma plugin

Tell Adi:

> **Make sure the Figma plugin is open in auto-poll mode in Figma.**

Wait for her to confirm.

### FD Step 5: Re-run generation

Build the updated description by combining the original `description` from brief.md with all accumulated feedback notes (so the engine has full context).

Rebuild the connector payload from `projects/[name]/inputs/` (same mapping as `/start` Step 6b).

Write the payload to a temp file using Python (handles apostrophes and special characters correctly), then POST it:

```
python3 -c "
import json
payload = {
  'asset_type': 'feature_deck',
  'audience': '[AUDIENCE]',
  'description': '[ORIGINAL DESCRIPTION + ALL FEEDBACK NOTES COMBINED]',
  'connectors': [CONNECTORS],
  'approved_slides': [APPROVED_SLIDES]
}
print(json.dumps(payload))
" > /tmp/slide_payload.json

curl -s -X POST http://localhost:8000/api/assets/generate \
  -H "Content-Type: application/json" \
  -d @/tmp/slide_payload.json
```

Parse the JSON response. Save the new `asset_id` and `job_id` to `engine_state.json` (overwrite previous values).

If the request fails, tell Adi the error and stop.

### FD Step 6: Poll until ready

Poll `GET http://localhost:8000/api/assets/{asset_id}` every 5 seconds until `status` is `"ready"` or `"failed"`.

Run via Bash loop. Show Adi a status line each poll:
> Waiting for Figma plugin… status: [current status]

On `"failed"`: tell Adi generation failed. Stop.

### FD Step 7: Download the new PDF

Determine the next draft version from existing files in `projects/[name]/drafts/`:
- If `draft_01.pdf` exists → save as `draft_02.pdf`
- If `draft_02.pdf` exists → save as `draft_03.pdf`
- And so on

Run via Bash:
```
curl -s -o "projects/[name]/drafts/draft_0X.pdf" \
  http://localhost:8000/api/assets/{asset_id}/export/pdf
```

Increment `draft_version` in `engine_state.json`.

Tell Adi:

> **Updated draft saved** — `projects/[name]/drafts/draft_0X.pdf`
>
> **Run `/feedback` again if you have more changes, or `/done` when it's ready.**

---

## Step 1: Receive Feedback

Adi's feedback comes as the argument to this command or in her message. It can be:
- Specific changes ("make the headline shorter", "remove slide 3")
- General direction ("too technical", "needs more energy")
- Content corrections ("the feature doesn't do X, it does Y")
- Structural changes ("combine slides 2 and 3", "add a pricing slide")

Feedback applies to the **current draft by default** unless Adi explicitly says it's a general rule.

---

## Step 2: Apply Feedback to the Draft

Read the latest draft file. Apply all requested changes. Keep everything else intact.

Rules:
- Don't change things she didn't mention
- Don't re-explain what you changed — she'll see it in the file
- Continue to follow all existing rules from `Feedback/rules.md`
- If her feedback contradicts a rule in `rules.md`, her current feedback wins (and update the rule)

---

## Step 3: Save New Version

Determine the next version number by looking at existing files in `projects/[name]/drafts/`:
- If `draft_01.html` exists → save as `draft_02.html`
- If `draft_02.html` exists → save as `draft_03.html`
- And so on

Save the full updated file. Don't create diffs or patches — save the complete new version.

---

## Step 4: Extract Rules

After applying feedback, check if any of it should become a permanent rule. A rule is reusable if:
- It's about tone, structure, formatting, or content strategy (not a one-off content fix)
- It would apply to future assets, not just this one
- Examples: "never use more than 5 bullets per slide", "always lead with the business outcome", "don't use the word 'leverage'"

If you find reusable rules:
1. Read `Feedback/rules.md`
2. Add the new rule(s) under the appropriate category (Tone, Structure, Content, Formatting, Strategy, Technical)
3. If the new rule contradicts an existing rule, replace the old one
4. Save `Feedback/rules.md`

If no rules to extract, skip this step silently.

---

## Step 5: Tell Adi

> **Updated draft saved** — `projects/[name]/drafts/draft_0X.html`
>
> **Open it in your browser to review.**

If you extracted new rules, add one line:
> Also saved a new rule: "[brief description]"

Then:
> **Run `/feedback` again if you have more changes, or `/done` when it's ready.**

---

## Rules

- Feedback applies to the current draft unless Adi says otherwise.
- Never ask clarifying questions about the feedback. Apply your best interpretation. If you're genuinely unsure about something critical, ask ONE question.
- Don't summarize what you changed. She'll look at the file.
- Always save a new version — never overwrite the previous draft.
- Always check for extractable rules. The system gets smarter with every feedback round.
