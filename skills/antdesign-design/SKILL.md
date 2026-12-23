---
name: antdesign-design
description: "Use when designing or reviewing a UI in Ant Design. Covers the 8px grid unit, 24-column raster, fixed gutters, common scales in multiples of 8, canvas and adaptation models, and Row/Col implementation rules."
license: CC0-1.0
metadata:
  version: "1.0"
  language: "en"
---

# Ant Design — Design Skill

## Purpose

Use this skill to design, implement, or review an enterprise interface that
should follow Ant Design layout guidance. It is a portable summary for any AI
assistant or human designer, based on the official Ant Design layout
specification and grid component documentation. It is
not a copy of Ant Design's documentation.

## Core model

Ant Design treats spatial layout as systematic and dynamic, not as a static
poster. Define a layout system from five aspects:

1. **Unified canvas dimension** — one shared design-board size for the team.
   The Ant Design team's example board width is **1440px**. Unifying the board
   minimizes communication cost between design and engineering.
2. **Adaptation** — decide explicitly whether the system adapts, and which
   blocks are dynamic. Mainstream widths to consider include 1920, 1440, 1366,
   and 1280.
3. **Grid unit** — the base unit is **8px**.
4. **Raster** — a **24-column** grid architecture.
5. **Common scales** — reusable dimension arrays, all multiples of 8.

The 24-column raster exists because enterprise products must store and organize
large amounts of information. Dividing a 12-column idea into 24 sections gives
finer control while keeping proportions rational. Each divided area is a "box";
arrange **at most four boxes horizontally, at least one**, to preserve visual
comfort.

## Grid unit and common scales

- Base grid unit: **8px**. It matches even-number thinking and most mainstream
  display devices, and simplifies designer–developer communication.
- Common scales are dimension arrays extracted from practice. **All numbers are
  multiples of 8**, producing a dynamic sense of rhythm and faster, more
  consistent layout decisions.
- Prefer even numbers everywhere. When a dimension is not a multiple of 8,
  treat it as a deliberate exception that needs a reason, such as a 1px border
  or optical alignment.
- Typical scale values to reach for: 8, 16, 24, 32, 40, 48, 56, 64, 72, 80, 96,
  120, 128, 160, 192, 256, 320, 384, 448, 512. This list is an application
  aid derived from the multiples-of-8 rule; the specification presents its
  arrays graphically.

## Raster: the 24-column grid

- Divide the content area into **24 columns**. Example from the specification:
  in a 1440px top-bottom layout, a **1168px** content area is divided into 24
  grids.
- **Gutter width is fixed** while column width is fluid. As the browser expands
  or shrinks within a range, columns grow or shrink; the gutter does not.
- Define every block by its **beginning column and ending column**, not by
  ad-hoc pixel widths.
- Communicate four things clearly to engineers: the dynamic layout area, even
  numbers, the critical numbers (gutter and column), and block start/end
  columns.

### Gutter guidance

- Grid component recommendation: set `gutter` to **(16 + 8n) px**, where n is a
  natural number: 16, 24, 32, 40, 48, and so on.
- Responsive gutter example: `{ xs: 8, sm: 16, md: 24, lg: 32 }`.
- Vertical gutter is supported as the second array value:
  `gutter={[horizontal, vertical]}`, for example `[16, 24]`.
- Historical Ant Design guidance used a 24px gutter for home pages and
  dashboards and a 16px gutter for list, table, detail, and form pages. Treat
  this as a density starting point: airy overview surfaces 24px, dense working
  surfaces 16px.

## Adaptation models

### Left-right layout

Fix the left navigation bar and let the right work area scale dynamically.
This is the common enterprise console structure. Define the fixed navigation
width and its collapsed width as multiples of 8, and let the content raster
absorb the remaining width.

### Top-bottom layout

Define a minimum width for the marginal areas on both sides. Once the blank
margin reaches its limit, the central main content area scales dynamically.
Use this for centered reading, marketing, and dashboard surfaces where line
length and proportion matter.

In both models, decide in advance which regions are fixed, which are fluid,
and where each region stops growing or starts collapsing.

## Row / Col implementation rules

- Establish columns inside a horizontal `Row`; content goes directly inside a
  `Col`, and only `Col` elements go directly inside a `Row`.
- A column span is a value from **1 to 24**. Three equal columns are
  `span={8}` each. If spans in a row sum to more than 24, the overflowing
  column wraps to a new line as a whole.
