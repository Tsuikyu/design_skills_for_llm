---
name: ibm-design
description: "Use when designing or reviewing a UI in IBM Carbon. Covers the spacing scale from 2px to 160px, the 2x grid, 16-column layout, gutter modes, breakpoints, and density guidance for enterprise product UI."
license: CC0-1.0
metadata:
  version: "1.0"
  language: "en"
---

# IBM Carbon — Design Skill

## Purpose

Use this skill to design, implement, or review an enterprise product interface
that should follow IBM Carbon layout and spacing guidance. It is a portable
summary for any AI assistant or human designer. Carbon is deliberately
structured and dense compared with consumer design systems: alignment, tokens,
and repeatable modules matter more than decorative variation.

## Core model

- Carbon spacing complements the **2x grid** and the typography scale by using
  multiples of two, four, and eight.
- Spacing is intentional negative space. The amount of space between items
  creates relationships and hierarchy: near items read as related, distant
  items read as separate, and repeated spacing patterns read as equal weight.
- Space can create content sections without divider lines. Elements with more
  surrounding space read as more important; high-importance elements may need
  extra surrounding space so they are not overlooked inside a group.
- The 2x grid starts with **16 columns** and encourages dividing by two as
  content becomes denser: 16, 8, 4, 2, 1. Three- and five-column arrangements
  are discouraged; legacy three-column scaffolding can be reproduced, but
  refactoring toward powers of two is preferred.
- A four-column structure is the backbone of most IBM experiences. Even denser
  product screens usually keep type aligned to four columns before subdividing.

## Spacing scale

Use spacing tokens in place of raw margin and padding values, on both vertical
and horizontal edges. The scale includes small increments for detail-level
component construction and large increments for page layout.

| Token | rem | px | Typical use |
| --- | ---: | ---: | --- |
| $spacing-01 | 0.125 | 2 | Hairline separation, icon optical adjustment |
| $spacing-02 | 0.25 | 4 | Label-to-helper gap, tight inline gap |
| $spacing-03 | 0.5 | 8 | Small component padding, icon-to-text gap |
| $spacing-04 | 0.75 | 12 | Compact component padding |
| $spacing-05 | 1 | 16 | Standard component padding, field padding |
| $spacing-06 | 1.5 | 24 | Card/section internal separation |
| $spacing-07 | 2 | 32 | Form item separation, gutter unit |
| $spacing-08 | 2.5 | 40 | Title-area separation |
| $spacing-09 | 3 | 48 | Space before actions, large section gap |
| $spacing-10 | 4 | 64 | Large layout separation |
| $spacing-11 | 5 | 80 | Page-level separation |
| $spacing-12 | 6 | 96 | Page-level separation |
| $spacing-13 | 10 | 160 | Exceptional editorial separation |

Rules:

- Token values do not change with screen size. At a breakpoint it is acceptable
  to jump one or more steps on the scale, for example $spacing-05 on a wide
  screen becoming $spacing-03 on a narrow screen.
- Percentages such as 50% or 33% remain acceptable for dividing a page, but
  percentage padding inside a component should generally be avoided.
- Use `center` for fluid centering between edges, `auto` where undefined space
  should grow and shrink, and the grid gutter for column separation.
- Stacking is spacing: use a stack with a token gap for equal distance between
  components or grouped items, horizontally or vertically.
- In code, spacing tokens and helpers come from the `@carbon/layout` package
  (`$spacing-01` through `$spacing-13`, plus fluid-spacing tokens).

## 2x grid

### Geometry

- Basic unit: the **8px mini unit**. Multiples of mini units compose columns,
  rows, boxes, margins, and padding.
- Fluid grids divide space by twos; fixed grids multiply a base box size by
  two and tile or wrap boxes like text. Hybrid boxes fix one dimension and let
  the other follow fluid column widths.
- Outer grid margins are fixed within a breakpoint even when columns are fluid.
- Standard column padding is **16px on each side**, producing a **32px total
  gutter** between columns.
- Maximum grid width: **1584px (99rem)**. Above that, choose a style model
  deliberately: centered editorial, max-width product/docs, or full-width
  high-density interface.

