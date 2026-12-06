# Brand tokens

This file holds the visual identity the deck uses. The values below are a neutral default: black, gray, neon green and white. **If the user has a brand, brandbook or design system, replace this default with theirs** (see "Replacing the default" at the end). The rest of the skill refers only to the token names, so swapping values here is enough.

## Palette (default)

| Token | Hex | Role |
|---|---|---|
| Ink | `#111111` | Cover, closing and divider backgrounds; headlines and body text on light slides |
| Graphite | `#5C5C5C` | Secondary text, captions, labels on light slides |
| Mist | `#F2F2F2` | Context panels and card fills on light slides; neutral bar tracks |
| Paper | `#FFFFFF` | Content slide background; text on Ink |
| Signal | `#39FF14` | The single accent: highlight one number, one card, one marker. ~10% of a slide at most |

Near-black instead of pure `#000000`: softer on screens and projectors, same authority.

### Verified contrast (WCAG)

| Pair | Ratio | Use |
|---|---|---|
| Ink on Paper | 18.9:1 | Any text |
| Paper on Ink | 18.9:1 | Any text |
| Ink on Mist | 16.9:1 | Any text |
| Graphite on Paper | 6.7:1 | Secondary text, captions |
| Graphite on Mist | 6.0:1 | Secondary text in panels |
| Signal on Ink | 13.9:1 | Accent numbers and words on dark slides |
| Ink on Signal | 13.9:1 | Text inside an accent card or pill |
| Signal on Paper | 1.4:1 | **Never for text or thin lines.** On white, Signal only appears as a filled shape carrying Ink text |

### Color rules

- Cover and closing: Ink background, Paper text, one Signal accent (a small square, an underline bar or one word).
- Section dividers: alternate Ink and Signal backgrounds so the deck doesn't feel monotone. On a Signal divider all text is Ink.
- Content slides: Paper background, Ink headlines, Graphite secondary text.
- Panels and cards on Paper: Mist fill, no outline. On Ink slides, cards use `#1E1E1E` or a Paper outline at 20% opacity.
- KPI grids: Ink cards with Paper numbers; at most one Signal card with Ink numbers for the value that matters most.
- Trend direction is never carried by color alone: always an arrow (▲/▼) and a sign (+/−). The palette has no red or green for good/bad, on purpose.
- At most one accent (Signal) per content slide, plus the neutrals.
- Bar charts: Mist track, Ink fill; Signal fill only for the bar the slide is about.

## Typography (default)

Font: **Inter** (free, Google Fonts). Fallback: Arial or Helvetica. If the destination can't embed or load Inter (some PowerPoint installs), say so and use the fallback.

| Element | Size | Weight |
|---|---|---|
| Cover / section title | 48–72 pt | SemiBold |
| Section ghost number | 80–120 pt | SemiBold, ~15–20% opacity |
| Slide headline | 28–36 pt | SemiBold |
| Subtitle | 16–20 pt | Medium |
| KPI number | 60–80 pt | Bold |
| KPI label | 11–13 pt | Regular, UPPERCASE, letter-spaced |
| Body / context | 13–15 pt | Regular |
| Delta / annotation | 13–15 pt | Medium |
| Caption | 10–11 pt | Regular |

## Logo

None by default. If the user provides a logo file, place it small, top-left on the cover and bottom-right on the closing slide. Never approximate a logo with generic shapes.

## Replacing the default

When the user has their own identity:

1. Ask for the source: a brandbook PDF, a design-system page or tokens file, a link, or just hex values and font names. Read it if you can.
2. Map their colors to the five roles: a dark base (Ink), a muted text color (Graphite), a light surface (Mist), a background (Paper) and one or two accents (Signal). If they have two accents, alternate them on dividers and KPI cards.
3. Check contrast for every text/background pair you will use (4.5:1 for body text, 3:1 for text ≥ 24 pt). Record the pairs that fail, as the table above does for Signal on Paper, and keep text off them.
4. Keep their rules where they conflict with this file: their status colors, their logo placement, their fonts. Brand rules win.
5. If their brand has no neutral gray, use the dark base at 10–15% opacity for tracks and a thin outline in the dark base for panels instead of a gray fill.
6. Rewrite this file with their values, or keep a copy next to it (e.g. `brand-<name>.md`) and tell the skill which one to use.
