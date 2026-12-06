---
name: presentation-maker
description: Turns a report, analysis, data summary, briefing or a loose topic into a visual-first slide deck with a clear narrative arc that ends in an action plan, using a neutral default identity or the user's own brand or design system. Delivers to whatever destination the user picks (native slides editor, Google Slides, PowerPoint/.pptx, PDF, HTML). Use whenever someone asks for slides, a deck, a presentation or a PPT from content or data, in any language, even without saying "presentation".
---

# Presentation Maker

Turns reports, analyses, data summaries, briefings or a stand-alone topic into a polished, visual-first deck.

The visual identity lives in `references/brand.md`: a neutral default (black, gray, neon green, white) that is replaced by the user's brand or design system when they have one. The rest of this file refers only to token names (Ink, Graphite, Mist, Paper, Signal).

## Works in any assistant

This skill assumes only that you can read the user's messages and write text. Use extra capabilities when they exist (a native slides editor, code execution to build a .pptx, a connection to Google Drive or Microsoft 365, rendering slides to images for QA). When they don't, deliver the best text output for the chosen destination (see "Destination") and say what the user has to do to finish it.

## Language

Reply in the language the user writes in, and write the slides in that language unless they ask for another. Format numbers in the audience's locale (e.g. `28,649` and `28.6%` in English; `28.649` and `28,6%` in Portuguese or Spanish).

---

## Design philosophy

**Visual over textual.** Shapes and large numbers carry the meaning. Text on a slide is context: it enters fast and exits fast.

**Breathing room is the design.** Empty space is intentional. Never fill every inch.

**Sandwich structure.** Ink for cover and closing. Section dividers alternate Ink and Signal. Paper for content. Rhythm: Ink → Paper → Signal → Paper → Ink.

**Typographic impact.** Dividers use one or two words at 48–72 pt. Data slides use the number itself as the visual at 60–80 pt.

**One idea per slide.** If a slide needs two things, it needs two slides.

**Data is drawn, not pasted.** Data visualization is built from rectangles and text boxes, never chart objects or screenshots of charts. That keeps slides editable, on-brand and proportional to the real numbers. Photos supplied by the user can anchor a cover or transition slide; a metric, trend or finding is always drawn.

---

## Slide type library

Every slide is one of these types. Mix them; never repeat the same layout on consecutive slides.

### 1. Cover
- Full Ink background.
- Title 48–64 pt SemiBold, Paper, left-aligned. Subtitle (period, scope) 16–20 pt Medium, Paper.
- One Signal accent: a small square, a short bar under the title, or one highlighted word.
- Optional logo, only if the user supplied one.
- 3–4 elements total; the rest is whitespace.

### 2. Section divider
- Full-bleed background, alternating Ink and Signal between consecutive dividers.
- Section label 12 pt UPPERCASE, letter-spaced, top-left.
- Section title 48–60 pt SemiBold, left-aligned, mid-height.
- Optional ghost number 100–120 pt at 15–20% opacity, right side.
- Text color: Paper on Ink, Ink on Signal. Nothing else on the slide.

### 3. Statement
- Paper background. One sentence or headline, 40–56 pt SemiBold Ink.
- No bullets, no secondary text.
- Optional small Signal square in a corner as an anchor.
- Use it before a data section to prime the audience.

### 4. KPI scorecard (2×2 or 2×3)
30% context panel left + 70% metrics grid right.
- Left panel: Mist fill, rounded. Headline 20–24 pt SemiBold Ink, 2–3 lines of context 13 pt. ~25 words max.
- Right grid: Ink cards with rounded corners. Value 60–72 pt Bold Paper, label 11 pt UPPERCASE Paper, optional delta 13 pt Medium with ▲/▼ and a sign.
- At most one Signal card (Ink text) for the number that matters most. Max 4 cards (2×2 preferred).

### 5. Single KPI callout
- Value 72–80 pt Bold Ink, centered or left-aligned; a short Signal bar beside or under it.
- Label 14 pt UPPERCASE Graphite. Optional delta 18 pt Medium with arrow and sign.
- Paper background; nothing competes with the number.

### 6. Split-column finding
- Left 45%: section label 11 pt UPPERCASE Graphite; finding headline 24–32 pt SemiBold Ink; 1–2 sentences 13 pt. ~30 words max.
- Right 55%: often an Ink panel. The visual: proportional bars, percentage fills or simple shapes, in Paper with Signal for the one element the finding is about.