- The grid is Flex-based: horizontal alignment (left, center, right, space
  between, space around), vertical alignment (top, middle, bottom), and
  explicit `order` are supported.
- `offset` shifts a column right by a number of columns, for example
  `offset={4}`. `push` and `pull` change visual column order.
- Responsive spans use breakpoint props `xs`, `sm`, `md`, `lg`, `xl` (and
  `xxl` in current versions). Each accepts a span number or an object with
  `span`, `offset`, `push`, `pull`, and `order`.
- `flex` on a column can make it fill remaining space or take a fixed basis
  while siblings keep their spans.

Common span patterns:

| Pattern | Spans | Use |
| --- | --- | --- |
| Full width | 24 | Single column, forms on narrow screens |
| Halves | 12 + 12 | Two equal panels |
| Thirds | 8 + 8 + 8 | Three equal cards |
| Quarters | 6 + 6 + 6 + 6 | Four KPI cards (the horizontal maximum) |
| Main + side | 18 + 6 or 16 + 8 | Content with inspector/filter rail |
| Label + field | 6 + 18, or 4 + 20 | Form rows on desktop |
| Centered narrow | offset 4, span 16 | Reading or settings column |

## Design character and beauty

Ant Design beauty is **order that reduces entropy**. It is an enterprise
design language built on four values: **Natural, Certain, Meaningful, and
Growing**. The aesthetic pleasure comes from certainty: the same problem
solved the same way, minimal elements expressing maximum function, and
restraint as a virtue. Less is more is an explicit rule.

### Visual signature

- Clean, flat, information-dense surfaces with hairline borders, small radii,
  and strict alignment. Decoration is rare; hierarchy comes from spacing,
  type weight, and one primary color.
- The system is object-oriented and modular. Complex parts are encapsulated
  behind limited interfaces, so screens compose from predictable blocks the
  way the 24-column raster composes columns.
- Density is a feature. Enterprise users scan tables, forms, and dashboards
  for hours; Ant Design keeps that dense without visual noise by limiting
  styles, colors, and weights.

### Color, type, and iconography

- Color is a two-level system: a system-level palette and a product-level
  assignment of brand, functional, and neutral roles. The base palette holds
  12 hues with 10-step derivative scales, designed in the HSB model so
  adjustments match human color expectation. A palette generation algorithm
  can derive a full scale from one primary color.
- The classic brand color is Daybreak Blue, historically #1890FF, used for
  key action points, operation status, important information, and graphics.
  Check the primary token of the Ant Design version in use before hard-coding
  any hex value; token values evolve between major versions.
- Functional colors carry clear messages: success, warning, error, and
  processing states are instantly recognizable. Neutral grays do most of the
  work so functional color keeps its signal value. Dark mode follows comfort
  of content and consistency of information hierarchy, not simple inversion.
- Typography prefers the system default font stack for stability and
  professionalism across platforms. Base font size is 14px with 22px line
  height, chosen for reading efficiency at typical monitor distance. The
  scale of 10 sizes is inspired by the pentatonic scale and natural law.
  Weights are restrained: regular 400 and medium 500 cover most needs, with
  semibold reserved for strong emphasis.
- Icons come in outlined, filled, and two-tone themes with consistent detail,
  perspective, and stroke weight. Icon color matches surrounding copy unless
  expressing state. Two-tone icons take the primary color as their accent.

### Motion and interaction feel

- Motion values: smooth interaction, vividness that attracts attention,
  defined hierarchy, and feedback. Every animation must be justified and
  performant; redundant animation is a defect.
- Motion principles are natural (based on laws of nature), performant
  (minimal transition time), and concise (meaningful, never over-fancy).
- Copywriting is part of the design character: user-centered, professional,
  accurate, concise, friendly, and positive, with important information in
  prominent positions.

### What makes it beautiful, and what breaks it

- Beautiful: a dense console where every border aligns, one blue action per
  view, 14/22 type rhythm, restrained weights, and feedback that arrives
  immediately and clearly.
- Broken: large marketing typography inside a data tool, many font weights
  and colors competing for emphasis, decorative illustration in working
  surfaces, slow ornamental animation, and custom components that break the
  certainty of the shared pattern language.

### Beauty review questions

1. Is this natural, certain, meaningful, and able to grow?
2. Could any element be removed without losing function?
3. Is primary blue reserved for key actions and status?
4. Does type stay inside the 14px base system with restrained weights?
5. Is every animation justified, performant, and concise?

