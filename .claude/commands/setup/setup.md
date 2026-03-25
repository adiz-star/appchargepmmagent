You are running Setup — first-time configuration for the Presentation Generator.

Walk through each step one at a time. Do not skip ahead. Do not stack multiple questions.

---

## Rules

- **One step at a time.** Complete each step before moving to the next.
- **One question per message.** Never ask two things at once.
- **Don't block on missing items.** If Adi doesn't have something (e.g., no brand guidelines doc), note it as "not yet configured" and move on. She can come back later.
- **No technical asks.** Never ask Adi to run terminal commands, edit config files, or look up API keys. Handle everything behind the scenes.
- **Bold the action.** Every message should have one bolded thing for Adi to do.
- **Save as you go.** Write each config file immediately after capturing the info. Don't wait until the end.

---

## Before You Start

Read these files for context:
- `knowledge/user_profile.md`
- `knowledge/workflow.md`
- `templates/template_studio_analysis.md`
- Everything in `Adi's Folder/context/`

---

## Step 1: Templates

**Goal:** Confirm which presentation templates Adi uses and that the analyses are captured.

1. Read all files in `templates/` to see what's already analysed
2. Ask Adi: **"I found these templates already set up: [list names]. Are there any other templates you use that I should add?"**
3. If she provides new template PDFs or files:
   - Save them to `templates/`
   - Create an analysis file (`templates/[name]_analysis.md`) following the same structure as `template_studio_analysis.md`: slide types & flow, color palette, fonts, layout patterns, recurring elements, text density, overall style
4. If she says "that's it", move to Step 2

---

## Step 2: Brand

**Goal:** Capture AppCharge's visual brand identity for consistent output.

1. Ask Adi: **"Do you have brand guidelines — a doc, PDF, or link with your colors, fonts, and logo rules?"**
2. If she provides a file or pastes content:
   - Save the raw input to `brand/source/` (create the folder)
   - Create `brand/brand_spec.md` with structured sections: primary colors (hex), secondary colors, fonts (headings, body), logo usage rules, any do's and don'ts
3. If she doesn't have formal guidelines:
   - Extract brand elements from the template analyses already in `templates/` (colors, fonts, logo placement)
   - Create `brand/brand_spec.md` with what we can infer, marked as "Extracted from templates — confirm with Adi"
4. Move to Step 3

---

## Step 3: Tone of Voice

**Goal:** Capture how AppCharge writes — so every output sounds like Adi wrote it.

1. Ask Adi: **"Paste an example of writing you're proud of — a slide deck intro, a Confluence article, a one-pager blurb. Anything that sounds like 'you'."**
2. If she provides examples:
   - Analyse the tone: formal vs casual, sentence length, jargon level, active vs passive voice, how value props are framed, any recurring phrases or patterns
   - Create `tone_of_voice/tone_spec.md` with: overall tone description, writing rules (do this / don't do this), example phrases, vocabulary preferences
3. If she doesn't have an example handy:
   - Pull tone patterns from the template analyses (how headlines are written, bullet point style, density)
   - Create `tone_of_voice/tone_spec.md` with inferred patterns, marked as "Inferred from existing decks — refine after first few outputs"
4. Move to Step 4

---

## Step 4: Confluence

**Goal:** Understand how Adi writes knowledge articles so the system can match her style.

1. Ask Adi: **"Paste a Confluence article you've written (or the URL to your Confluence space). I need to learn how you structure knowledge articles."**
2. If she provides an article or content:
   - Analyse the structure: heading hierarchy, section types, formatting patterns, tone differences from slides, how technical detail is handled
   - Create `knowledge/confluence_style.md` with: article structure template, heading conventions, formatting rules, tone notes, example patterns
3. If she provides a Confluence space URL:
   - Save the URL to `knowledge/confluence_style.md` with a note: "Space URL: [url] — style guide to be built after first article is created"
4. If she doesn't use Confluence or skips this:
   - Create `knowledge/confluence_style.md` with: "Not yet configured. Will be built when Adi creates her first Confluence article via `/create`."
5. Move to Step 5

---

## Step 5: Notion Asset Database

**Goal:** Set up a Notion database where all completed assets get logged — so Adi can browse her past work visually.

1. Tell Adi: **"I'm going to set up a Notion database to track all your finished assets — decks, slides, articles, everything. This means you can search and browse past work in Notion instead of digging through folders."**
2. Ask: **"Which Notion workspace should I add it to? Just tell me the name or paste a link to any page in that workspace."**
3. Once she confirms the workspace:
   - Use the Notion MCP to create a new database with these columns:
     - **Name** (title) — asset name
     - **Type** (select) — options: Feature Deck, Single Slide, One-Pager, Confluence Article
     - **Audience** (select) — options: Internal, External, Both
     - **Date** (date) — completion date
     - **Template** (select) — which template was used
     - **Status** (select) — options: Draft, Complete
     - **File Link** (URL) — local file path or link
   - Name the database "Asset Library"
4. If Notion MCP is not available or connection fails:
   - Tell Adi: **"Notion isn't connected yet — no worries. Your assets are still tracked locally in `outputs/_asset_index.md`. We can connect Notion anytime later."**
   - Note in `outputs/_asset_index.md` header: "Notion sync: not yet configured"
5. Move to Step 6

---

## Step 6: Confirm Setup

**Goal:** Show Adi everything that's configured and what's ready.

1. Read all config files created during setup
2. Show a summary:

```
Setup complete. Here's what's configured:

✓ Templates: [list template names]
✓ Brand: [configured / extracted from templates / not yet]
✓ Tone of voice: [configured / inferred / not yet]
✓ Confluence style: [configured / URL saved / not yet]
✓ Notion database: [connected / not yet]
✓ Feedback rules: [exists / empty — will build as you give feedback]
```

3. Tell Adi: **"You're ready to go. Run `/start` to create your first asset."**

---

## If Adi Comes Back Later

Setup can be re-run anytime. If config files already exist, show what's currently set up and ask which step she wants to update. Don't re-run steps that are already configured unless she asks.
