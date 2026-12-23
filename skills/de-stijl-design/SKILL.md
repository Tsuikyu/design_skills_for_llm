---
name: de-stijl-design
description: "HISTORICAL STYLE. Use only when the user asks for De Stijl design: Mondrian grid, primary colors, black lines, neoplasticism, for art, media, and UI."
license: CC0-1.0
metadata:
  version: "1.0"
  language: "en"
---

# De Stijl design skills

## Historical designation — read first

This is a **historical design movement** skill: a reconstruction of a past
era's visual character for art, media, and UI work. It is not a modern brand
design system. Do not blend it into modern design, or modernize it silently,
unless the user explicitly asks for a hybrid, fusion, or accessibility
retrofit. When the user asks for this style by name, commit to its character
fully, including its excesses and constraints.

## Purpose

Use when designing posters, branding, editorial, interiors, or UI in the
De Stijl manner: the Dutch movement founded in Leiden in 1917 by Mondrian,
van Doesburg, Rietveld, and collaborators, also called Neoplasticism.

## Core model

- **Reduction to essentials.** Vertical and horizontal black lines, primary
  red, yellow, blue, and the non-colors white, black, grey. No curves, no
  diagonals, no mixed hues under the strict rules.
- **Universal harmony.** Mondrian held that the right angle and primary
  color express an order beneath appearances; individual shades of nature
  were to be ignored.
- **Asymmetric balance.** Unequal rectangles, most left white; a red block
  anchors a corner, a blue strip cuts across, a small yellow square creates
  tension. Roughly two-thirds of a classic composition is neutral.
- **Flat unmodulated fields.** No depth, texture, or visible brushwork in
  the graphic language; color never touches color without a black line.
- **Beyond painting.** Rietveld's Red and Blue Chair and Schroder House
  carried the grid into furniture and architecture.

## Design character and beauty

### Philosophy
A universal visual grammar, impersonal and orderly, applicable to painting,
design, and architecture alike; born in neutral Netherlands during the
First World War as an answer to chaos.

### Visual signature
Thick black orthogonal grid, white fields, sparse primary rectangles.
Later Mondrian (Broadway Boogie Woogie, 1942-43) dropped black lines for a
yellow grid with colored squares; van Doesburg's diagonals split the group.

### Color, type, and iconography
Pure primaries at full intensity, never tinted, shaded, or gradient.
Typography is blocky sans, often integrated as rectangular fields. Icons
reduce to rectangles and lines; a chair is planes and bars.

### Shape and material
Rectangles only. Painted wood, plaster planes, primary lacquer; in media,
flat ink fields.

### What makes it beautiful, and what breaks it
Beautiful: restraint, tension between unequal fields, white doing most of
the work. Broken by: equal confetti blocks of primaries, curves, diagonals
(unless Elementarist), gradients, or grey mush.

### Beauty review questions
1. Are lines only horizontal and vertical?
2. Is most of the field neutral white or grey?
3. Do primaries stay pure and separated by black?
4. Is balance asymmetric and tense, not centered?

## Practical application guidance

- **Art and poster:** black grid, unequal fields, one red anchor, type as
  a rectangular block.
- **Media and editorial:** grid as page architecture, primary section
  markers, white space as the majority element.
- **UI:** white ground, black rules, primary color for the one primary
  action per view, rectangular cards with thick borders. Strong for
  galleries, education, and playful tools; guard text contrast.

## Application domains

This style must work across every medium below; keep the same character in
each, changing only the material.

- **Artistic expression and fine art:** universal harmony through reduction to essentials. Signature: black orthogonal grid, primaries, mostly white fields.
- **Information display:** asymmetric balance, color separated by black lines. Hierarchy must survive at poster,
  page, and screen sizes without adding foreign decoration.
- **Graphic design:** posters, editorial, packaging, and identity use the
  signature above with era-true type and palette; one motif, repeated
  with discipline, beats many motifs used once.
- **GUI:** translate the signature into surfaces, controls, icons, and
  states. Ornament frames content and never covers it; focus, hover, and
  error states stay visible and accessible.
- **App development:** white ground, black rules, one primary action. Implement with the token sketch and motion
  behavior in this file; verify contrast, target sizes, and reduced
  motion in the real build.
- **AI image generation:** prompt recipe: "mondrian composition, black grid lines, red yellow blue rectangles, white fields, flat color". Negative prompt:
  "curves, diagonals, gradients, equal confetti blocks". Generate the grammar, not a copy of a specific artwork, logo,
  mascot, or copyrighted sprite.

## Do / Don't

- Do: keep neutrals dominant; place primaries asymmetrically.
- Do: separate every color field with black.
- Don't: add curves, diagonals, gradients, or secondary colors.
- Don't: fill every cell; emptiness is the composition.

## AI implementation checklist

1. Draw a black orthogonal grid with unequal fields.
2. Leave most fields white; assign primaries by weight.
3. Separate all color with black lines.
4. Set blocky sans type inside fields.
5. Check asymmetric balance at thumbnail size.

## Portable CSS token sketch

```css
:root {
  --stijl-white: #f7f5ef;
  --stijl-black: #111111;
  --stijl-red: #d0342c;
  --stijl-yellow: #f2b705;
  --stijl-blue: #2456a6;
  --stijl-grey: #b9b9b9;
  --stijl-line: 8px;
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

- Motion slides planes along the grid: fields grow, shrink, and trade
  places horizontally or vertically, 250-450ms firm ease-out. No rotation,
  no bounce; the right angle is sacred.
- Color fields change state by filling, never by fading through hues.
- Reduced motion: instant field changes.

## Source notes

De Stijl ran 1917-1931 around van Doesburg's journal. Mondrian's late work
and van Doesburg's Elementarism are documented departures, not the strict
rule. Numeric values are labelled conventions.

## Intellectual property note

Illegal and direct copying of logos, mascots, or copyrighted sprites is
prohibited. This skill describes design grammar, layout, color, type, and
interaction character so an AI can create original work in the style,
including lawful parody and homage. It does not grant rights to any brand's
assets, and it does not forbid lawful, transformative, or licensed use.
When a rights holder's guidelines permit fan work or secondary creation,
follow those guidelines.

## Sources

- <https://designbycurio.com/learn/de-stijl-mondrian>
- <https://artmovements.com/movements/de-stijl>
