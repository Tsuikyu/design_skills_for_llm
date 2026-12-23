---
name: bauhaus-design
description: "HISTORICAL STYLE. Use only when the user asks for Bauhaus design: geometric forms, primary colors, functional typography, art and technology unity, for art, media, and UI."
license: CC0-1.0
metadata:
  version: "1.0"
  language: "en"
---

# Bauhaus design skills

## Historical designation — read first

This is a **historical design movement** skill: a reconstruction of a past
era's visual character for art, media, and UI work. It is not a modern brand
design system. Do not blend it into modern design, or modernize it silently,
unless the user explicitly asks for a hybrid, fusion, or accessibility
retrofit. When the user asks for this style by name, commit to its character
fully, including its excesses and constraints.

## Purpose

Use when designing posters, exhibitions, editorial, branding, product, or
UI in the Bauhaus manner: the German school founded by Walter Gropius in
Weimar in 1919, active until 1933, uniting art, craft, and technology.

## Core model

- **Art and technology, a new unity** (Dessau motto). Form follows function;
  ornament that does no work is removed.
- **Elementary forms.** Circle, square, triangle, rectangle, bar, and ruled
  line replace figurative illustration. Kandinsky's 1923 pairing: yellow
  triangle, red square, blue circle.
- **Primary color with discipline.** Red, yellow, blue held by black, white,
  grey, and warm cream; color codes function and hierarchy, not decoration.
  Note honestly: early Weimar Bauhaus was craft-expressionist and the school
  denied a single uniform style; the primary-color grammar is the later
  distilled language.
- **Asymmetric grid balance.** Content on a disciplined grid, balanced by
  weight rather than mirror symmetry.
- **Honest materials.** Steel looks like steel, wood shows grain, type is
  unadorned sans-serif.

## Design character and beauty

### Philosophy
Design for everyone: rational, reproducible, and humane. The preliminary
course (Itten, then Albers) taught material, contrast, and form before
style; Klee and Kandinsky treated color and line as a learnable grammar.

### Visual signature
Primary shapes on cream, heavy black bars, lowercase geometric sans at
extreme scale contrast, diagonal accents used sparingly, workshop objects:
tubular steel chairs, geometric lamps, the Dessau building's glass wall.

### Color, type, and iconography
Red, yellow, blue as flat fields; black structure; cream or white ground.
Geometric sans-serif (in the spirit of Bayer's Universal and later Futura),
often lowercase, hierarchy by size and weight alone. Icons are pure
geometry: a circle is a head, a bar is a horizon.

### Shape and material
Right angles with circles as focal anchors; triangles and bars direct
reading flow. Tubular steel, plywood, glass, woven textile, letterpress ink.

### What makes it beautiful, and what breaks it
Beautiful: few elements, each earning its place, asymmetry that balances,
color doing communicative work. Broken by: primaries scattered as confetti,
centered symmetry, decorative gradients, or serif nostalgia.

### Beauty review questions
1. Can every element justify its presence functionally?
2. Do circle, square, triangle carry the composition?
3. Is balance asymmetric yet stable?
4. Does color code meaning rather than decorate?

## Practical application guidance

- **Art and poster:** one primary shape as hero, black bar structure,
  lowercase type at two scales, cream ground, nothing else.
- **Media and editorial:** asymmetric grid, ruled lines, color-coded
  sections, photography cropped into geometric fields.
- **UI:** flat primary accents on cream/white, geometric sans, square
  corners with circular focal elements, visible grid, state shown by color
  field change. Excellent for education, culture, tools, and games.

## Application domains

This style must work across every medium below; keep the same character in
each, changing only the material.

- **Artistic expression and fine art:** design for everyone: rational, reproducible, humane. Signature: circle square triangle, primaries on cream, lowercase geometric sans.
- **Information display:** asymmetric grid balance, color coding function. Hierarchy must survive at poster,
  page, and screen sizes without adding foreign decoration.
- **Graphic design:** posters, editorial, packaging, and identity use the
  signature above with era-true type and palette; one motif, repeated
  with discipline, beats many motifs used once.
- **GUI:** translate the signature into surfaces, controls, icons, and
  states. Ornament frames content and never covers it; focus, hover, and
  error states stay visible and accessible.
- **App development:** flat primary accents, square corners, circular focal elements. Implement with the token sketch and motion
  behavior in this file; verify contrast, target sizes, and reduced
  motion in the real build.
- **AI image generation:** prompt recipe: "bauhaus poster, primary geometric shapes, black bars, cream background, lowercase typography". Negative prompt:
  "ornament, gradients, centered symmetry, confetti primaries". Generate the grammar, not a copy of a specific artwork, logo,
  mascot, or copyrighted sprite.

## Do / Don't

- Do: reduce to elementary forms; balance asymmetrically; code with color.
- Do: set type lowercase and large where hierarchy needs it.
- Don't: add ornament, gradients, shadows, or centered symmetry.
- Don't: claim the school had one fixed style; it evolved Weimar to Dessau.

## AI implementation checklist

1. List elements; delete any without function.
2. Assign circle/square/triangle roles and primary colors by meaning.
3. Build an asymmetric grid; check balance by weight.
4. Set geometric sans, lowercase display, extreme scale contrast.
5. Verify contrast of primaries on cream for text use.

## Portable CSS token sketch

```css
:root {
  --bauhaus-cream: #f4efe4;
  --bauhaus-black: #1a1a1a;
  --bauhaus-red: #d0342c;
  --bauhaus-yellow: #f2b705;
  --bauhaus-blue: #2456a6;
  --bauhaus-grey: #8c8c8c;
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

- Motion is mechanical and clear: elements slide along grid axes, rotate
  in quarter turns, scale from their geometric center, 200-400ms with
  firm ease-out. No bounce, no blur.
- Shape morphs follow Kandinsky logic: triangle to square to circle as a
  teaching animation.
- Reduced motion: instant state change with color-field feedback.

## Source notes

The Bauhaus operated 1919-1933 (Weimar, Dessau, Berlin). Kandinsky's
color-form questionnaire dates to 1923 and is a teaching tool, not a
scientific result. Numeric values are labelled conventions.

## Intellectual property note

Illegal and direct copying of logos, mascots, or copyrighted sprites is
prohibited. This skill describes design grammar, layout, color, type, and
interaction character so an AI can create original work in the style,
including lawful parody and homage. It does not grant rights to any brand's
assets, and it does not forbid lawful, transformative, or licensed use.
When a rights holder's guidelines permit fan work or secondary creation,
follow those guidelines.

## Sources

- <https://designbycurio.com/learn/bauhaus-weimar>
- <https://www.beyondeveryart.com/bauhaus-color-palette-red-yellow-blue/>
