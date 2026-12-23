---
name: swiss-international-typographic-design
description: "HISTORICAL STYLE. Use only when the user asks for Swiss style graphic design: modular grid, Helvetica, flush-left type, objective photography, for art, media, and UI."
license: CC0-1.0
metadata:
  version: "1.0"
  language: "en"
---

# Swiss International Typographic Style design skills

## Historical designation — read first

This is a **historical design movement** skill: a reconstruction of a past
era's visual character for art, media, and UI work. It is not a modern brand
design system. Do not blend it into modern design, or modernize it silently,
unless the user explicitly asks for a hybrid, fusion, or accessibility
retrofit. When the user asks for this style by name, commit to its character
fully, including its excesses and constraints.

## Purpose

Use when designing posters, editorial, signage, corporate identity,
documentation, or UI in the Swiss / International Typographic Style:
Zurich and Basel, 1950s, Josef Muller-Brockmann, Armin Hofmann, Emil Ruder,
spread by the journal Neue Grafik from 1958.

## Core model

- **The grid first.** A modular grid of columns, rows, and one gap is set
  before any content; every element starts and ends on its lines. The grid
  is invisible in the finished piece but felt in aligned edges and repeated
  intervals.
- **Objective communication.** Information first, designer's taste second.
  Switzerland's multilingual audience demanded a neutral system legible
  across languages.
- **Grotesque type, flush left.** Akzidenz-Grotesk, then Helvetica and
  Univers (both 1957). Ragged right edge keeps word spacing even.
- **Hierarchy by size, weight, and space**, not color or decoration.
  Asymmetric composition; white space is an active element.
- **Objective photography** over illustration; usually black on white with
  one accent, traditionally red.

## Design character and beauty

### Philosophy
Structure is communicated trust: a consistent underlying order tells the
reader the information was organized competently. Neutrality is the claim;
the designer is a conduit, the message is the client.

### Visual signature
Huge flush-left headline, small text columns, hairline rules, one red
accent, cropped black-and-white photograph, vast deliberate emptiness.
Muller-Brockmann's Tonhalle concert posters are the canonical image.

### Color, type, and iconography
Black, white, grey, one accent. Two to three type sizes per piece, set in
mathematical proportion; leading and column widths calculated, not
eyeballed. Icons, when needed, are neutral pictograms in the same grid.

### Shape and material
Rectangles and rules; no ornament. Paper, ink, and photographic emulsion;
on screen, the CSS grid is the direct descendant.

### What makes it beautiful, and what breaks it
Beautiful: order you can feel, emptiness that looks intended, one accent
that means something. Broken by: Helvetica without a grid, centered text,
decorative color fields, justified text with rivers, or drop shadows.

### Beauty review questions
1. Was the grid set before the content?
2. Is text flush left with even word spacing?
3. Does hierarchy come from size and space alone?
4. Is the single accent earning its place?

## Practical application guidance

- **Art and poster:** grid fields, one photographic image pinned by a
  ranked text block, headline at poster scale, red accent once.
- **Media and editorial:** modular columns, baseline rhythm, captions in
  the grid, tables and folios as typography, no decorative boxes.
- **UI:** 12/6/4-column responsive grid with one gap, neo-grotesque type,
  flush-left labels, hairline separators, one accent for action. The
  ancestor of most clean product UI; keep it honest, not sterile.

## Application domains

This style must work across every medium below; keep the same character in
each, changing only the material.

- **Artistic expression and fine art:** structure is communicated trust: objective information first. Signature: modular grid, Helvetica, flush-left type, one red accent.
- **Information display:** hierarchy by size weight and space, objective photography. Hierarchy must survive at poster,
  page, and screen sizes without adding foreign decoration.
- **Graphic design:** posters, editorial, packaging, and identity use the
  signature above with era-true type and palette; one motif, repeated
  with discipline, beats many motifs used once.
- **GUI:** translate the signature into surfaces, controls, icons, and
  states. Ornament frames content and never covers it; focus, hover, and
  error states stay visible and accessible.
- **App development:** 12/6/4-column grid, hairline separators, one accent action. Implement with the token sketch and motion
  behavior in this file; verify contrast, target sizes, and reduced
  motion in the real build.
- **AI image generation:** prompt recipe: "swiss poster, huge flush-left headline, grid layout, black white and red, cropped photograph, vast white space". Negative prompt:
  "centered text, decoration, second accent, drop shadows". Generate the grammar, not a copy of a specific artwork, logo,
  mascot, or copyrighted sprite.

## Do / Don't

- Do: design the system once, derive every layout from it.
- Do: treat white space as a designed element.
- Don't: center, justify, decorate, or add a second accent.
- Don't: mistake the typeface for the style; the order is the style.

## AI implementation checklist

1. Define columns, rows, gap, and margins before content.
2. Set type in two to three sizes, flush left, ragged right.
3. Place image and text on grid fields; align every edge.
4. Add one accent color, once, with meaning.
5. Remove anything that carries no information.

## Portable CSS token sketch

```css
:root {
  --swiss-black: #111111;
  --swiss-white: #ffffff;
  --swiss-grey: #c8c8c8;
  --swiss-red: #e60000;
  --swiss-gap: 24px;
  --swiss-font: "Helvetica Neue", Helvetica, Arial, sans-serif;
}
```

## Motion behavior

- Motion is minimal and structural: elements fade or slide along grid
  lines, 150-250ms ease-out, no overshoot, no parallax theater.
- Page changes are cuts or short crossfades; the grid does not move.
- Reduced motion is nearly the default state; keep it that way.

## Source notes

Helvetica (Neue Haas Grotesk, renamed 1960) and Univers both appeared in
1957. Muller-Brockmann's Grid Systems in Graphic Design (1981) codified the
method. Numeric values are labelled conventions.

## Intellectual property note

Illegal and direct copying of logos, mascots, or copyrighted sprites is
prohibited. This skill describes design grammar, layout, color, type, and
interaction character so an AI can create original work in the style,
including lawful parody and homage. It does not grant rights to any brand's
assets, and it does not forbid lawful, transformative, or licensed use.
When a rights holder's guidelines permit fan work or secondary creation,
follow those guidelines.

## Sources

- <https://www.rimma.dev/library/design-styles/swiss-style>
- <https://vocab.design/swiss-design>