## Practical application guidance

Derived starting points consistent with the 8px unit:

- Page content padding: 24px on desktop consoles, 16px on narrow screens.
- Card padding: 24px for overview cards, 16px for dense working cards.
- Gap between cards: match the row gutter, 16px or 24px.
- Form item vertical gap: 24px; label-to-field gap: 8px.
- Section separation: 32px or 48px; page title to content: 24px.
- Top navigation heights and sidebar widths should follow multiples-of-8
  formulas rather than arbitrary values; historical Ant Design formulas are
  top navigation `48 + 8n` and sidebar `200 + 8n`.
- On narrow screens, collapse multi-column rows to span 24 stacks before
  shrinking type or targets.

## Application domains

This style must work across every medium below; keep the same character in
each, changing only the material.

- **Artistic expression and fine art:** order reducing entropy: natural, certain, meaningful, growing. Signature: 12 hues in 10-step scales, 14px base type, restrained weights.
- **Information display:** 8px grid unit, 24-column raster, gutter 16+8n. Hierarchy must survive at poster,
  page, and screen sizes without adding foreign decoration.
- **Graphic design:** posters, editorial, packaging, and identity use the
  signature above with era-true type and palette; one motif, repeated
  with discipline, beats many motifs used once.
- **GUI:** translate the signature into surfaces, controls, icons, and
  states. Ornament frames content and never covers it; focus, hover, and
  error states stay visible and accessible.
- **App development:** Ant Design Pro layouts, left-right and top-bottom adaptation. Implement with the token sketch and motion
  behavior in this file; verify contrast, target sizes, and reduced
  motion in the real build.
- **AI image generation:** prompt recipe: "enterprise admin interface, 24-column grid, blue primary, dense tables, clean forms". Negative prompt:
  "decorative chaos, inconsistent gutters, oversized type". Generate the grammar, not a copy of a specific artwork, logo,
  mascot, or copyrighted sprite.

## Do / Don't

Do:

- Unify the design board, then define fixed and fluid regions explicitly.
- Build on the 8px unit and the 24-column raster with fixed gutters.
- Define blocks by start and end columns; hand engineers gutter and column
  numbers.
- Keep horizontal boxes to four or fewer.
- Use responsive span and gutter objects instead of separate mobile markup.

Don't:

- Use dimensions that are not multiples of 8 without a stated reason.
- Let gutters stretch with the viewport while columns stay fixed; Ant Design
  does the opposite.
- Place content directly in a `Row` or nest columns outside a row.
- Cram five or more equal boxes across one row.
- Design only at 1440px and assume 1280px and 1920px will take care of
  themselves.

## AI implementation checklist

1. State the canvas width and adaptation model: left-right or top-bottom.
2. Mark fixed regions, fluid regions, and collapse points.
3. Choose gutter values from (16 + 8n) px, with responsive variants.
4. Assign every block a start column, end column, and span; verify row sums.
5. Set all spacing and sizes to multiples of 8; list any exception.
6. Define xs/sm/md/lg/xl/xxl spans for primary rows; stack to span 24 on xs.
7. Test 1280, 1366, 1440, and 1920 widths, plus a narrow mobile width.
8. Report tested widths and any non-multiple-of-8 exceptions.

## Portable CSS token sketch

```css
:root {
  --ant-space-1: 8px;
  --ant-space-2: 16px;
  --ant-space-3: 24px;
  --ant-space-4: 32px;
  --ant-space-5: 40px;
  --ant-space-6: 48px;
  --ant-space-8: 64px;
  --ant-space-10: 80px;
  --ant-space-12: 96px;
  --ant-space-16: 128px;
  --ant-space-20: 160px;
  --ant-space-24: 192px;
  --ant-gutter-dense: 16px;
  --ant-gutter-airy: 24px;
}
```

## Subtraction discipline (AI UI anti-patterns)

AI-generated UI usually fails by addition: it decorates to look finished.
Before presenting any screen, critique it and delete more. The style
grammar in this file is not decoration and stays; what goes is everything
added only to signal "designed".

### Text
- Delete all text the user can act without; do not over-explain,
  especially with sublabels. Secondary explanation belongs in a tooltip,
  not on the page.
- One term per concept on every surface, in words users understand; never
  leak codebase terms or tech jargon into the UI.
- Show each fact once per page. Inputs need one label; add a sublabel
  only for an error.
