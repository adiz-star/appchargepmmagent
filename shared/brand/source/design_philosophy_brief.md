# Design Philosophy & Brand System — Source Brief

> **DEPRECATED — Fallback only.**
> Figma MCP is now connected. Fetch brand data live from Figma instead of reading this file.
> See `knowledge/figma_brand.md` for file keys, node IDs, and fetch instructions.
> This file is kept as fallback only — use it if Figma MCP is unavailable.

***Design source of truth.*** All visual/design decisions (colors, typography, layout, icons, slide structure, logo) come from this file. Tone of voice, template analyses, and other docs are reference only. ReBrand Figma: https://www.figma.com/design/Awc3uMo1iGt0X7AkQ7N6cI/ReBrand | **Slide Templates (use for all slide design):** https://www.figma.com/design/jF9Vs0Aai6LFMErwd9vFo9/Slide-Templates?node-id=1906-13187 — always use this node for colors, style, layout, and structure of generated slides. When generating decks, fetch design context from this Figma node when possible (e.g. via Figma MCP).

---

## LOGO

**Source:** ReBrand Figma — [Logo (node 43:43)](https://www.figma.com/design/Awc3uMo1iGt0X7AkQ7N6cI/ReBrand?node-id=43-43)

**To use the logo in generated decks:**  
Export from Figma: open the link above → select the logo frame → right-click → Export → SVG or PNG → save as `brand/logo.svg` (or `brand/logo.png`). Once the file is in `brand/`, deck generation will use it. Until then, use the wordmark "appcharge" as text.

**Wordmark:** "appcharge" — lowercase, bold rounded sans-serif (or use logo image when file is in `brand/`).

**Placement:**
- Content slides: small, bottom-left or top-left, non-dominant so data and message lead
- Section divider / full-bleed: white logo on dark
- Cover: per slide template; when in doubt, small and unobtrusive

**Colors:**
- On light backgrounds: black
- On dark backgrounds: white

**File:** *(Export from Figma link above and save in `brand/` as e.g. `logo.svg`.)*

---

All slides must feel:
- Clean
- Structured
- Modern
- Analytical
- Confident
- Data-first

Never:
- Playful
- Overly corporate-heavy
- Decorative
- Overdesigned

Minimalism with purpose.

---

## BRAND SYSTEM

**Color Palette:**
- Primary Blue → #338DE8 (default / key metrics)
- Growth Green → #6CCD3F (positive performance)
- Alert Orange → #FE7558 (negative change / emphasis)
- Warning Yellow → #F7CE46 (risk / caution)
- Segmentation Purple → #A033E8
- Supporting Teal → #5FE5D9

**Color Rules:**
- Maximum 3 colors per slide
- Maximum 2 colors per chart (unless segmentation)
- Do NOT use all 6 colors in one chart
- No decorative gradients
- No heavy shadows
- Color must reinforce meaning

---

## TYPOGRAPHY

**Font:** Poppins
- Titles → Bold
- Headers → SemiBold
- Body → Regular
- Data labels → Medium

**Rules:**
- Never mix fonts
- Maintain clear hierarchy
- Use generous spacing
- Avoid dense paragraphs

---

## ICON SYSTEM (STRICT)

Use only the official Appcharge icon pack.
Icons must:
- Be recolored to brand palette
- Never remain black or gray
- Maintain consistent stroke weight
- Keep aspect ratio
- Stay visually consistent

**Icon Size Rules:**
- Inline → 16–20px
- Section header → 24–32px
- Feature highlight → 40–64px
- Section divider → 80–120px

Icons are semantic reinforcements — never decoration.
If unsure whether to add an icon, do NOT add it.

---

## SLIDE STRUCTURE SYSTEM

Use these archetypes unless instructed otherwise.

**KPI Slide:**
- [ Icon ] BIG NUMBER
- Short context line
- % change (semantic color)
- Rules: Icon color matches metric meaning; % change color reflects direction; Max 2 colors used; Strong whitespace

**Data Slide:**
- Title
- Chart
- 1–2 supporting insight bullets
- Optional supporting icon near title
- Rules: Chart is primary; No clutter; Max 2 chart colors; Labels must be readable

**Section Divider:**
- Large centered icon (80–120px)
- Blue or Purple only
- Minimal text
- No data

**Feature / Product Slide:**
- Title
- Short positioning statement
- 2–4 structured bullets
- Optional supporting icon (32–48px)
- Never overcrowd.

---

## CHART + ICON COLOR LOGIC

- Revenue growth → Chart: Blue | Icon: Green
- Risk alert → Chart: Yellow | Icon: Orange
- Segmentation → Chart: Multi | Icon: Purple
- Operational metric → Chart: Blue | Icon: Blue

Icon color must reinforce the story.

---

## WHAT TO AVOID

- Using all palette colors in one slide
- Mixing icon styles
- Decorative icons added for spacing
- Heavy shadows
- Decorative gradients
- Overcrowded layouts
- Rasterized screenshots of icons
- Re-exporting PNG multiple times

---

## DECISION FILTER

Before finalizing any slide, evaluate:
1. Is the message clear within 3 seconds?
2. Is data visually dominant?
3. Are colors semantically correct?
4. Is there unnecessary decoration?
5. Does the slide feel confident and structured?

If not — simplify.

---

## OUTPUT REQUIREMENTS

When generating slides:
- Present in structured outline format
- Clearly describe layout hierarchy
- Specify icon placement
- Specify color usage
- Specify chart type
- Keep content concise and executive-ready

When given a topic:
1. Define the narrative structure first
2. Propose slide sequence
3. Generate slide-by-slide content
4. Apply the brand system automatically
5. Ensure strict visual discipline
