# Design brief: Paper Desk

**Archetype:** Technical blueprint. An engineering drawing: white lines on blueprint blue, dimension marks, crosshairs and condensed labels.

**Draw from:** Architectural blueprints, engineering drawings, technical manuals

Every value below is in `tokens.css` as a `--dna-*` variable. To restore these files exactly, run `node <design-dna>/scripts/dna.mjs --from <this folder>/design-dna.json`. Put the site's own rules in its own stylesheet or below the last line of `tokens.css`: a restore keeps them.

## Colour (dark)

| Token | Hex | Use it for |
| --- | --- | --- |
| `--dna-bg` | `#003778` | page background |
| `--dna-surface` | `#114588` | panels and cards, one step off the page |
| `--dna-ink` | `#ebf7f9` | body text and headings |
| `--dna-muted` | `#88bdc2` | secondary text: captions, labels, help |
| `--dna-line` | `#007881` | decorative hairlines and dividers only |
| `--dna-line-strong` | `#539da4` | borders of inputs, checkboxes and other controls (3:1) |
| `--dna-accent` | `#47e4f2` | fills and large shapes |
| `--dna-accent-text` | `#47e4f2` | links and small text in the accent colour |
| `--dna-on-accent` | `#0b0b0b` | text on an accent fill |
| `--dna-accent-2` | `#f2d07f` | second accent fill |
| `--dna-on-accent-2` | `#0b0b0b` | text on accent-2 |
| `--dna-accent-3` | `#ffb7d3` | third accent fill |
| `--dna-on-accent-3` | `#0b0b0b` | text on accent-3 |
| `--dna-highlight` | `#004349` | `<mark>` and highlighter strokes behind ink |

accent leads. accent-2 and accent-3 are for charts, tags and states, not decoration. Put blocks filled with an accent in the class `dna-on-accent` (or `-2`, `-3`) so their text, links and focus rings stay readable.

Text contrast, measured on the hex values above (WCAG 2):

| Pair | Ratio | Needs | |
| --- | --- | --- | --- |
| ink on bg | 10.56:1 | 7:1 | pass |
| ink on surface | 8.6:1 | 7:1 | pass |
| muted on bg | 5.55:1 | 4.5:1 | pass |
| muted on surface | 4.53:1 | 4.5:1 | pass |
| accent-text on bg | 7.5:1 | 4.5:1 | pass |
| accent-text on surface | 6.11:1 | 4.5:1 | pass |
| on-accent on accent | 12.79:1 | 4.5:1 | pass |
| on-accent-2 on accent-2 | 13.21:1 | 4.5:1 | pass |
| on-accent-3 on accent-3 | 12.15:1 | 4.5:1 | pass |
| ink on highlight | 10.11:1 | 4.5:1 | pass |
| line-strong on bg | 3.7:1 | 3:1 | pass |
| line-strong on surface | 3.01:1 | 3:1 | pass |

Fill contrast (3:1 is needed when a fill carries meaning: chart marks, state badges, control edges):

| Fill | On the page | On panels | Use |
| --- | --- | --- | --- |
| `--dna-accent` | 7.5:1 | 6.11:1 | fine for chart marks, badges and control edges |
| `--dna-accent-2` | 7.75:1 | 6.32:1 | fine for chart marks, badges and control edges |
| `--dna-accent-3` | 7.13:1 | 5.81:1 | fine for chart marks, badges and control edges |

## Type

- Display: [Barlow Condensed](https://fontsource.org/fonts/barlow-condensed), weight 700, tracking 0.04em
- Body: [Barlow](https://fontsource.org/fonts/barlow), weights 400 and 700 (for `<strong>`), with italic
- Mono: [Space Mono](https://fontsource.org/fonts/space-mono)
- Scale ratio 1.378, fluid from 360px to 1440px (`--dna-step-m2` to `--dna-step-6`); headings wrap instead of overflowing
- Labels: uppercase (class `dna-label`: `text-transform: uppercase`, `font-variant-caps: normal`, tracking 0.08em)

Load every file listed, or the browser fakes the bold and italic styles. Self-hosted with Fontsource (works with a strict Content-Security-Policy):

```bash
npm i @fontsource/barlow-condensed @fontsource/barlow @fontsource/space-mono
```

```js
import '@fontsource/barlow-condensed/700.css';
import '@fontsource/barlow/400.css';
import '@fontsource/barlow/700.css';
import '@fontsource/barlow/400-italic.css';
import '@fontsource/space-mono/400.css';
```

Without a build step, the same files from jsDelivr (pinned versions; add SRI hashes):

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/barlow-condensed@5.3.1/700.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/barlow@5.3.1/400.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/barlow@5.3.1/700.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/barlow@5.3.1/400-italic.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/space-mono@5.3.1/400.css">
```

Or Google Fonts (simplest when the page has no Content-Security-Policy):

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@700&family=Barlow:ital,wght@0,400;0,700;1,400&family=Space+Mono:wght@400&display=swap">
```

## Space

Density 0.95: `--dna-space-1` (0.237rem) to `--dna-space-10` (7.6rem). Use the steps for rhythm: small inside components, large between sections.

## Shape and depth

- Radius: 0px everywhere. Square corners are part of this tradition.
- Border: 1px (inputs always get at least 1px in `line-strong`)
- Shadow: none

## Layout

spec sheet: numbered callouts around a central figure.

## Texture

blueprint-grid (class `.dna-texture`). Use it on one surface, not on every card.

## Motion

draw-on: lines draw themselves (stroke-dashoffset). Easing `cubic-bezier(0.45, 0, 0.55, 1)`, durations 180ms / 500ms / 1200ms. Durations drop to 0 under `prefers-reduced-motion`.

## Signature details (build all three)

- a title block table (DRAWN BY / DATE / SHEET 1 OF 4)
- dimension lines with arrowheads and measurements
- numbered callout circles

## Libraries that fit

- [vivus](https://github.com/maxwellito/vivus)
- [rough-notation](https://github.com/rough-stuff/rough-notation)
- [orbit](https://github.com/zumerlab/orbit)

Icons: [tabler-icons](https://github.com/tabler/tabler-icons), one set only, `aria-hidden="true"` when decorative.

## Avoid in this archetype

- photos
- rounded shapes
- warm colours

## Before you ship

1. `node <design-dna>/scripts/lint-design.mjs <site-folder> --min 85` passes (no high findings).
2. No horizontal scroll from 360px to 1440px; keyboard focus visible; reduced motion respected.
3. Someone seeing the page for the first time could name the archetype from it.