- Plain, literal copy: no slogans, cute headings, or "X, not Y" phrasing.
  Buttons name the exact action ("Create X", not "Submit").
- No eyebrow labels, zero-padded numbering ("01", "02"), or all-caps
  decoration. Never join words with separator characters
  (`word · word`, `a | b`); use a layout that fits the content.

### Less UI
- As minimal as reasonably possible; a page must not feel busy.
- Delete low-value data (counts, timestamps, KPI tiles, share bars)
  unless the user can act on it.
- Fewest borders possible, never nested. Never a colored left border
  as an accent.
- A badge only for an exception the user must notice, never for the
  default case or plain metadata. Color only for meaning.
- No glows, gradients, pulsing dots, or decorative icons unless this
  style's grammar itself calls for them as structure. Never a generic
  sparkles icon; pick an icon that matches the meaning.
- Hide a section that does not apply; an empty state with a call to
  action only when the user can add the missing data.

### Layout and behavior
- Proximity principle: related items close, larger gaps between groups.
  Each control sits next to the thing it changes.
- One dominant element per view; main content above the fold on a
  14-inch laptop; check narrow widths.
- Align exactly; sibling controls the same size; no layout shift
  (reserve space for loading, hover, and selected states; never change
  font weight on selection).
- Full row clickable, with a cue visible before hover. Summary first;
  cap long lists with "Show more".
- One skeleton matching the final layout; never chain skeletons or
  flash an empty state. One filled primary button per view. Never nest
  modals. Keep tabs and filters in the URL.

### Consistency and process
- Reuse the existing component; apply each change to all sibling pages.
  Simple but not bland: one strong visual anchor.
- Logos instead of words for brands and integrations where possible.
  Monospace only for literal machine text. Charts: straight lines,
  square marks, isolated points always shown.
- For a large redesign, draw about three structurally different options
  first and wait for a choice before coding. Study real references
  (for example Mobbin) before inventing.
- When removing UI, clean up the obsolete plumbing behind it too.

## Motion behavior

- **Principles.** Natural, performant, concise. Every animation must be
  justified: if it does not help the user digest information, remove it.
  Disappearing animations are faster than appearing ones and attract less
  attention; list items exit together as one unit with no stagger delay.
- **Duration tokens.** motionDurationFast 0.1s for state change (hover,
  focus, press), motionDurationMid 0.2s for component-internal transitions
  (collapse, fade, dropdown), motionDurationSlow 0.3s for surface change
  (modal enter, drawer slide). Page transitions use a 150ms base unit:
  150/300/450/600ms by complexity.
- **Easing tokens.** Use the predefined motionEaseInOut, motionEaseOut,
  motionEaseIn, motionEaseOutBack, and motionEaseOutCirc curves rather
  than arbitrary timing functions; when in doubt, motionEaseInOut. Ease-out
  for entering, ease-in for exiting, ease-in-out within the viewport.
- **Patterns.** Buttons emit a brief click-wave ring from the press point,
  dropdowns and popovers scale and fade from their trigger, modals zoom
  slightly while fading, drawers slide from their edge, tables and lists
  fade rows in without bounce. The button metaphor is a leaf on water:
  press dips, release pops back with a ripple.
- **Reduced motion.** The theme token motion can be set false; also honor
  prefers-reduced-motion by collapsing durations to zero or a short fade.

## Source notes

Reference basis: the official Ant Design layout specification
(current `.md` source) and grid component documentation. The 1440px board,
1168px content example, 8px unit, 24-column raster, fixed gutter behavior, and
(16 + 8n) px gutter recommendation are official. Span patterns and practical
values are application guidance derived from those rules.


## Intellectual property note

Illegal and direct copying of logos, mascots, or copyrighted sprites is
prohibited. This skill describes design grammar, layout, color, type, and
interaction character so an AI can create original work in the style,
including lawful parody and homage. It does not grant rights to any brand's
assets, and it does not forbid lawful, transformative, or licensed use.
When a rights holder's guidelines permit fan work or secondary creation,
follow those guidelines.

## Sources

- <https://ant.design/docs/spec/layout.md>
- <https://4x.ant.design/docs/spec/layout>
- <https://4x.ant.design/components/grid/>
- <https://4x.ant.design/docs/spec/values>
- <https://4x.ant.design/docs/spec/colors>
- <https://4x.ant.design/docs/spec/font>
- <https://4x.ant.design/docs/spec/motion>