### Breakpoints

| Breakpoint | Starts at | Columns | Column padding | Outer margin |
| --- | ---: | ---: | ---: | ---: |
| Small | 320px | 4 | 16px | 0 |
| Medium | 672px | 8 | 16px | 16px |
| Large | 1056px | 16 | 16px | 16px |
| X-Large | 1312px | 16 | 16px | 16px |
| Max | 1584px | 16 | 16px | 24px |

Between breakpoints, column width is a percentage of the grid area and is not
necessarily a mini-unit multiple. Row heights should follow recommended aspect
ratios where boxes are used, and ratios may change adaptively at breakpoints.

### Gutter modes

Carbon templates use a 32px gutter by default. Three gutter structures let
containers hang into the gutter for typographic alignment:

- **Wide (32px gutter)** — default. Container edges stay out of the gutter.
  Use for separate pieces of information and text-heavy layouts needing
  breathing room. Fixed components with labels, such as inputs and dropdowns,
  must use wide mode.
- **Narrow (16px gutter)** — the most common product choice. The container,
  not the type, hangs 16px into the gutter so headings outside containers align
  with copy inside them. Mirrors cleanly for RTL languages.
- **Condensed (1px gutter)** — for dashboards, portals, resource tiles, and
  introductory UI where many destinations share one surface. Add a visible 1px
  border to tiles or cards so the gutter reads clearly.

In every mode: **type never hangs into the gutter.** Align type, components,
and tiles to the columns.

### Grid influencers and nesting

- Left navigation and slide-in side panels are grid influencers: they condense
  the underlying grid, changing column widths while keeping column count.
- Grid components may nest. A nested grid becomes a subgrid and should be
  contained within a column so column definitions and responsive parameters
  are inherited correctly.

## Layout models

- **Editorial model** — centered content, expressive layouts, comfortable
  browsing. Default for marketing-style pages and low-density screens.
- **Product and docs model** — left navigation, maximum content width, deep
  hierarchy. Default for product UI and documentation.
- **High-density interface model** — full browser width for complex tools,
  catalogs, and data-visualization dashboards.

Pick one model per surface and keep geometry and key alignments continuous
across screens; product UI values task completion and continuity over
editorial variety.

## Design character and beauty

Carbon beauty is **engineered precision**. Like the element it is named for,
Carbon forms complex structures from simpler compounds: individual components
combine into complex, natural, intuitive designs. Its stated character is
open, inclusive, modular and flexible, user-first, and consistency-building,
as the digital expression of the IBM brand and IBM Design Language.

### Visual signature

- Flat, sharp, and grid-locked. Surfaces are separated by layering, 1px
  borders, and spacing rather than soft shadows or large corner radii.
  Components look machined: square corners, aligned edges, dense but ordered.
- Four themes structure every screen: **White** and **Gray 10** for light,
  **Gray 90** and **Gray 100** for dark. Within a theme, four layers (base,
  layer 01, 02, 03) step surface colors so nested containers read without
  decoration. Inline theming can zone a dark header over a light page.
- Deliberate hits of color are composed with rich neutrals. IBM Blue is the
  interactive signal; saturated color elsewhere must earn its place through
  data, status, or a defined expressive moment.

### Color, type, and iconography

- All color is tokenized. Design specs use only system color tokens, which
  keeps theming, accessibility, and cross-product consistency possible.
  Contrast targets WCAG AA: 4.5:1 for standard text, 3:1 for large text and
  UI components. Never rely on color alone for meaning.
- Typography is IBM Plex. Two type sets exist: **productive** styles for
  product tasks, where users focus and complete complex work, and
  **expressive** editorial styles for learning, scanning, and long-form
  reading. Blend them as "moments": an expressive page header above a
  productive data table is correct Carbon, not inconsistency.
- Icons are solid and monochromatic, typically on a 16px artboard, balanced
  against 14px and 16px Plex. Icon color matches adjacent text color and
  reflects the importance of the action. Interactive icon targets are at
  least 44px.
- Pictograms come in productive form for most contexts and expressive form
  with gradients, layering, and transparency for depth and movement in
  editorial moments.