### 7. Horizontal bar / progress chart
- Labeled rectangles of equal height, lengths proportional to the values (calculated, never eyeballed).
- Track: Mist. Fill: Ink. Signal only for the bar the slide is about.
- Label inside or beside each bar 12 pt, value 20 pt Bold. Gaps ~0.1".
- Title 24 pt SemiBold Ink.

### 8. Insights list
30% context panel left + 70% item list right.
- Left: Mist panel, headline 20–24 pt SemiBold, optional 1–2 sentence framing.
- Right: 3–4 items. Each: small 0.22"×0.22" square (Ink; Signal for the most important one) + heading 14 pt UPPERCASE SemiBold + 2-line description 12 pt Graphite. ~0.5" between items. No bullets.

### 9. Action plan (always the last content slide)
- Ink header strip at the top: "ACTION PLAN" (translated), 14 pt UPPERCASE Paper.
- 3–5 cards in a row or 2-column grid, Mist fill, rounded: action 14 pt SemiBold, owner 12 pt, deadline 12 pt, and a status pill where the word carries the meaning: "Done" (Signal fill, Ink text), "In progress" (Ink fill, Paper text), "Late" (Paper fill, Ink 1.5 pt outline, Ink text).
- Presenter name and date at the bottom, 11 pt Graphite.

---

## Storytelling arc

```
Cover             Title, period, author
  Statement       The central question or problem
  KPI scorecard   The 3–4 numbers that define the period
  Divider         Findings
  Findings        One per slide (split-column, single KPI, bars)
  Divider         Diagnosis
  Insights list   What the data means together
  Action plan     What we will do
```

Always put a divider between major narrative sections: it gives the audience a beat.

Never skip the diagnosis. Going from raw data straight to actions loses the audience. The synthesis slide is what makes a deck persuasive and not just informative.

If the input is a topic rather than data (a proposal, an update, an explainer), keep the same arc and swap the KPI scorecard and findings for statement, insights and split-column slides carrying the user's key points.

---

## Workflow

### Step 1 — Settle destination, brand and content

Ask in one message, only for what isn't already clear:

1. **Destination**: where will the deck be presented or shared? (See "Destination".)
2. **Brand**: use the neutral default, or do they have a brand, brandbook or design system? If so, follow "Replacing the default" in `references/brand.md` before planning.
3. **Audience and goal**: who is in the room and what should they decide or do afterwards?

Then parse the input. Whether it's a formal report or a rough brief, extract: time period and scope; key metrics (current value, previous period, target); main findings, positive and negative; context and open questions; recommended actions, if present.

If the input is a topic with no data behind it, ask for the handful of points or numbers the deck should center on. Never invent numbers.

### Step 2 — Plan the deck

Draft a slide-by-slide outline using the type names above and show it:

```
Slide 1:  Cover
Slide 2:  Context — Statement
Slide 3:  Overview — KPI scorecard 2×2
Slide 4:  Divider — Findings
Slide 5:  Finding 1 — Split-column
Slide 6:  Finding 2 — Single KPI
...
Slide N:  Divider — Diagnosis
Slide N+1: Synthesis — Insights list
Slide N+2: Action plan
```

**Get confirmation before building.**

### Step 3 — Build

Follow the path for the destination. Sizes below assume a 16:9 slide of 10" × 5.625" with a 0.4" margin.

**If you can run code (best path for .pptx, Google Slides and PDF):** build a .pptx with a library such as `pptxgenjs` (Node) or `python-pptx`. If your environment has its own guidance for building PowerPoint files, read it first. Core patterns with pptxgenjs, using the default tokens:

```javascript
const T = { ink: '111111', graphite: '5C5C5C', mist: 'F2F2F2', paper: 'FFFFFF', signal: '39FF14' };
const W = 10, H = 5.625, M = 0.4;
pptx.defineLayout({ name: 'WIDE', width: W, height: H }); pptx.layout = 'WIDE';

// Ink background slide
slide.background = { color: T.ink };

// KPI card: rounded rectangle + big number + label
slide.addShape(pptx.shapes.ROUNDED_RECTANGLE, {
  x: 3.5, y: 1.0, w: 2.1, h: 1.7, fill: { color: T.ink }, line: { color: T.ink }, rectRadius: 0.08 });
slide.addText('28.6%', { x: 3.5, y: 1.0, w: 2.1, h: 1.1, fontFace: 'Inter', fontSize: 52, bold: true,
  color: T.paper, align: 'center', valign: 'middle', margin: 0 });
slide.addText('MONTHLY ACTIVE RATE', { x: 3.5, y: 2.0, w: 2.1, h: 0.3, fontFace: 'Inter', fontSize: 11,
  color: T.paper, align: 'center', charSpacing: 2, margin: 0 });

// Context panel
slide.addShape(pptx.shapes.ROUNDED_RECTANGLE, {
  x: 0.3, y: 0.5, w: 2.8, h: 4.6, fill: { color: T.mist }, line: { color: T.mist }, rectRadius: 0.1 });

// Proportional progress bar (never eyeballed)
const VALUE = 28.6, TARGET = 35, TRACK_W = 6.0;
slide.addShape(pptx.shapes.RECTANGLE, { x: 3.6, y: 3.2, w: TRACK_W, h: 0.32,
  fill: { color: T.mist }, line: { color: T.mist } });
slide.addShape(pptx.shapes.RECTANGLE, { x: 3.6, y: 3.2, w: TRACK_W * (VALUE / TARGET), h: 0.32,
  fill: { color: T.ink }, line: { color: T.ink } });

// Ghost number on a divider
slide.addText('02', { x: 5.5, y: 0.6, w: 4.0, h: 4.0, fontFace: 'Inter', fontSize: 120, bold: true,
  color: T.paper, transparency: 85, align: 'center', valign: 'middle', margin: 0 });
```

Text rules: never `autoFit: true`; fixed sizes, and reduce the font size if the text is long. Body `fontSize: 13`, `lineSpacingMultiple: 1.3`. All-caps labels SemiBold with `charSpacing: 1.5`.

**If the destination is a native slides editor in your assistant:** create the deck there, slide by slide, applying the same types, tokens and sizes.

**If you can't run code or create files:** deliver a build spec per slide (type, every text string, colors by token and hex, sizes, positions in inches, bar widths already calculated) that the user or another tool can follow, or a Markdown slide deck (Marp or reveal.js syntax) when the user is fine with HTML slides.

### Step 4 — QA

If you can render the deck to images (for example LibreOffice to PDF, then PDF to JPG), look at every slide. Otherwise review the build spec against this list:

- [ ] Text stays inside its shape, no overflow
- [ ] No slide has more than ~3 visual zones
- [ ] Gaps between elements ≥ 0.3"; consistent 0.4" left margin on content slides
- [ ] Every text/background pair is one of the verified pairs in `brand.md` (no Signal text on Paper)
- [ ] Bar lengths are proportional to the actual values
- [ ] No bullet points anywhere
- [ ] Colors and fonts match `brand.md` exactly

### Step 5 — Deliver

See "Destination". Share the link or the file, and in one or two lines say anything the user must finish themselves (upload, font install, logo).

---

## Destination

The user chooses. Ask if it isn't obvious.

| Destination | How to deliver |
|---|---|
| Native slides editor in the assistant | Build there directly |
| Google Slides | Build a .pptx and upload it through a Google Drive connection with conversion to Google Slides, if one is available; otherwise send the .pptx and tell the user to open it with Google Slides |
| PowerPoint or Keynote | A .pptx file (Keynote opens .pptx) |
| PDF | Build the .pptx and export to PDF; or send the .pptx if you can't convert |
| HTML / web | A Markdown deck in Marp or reveal.js syntax, or a self-contained HTML page |
| No file support at all | The per-slide build spec from Step 3 |

---

## Slide count

| Input | Slides |
|---|---|
| Single metric, short update, focused topic | 5–8 |
| Weekly / sprint | 8–12 |
| Monthly / quarterly | 12–18 |
| Annual review | 18–25 |

## Quality checklist

- [ ] Sandwich: Ink cover and closing, dividers alternating Ink and Signal, Paper content
- [ ] Every content slide uses a named type
- [ ] Zero bullets and no paragraphs on slides; ~25 words max of body text per content slide
- [ ] All data viz built from shapes and text
- [ ] Colors and font match `brand.md`
- [ ] Dividers separate major sections
- [ ] A diagnosis section precedes the action plan
- [ ] The deck ends with the action plan
- [ ] Delivered to the destination the user chose

## Anti-patterns

- Bullets or paragraph text on slides
- Chart objects or chart screenshots for data viz
- More than 3 visual zones competing on one slide
- The same layout on consecutive slides
- Decorative stripes or accent lines under every title
- Signal as text or thin lines on Paper (1.4:1 contrast)
- Red/green to signal good/bad; use arrows and signs
- `autoFit: true` on text boxes
- Eyeballed bar lengths
- Skipping the diagnosis before the action plan
- Inventing numbers for a topic-only deck
