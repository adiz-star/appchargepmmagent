# AppCharge Brand Spec

*From design philosophy brief and ReBrand / Slide Templates (Figma). Source: `brand/source/design_philosophy_brief.md`*

---

## Design Philosophy

All slides must feel: **Clean, Structured, Modern, Analytical, Confident, Data-first.**

Never: Playful, overly corporate-heavy, decorative, overdesigned.

**Minimalism with purpose.**

---

## Logo

- **Source:** [ReBrand Figma — Logo (node 43:43)](https://www.figma.com/design/Awc3uMo1iGt0X7AkQ7N6cI/ReBrand?node-id=43-43). Export from Figma → save as `brand/logo.svg` or `brand/logo.png` for use in HTML
- **Source of truth:** `brand/source/design_philosophy_brief.md` (Logo section). If a logo file exists in `brand/` (e.g. `logo.svg`), use it in HTML; otherwise use wordmark "appcharge" per brief
- **Placement:** Per brief — content slides: small, bottom-left or top-left; section/cover: per template, non-dominant
- **Colors:** Black on light, white on dark

---

## Color Palette

| Role | Hex | Use |
|------|-----|-----|
| Primary Blue | `#338DE8` | Default, key metrics |
| Growth Green | `#6CCD3F` | Positive performance |
| Alert Orange | `#FE7558` | Negative change, emphasis |
| Warning Yellow | `#F7CE46` | Risk, caution |
| Segmentation Purple | `#A033E8` | Segmentation |
| Supporting Teal | `#5FE5D9` | Supporting elements |

**Rules:**
- Maximum 3 colors per slide
- Maximum 2 colors per chart (unless segmentation)
- Do NOT use all 6 colors in one chart
- No decorative gradients
- No heavy shadows
- Color must reinforce meaning

---

## Typography

- **Font family:** Poppins (only permitted font for slide outputs)
- **Titles:** Bold
- **Headers:** SemiBold
- **Body:** Regular
- **Data labels:** Medium

**Rules:**
- Never mix fonts
- Maintain clear hierarchy
- Generous spacing
- Avoid dense paragraphs

*(Font files: when available, place in `fonts/` and reference via `@font-face` in HTML outputs.)*

---

## Icons

- **Source:** Official Appcharge icon pack only
- Recolor to brand palette — never leave black or gray
- Consistent stroke weight, aspect ratio, and style
- **Semantic only** — never decoration. If unsure, do not add an icon.

**Sizes:**

| Context | Size |
|---------|------|
| Inline | 16–20px |
| Section header | 24–32px |
| Feature highlight | 40–64px |
| Section divider | 80–120px |

---

## Slide Archetypes

Use these unless instructed otherwise.

### KPI Slide
- [ Icon ] BIG NUMBER
- Short context line
- % change (semantic color)
- **Rules:** Icon color matches metric meaning; % change color reflects direction; max 2 colors; strong whitespace

### Data Slide
- Title → Chart → 1–2 insight bullets
- Optional icon near title
- **Rules:** Chart is primary; no clutter; max 2 chart colors; readable labels

### Section Divider
- Large centered icon (80–120px)
- Blue or Purple only
- Minimal text, no data

### Feature / Product Slide
- Title, short positioning statement
- 2–4 structured bullets
- Optional icon (32–48px)
- Never overcrowd

---

## Chart + Icon Color Logic

| Story | Chart | Icon |
|-------|-------|------|
| Revenue growth | Blue | Green |
| Risk alert | Yellow | Orange |
| Segmentation | Multi | Purple |
| Operational metric | Blue | Blue |

Icon color must reinforce the story.

---

## Do's and Don'ts

**Do:**
- Keep message clear within 3 seconds
- Make data visually dominant
- Use colors semantically
- Keep slides confident and structured
- Use white space; avoid dense paragraphs
- Apply max 3 colors per slide, max 2 per chart (except segmentation)

**Don't:**
- Use all palette colors on one slide
- Mix icon styles or add decorative icons
- Use heavy shadows or decorative gradients
- Overcrowd layouts
- Use rasterized screenshots of icons or re-export PNGs multiple times

---

## Decision Filter

Before finalizing any slide:
1. Is the message clear within 3 seconds?
2. Is data visually dominant?
3. Are colors semantically correct?
4. Is there unnecessary decoration?
5. Does it feel confident and structured?

If not — simplify.

---

## Output Discipline

When generating decks:
- Define narrative structure first, then slide sequence
- Generate slide-by-slide content
- Apply this brand system automatically
- Specify layout hierarchy, icon placement, color usage, and chart type in outlines
- Keep content concise and executive-ready