### Motion and interaction feel

- Two motion styles mirror the type sets. **Productive** motion is efficient,
  responsive, subtle, and out of the way during task completion.
  **Expressive** motion is enthusiastic, vibrant, and highly visible for
  moments that should be noticed.
- IBM motion is essential and efficient, guiding users to value as quickly as
  possible. Standard productive easing is cubic-bezier(0.2, 0, 0.38, 0.9);
  standard expressive easing is cubic-bezier(0.4, 0.14, 0.3, 1).
- Focus is a visible design element, not an afterthought. The strong focus
  outline is part of the aesthetic of precision.

### What makes it beautiful, and what breaks it

- Beautiful: perfect column alignment, layered gray surfaces with one blue
  action, Plex hierarchy switching between productive and expressive moments,
  and density that feels like a well-built instrument.
- Broken: rounded friendly cards with drop shadows, pastel decoration,
  centered marketing layouts inside a dense console, color used as mood
  instead of signal, and expressive type or motion inside a task flow.

### Beauty review questions

1. Could every surface be named as a theme plus a layer?
2. Is blue reserved for interaction and key data?
3. Are productive and expressive moments assigned deliberately?
4. Do icons match Plex size and text color?
5. Does density feel precise rather than merely crowded?

## Practical application guidance

Derived starting points from Carbon component specifications:

- Form items: 32px ($spacing-07) vertical separation; title area: 40px
  ($spacing-08); space before form buttons: 48px ($spacing-09). Mobile forms
  are single-column.
- Field label to input: 8px ($spacing-03); helper text offset: 4px
  ($spacing-02); field horizontal padding: 16px ($spacing-05).
- Data-table cell horizontal padding: 16px ($spacing-05); row heights scale
  24 / 32 / 40 / 48px by density size.
- Modal content padding: 16px ($spacing-05) with a 48px ($spacing-09) gap
  before the footer on larger modals.
- Keep focus visible: Carbon relies on a strong focus outline for keyboard
  navigation. Never remove it for aesthetics.

## Application domains

This style must work across every medium below; keep the same character in
each, changing only the material.

- **Artistic expression and fine art:** engineered precision: flat, sharp, grid-locked, IBM Blue signal. Signature: IBM Plex productive/expressive, solid icons, pictograms.
- **Information display:** 2x grid, 16 columns, spacing 2-160px, gutter modes. Hierarchy must survive at poster,
  page, and screen sizes without adding foreign decoration.
- **Graphic design:** posters, editorial, packaging, and identity use the
  signature above with era-true type and palette; one motif, repeated
  with discipline, beats many motifs used once.
- **GUI:** translate the signature into surfaces, controls, icons, and
  states. Ornament frames content and never covers it; focus, hover, and
  error states stay visible and accessible.
- **App development:** Carbon components, themes White/Gray 10/90/100, productive motion. Implement with the token sketch and motion
  behavior in this file; verify contrast, target sizes, and reduced
  motion in the real build.
- **AI image generation:** prompt recipe: "enterprise dashboard, sharp grid, blue accents, dense data tables, flat panels". Negative prompt:
  "rounded playful cards, gradients, decorative illustration". Generate the grammar, not a copy of a specific artwork, logo,
  mascot, or copyrighted sprite.

## Do / Don't

Do:

- Build from spacing tokens and the 16-column 2x grid; divide by two.
- Align type to columns in every gutter mode.
- Use narrow gutters for typical product screens, wide for labeled fixed
  components and text-heavy pages, condensed only for dense tile surfaces.
- Jump spacing-token steps at breakpoints instead of inventing values.
- Keep alignments continuous across screens in a task flow.

Don't:

- Use arbitrary spacing such as 10px, 14px, or 20px where a token exists.
- Hang type into the gutter or take type off the column structure.
- Default to three- or five-column scaffolding in new work.
- Stretch dense product UI full width without choosing the high-density model
  deliberately.
- Remove focus outlines or compress targets below usable size for density.

## AI implementation checklist

1. Choose the layout model: editorial, product/docs, or high-density.
2. Set the grid: breakpoint, columns, 16px column padding, outer margin,
   max width 1584px.
3. Choose gutter mode per region; enforce wide mode for labeled fixed fields.
4. Assign spacing tokens for component padding, stack gaps, form rhythm, and
   section separation.
5. Check type alignment to columns, including inside containers.
6. Test small (320px), medium (672px), large (1056px), x-large (1312px), and
   max (1584px) boundaries, plus RTL mirroring and keyboard focus.
7. Report which breakpoints and gutter modes were actually tested.

## Portable CSS token sketch

```css
:root {
  --carbon-spacing-01: 0.125rem; /* 2px */
  --carbon-spacing-02: 0.25rem;  /* 4px */
  --carbon-spacing-03: 0.5rem;   /* 8px */
  --carbon-spacing-04: 0.75rem;  /* 12px */
  --carbon-spacing-05: 1rem;     /* 16px */
  --carbon-spacing-06: 1.5rem;   /* 24px */
  --carbon-spacing-07: 2rem;     /* 32px */
  --carbon-spacing-08: 2.5rem;   /* 40px */
  --carbon-spacing-09: 3rem;     /* 48px */
  --carbon-spacing-10: 4rem;    /* 64px */
  --carbon-spacing-11: 5rem;    /* 80px */
  --carbon-spacing-12: 6rem;    /* 96px */
  --carbon-spacing-13: 10rem;    /* 160px */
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

- **Two temperaments.** Productive motion is fast and efficient for
  task-focused work; expressive motion is slower and more dramatic for
  moments that deserve attention. Choose one per surface, never blend.
- **Easing.** Standard productive cubic-bezier(0.2, 0, 0.38, 0.9);
  productive entrance (0, 0, 0.38, 0.9); productive exit (0.2, 0, 1, 0.9).
  Standard expressive cubic-bezier(0.4, 0.14, 0.3, 1); expressive entrance
  (0, 0, 0.3, 1); expressive exit (0.4, 0.14, 1, 1).
- **Duration.** Productive: 70ms micro-interactions, 110ms small expansion,
  150ms medium, 240ms large. Expressive: 240ms, 400ms, 700ms for
  full-screen or celebratory transitions. Motion stays on the grid:
  elements move along columns and rows, not diagonally for decoration.
- **Behavior.** Panels slide from their docked edge, modals fade and rise
  slightly, notifications enter from the top-right, skeletons shimmer
  rather than spin where layout is known. Hover states are instant color
  changes; Carbon does not bounce.
- **Reduced motion.** Honor prefers-reduced-motion by removing translation
  and keeping opacity change minimal or instant.

## Source notes

Reference basis: the official Carbon pages listed in the Sources section. The current site organizes foundations under "building-blocks"; the v10
spacing and 2x-grid overview pages provide additional references for the token table and
breakpoint geometry, which remain consistent with the current code page.
"Practical application guidance" values come from current Carbon component
specifications and must yield to the specification for the exact component.


## Intellectual property note

Illegal and direct copying of logos, mascots, or copyrighted sprites is
prohibited. This skill describes design grammar, layout, color, type, and
interaction character so an AI can create original work in the style,
including lawful parody and homage. It does not grant rights to any brand's
assets, and it does not forbid lawful, transformative, or licensed use.
When a rights holder's guidelines permit fan work or secondary creation,
follow those guidelines.

## Sources

- <https://www.carbondesignsystem.com/building-blocks/foundations/spacing/code>
- <https://www.carbondesignsystem.com/building-blocks/foundations/2x-grid/guidelines>
- <https://v10.carbondesignsystem.com/guidelines/spacing/overview/>
- <https://v10.carbondesignsystem.com/guidelines/2x-grid/overview/>
- <https://www.carbondesignsystem.com/getting-started/about-carbon>
- <https://www.carbondesignsystem.com/building-blocks/foundations/typography/style-strategies>
- <https://www.carbondesignsystem.com/building-blocks/foundations/color/guidelines>
- <https://www.carbondesignsystem.com/building-blocks/foundations/icons/guidelines>
