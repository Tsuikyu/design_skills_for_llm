---
name: russian-constructivism-design
description: "HISTORICAL STYLE. Use only when the user asks for Russian Constructivism design: red-black diagonals, photomontage, bold typography, Rodchenko posters, for art, media, and UI."
license: CC0-1.0
metadata:
  version: "1.0"
  language: "en"
---

# Russian Constructivism design skills

## Historical designation — read first

This is a **historical design movement** skill: a reconstruction of a past
era's visual character for art, media, and UI work. It is not a modern brand
design system. Do not blend it into modern design, or modernize it silently,
unless the user explicitly asks for a hybrid, fusion, or accessibility
retrofit. When the user asks for this style by name, commit to its character
fully, including its excesses and constraints.

## Purpose

Use when designing posters, editorial, exhibition graphics, games, or UI
in the Constructivist manner: the Russian avant-garde of Rodchenko,
Lissitzky, Stepanova, Popova, and the Stenberg brothers, active from 1915
to the mid-1930s.

## Core model

- **Design is construction.** The poster is built, not decorated; every
  part must do work and direct the eye. Art must serve social purpose:
  production art, not easel painting.
- **The diagonal rules.** Type blocks, rules, and images sit on angled
  axes, refusing bourgeois horizontal-vertical stability, yet resolving
  onto a strict underlying order. Angles are few and consistent.
- **Red, black, cream.** Red carries the charge and is reserved for
  emphasis; black anchors structure; white is active negative space.
  Occasional yellow.
- **Photomontage.** Cut, scaled, angled photographic fragments combined
  with flat geometry replace illustration.
- **Type as image.** Heavy condensed capitals, rotated along rules, scale
  jumps; words become objects. Lissitzky's red wedge (1919) is pure
  geometry carrying an argument.

## Design character and beauty

### Philosophy
Militant clarity: visual communication as a tool for building a new social
order. The graphic language became an ancestor of Bauhaus print, the New
Typography, and Swiss Style.

### Visual signature
Red wedge, shouting photomontaged face through stacked type (Rodchenko's
Books! poster, 1925), giant eye (Kino-Glaz, 1924), diagonal bars, exclamation
as composition.

### Color, type, and iconography
Flat red, black, cream. Hand-drawn geometric sans, often condensed,
all-caps, rotated. Icons are wedges, circles, bars, and arrows: geometry
as rhetoric.

### Shape and material
Triangles, circles, rectangles in dynamic counter-balance. Cheap paper,
letterpress and lithograph ink, newsprint photographs.

### What makes it beautiful, and what breaks it
Beautiful: one repeated diagonal axis, red spent like ammunition, type
that shouts in formation. Broken by: arbitrary rotation, centered calm,
pastel palette, or decorative texture.

### Beauty review questions
1. Is there one consistent diagonal axis?
2. Is red reserved for emphasis?
3. Does type act as image, not caption?
4. Does every element do work?

## Practical application guidance

- **Art and poster:** diagonal axis, photomontage fragment, stacked
  capitals, red wedge or bar, cream ground, large format thinking.
- **Media and editorial:** angled folios and pull-quotes, red rules,
  cropped documentary photography, asymmetric blocks.
- **UI:** cream ground, black structure, red primary action, diagonal
  hero band, condensed display type. Keep body text horizontal and
  readable; rotation is for display only. Suits culture, protest, sport,
  and editorial products.

## Application domains

This style must work across every medium below; keep the same character in
each, changing only the material.

- **Artistic expression and fine art:** militant clarity: design as construction for social purpose. Signature: red black cream, diagonal axis, photomontage, type as image.
- **Information display:** heavy condensed capitals, scale jumps, red reserved for emphasis. Hierarchy must survive at poster,
  page, and screen sizes without adding foreign decoration.
- **Graphic design:** posters, editorial, packaging, and identity use the
  signature above with era-true type and palette; one motif, repeated
  with discipline, beats many motifs used once.
- **GUI:** translate the signature into surfaces, controls, icons, and
  states. Ornament frames content and never covers it; focus, hover, and
  error states stay visible and accessible.
- **App development:** cream ground, red primary action, diagonal hero, display-only rotation. Implement with the token sketch and motion
  behavior in this file; verify contrast, target sizes, and reduced
  motion in the real build.
- **AI image generation:** prompt recipe: "constructivist poster, red wedge, diagonal composition, photomontage, bold stacked typography, cream background". Negative prompt:
  "centered calm, pastel palette, arbitrary rotation". Generate the grammar, not a copy of a specific artwork, logo,
  mascot, or copyrighted sprite.

## Do / Don't

- Do: repeat one diagonal; spend red sparingly; set type as image.
- Do: crop photography hard and angle it with intent.
- Don't: rotate body text or labels; accessibility breaks first.
- Don't: use red on black for text; contrast fails.

## AI implementation checklist

1. Choose the diagonal angle and repeat it everywhere.
2. Restrict palette to red, black, cream.
3. Set heavy condensed capitals as compositional blocks.
4. Add one photomontage fragment, cropped and angled.
5. Verify rotated text is display-only and contrast passes.

## Portable CSS token sketch

```css
:root {
  --construct-cream: #f2ead8;
  --construct-black: #141414;
  --construct-red: #c1271b;
  --construct-yellow: #e8a812;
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

- Motion strikes: wedges drive in along the diagonal, bars slam to a
  stop, type stacks line by line, 200-400ms with hard ease-out and no
  overshoot. Photomontage fragments snap into formation.
- Transitions are cuts and diagonal wipes.
- Reduced motion: instant cuts, no sliding diagonals.

## Source notes

Constructivism's graphic wing worked across posters, books, advertising,
theatre, and textiles; Rodchenko and Stepanova's Ad-Constructor dates to
1923. Numeric values are labelled conventions.

## Intellectual property note

Illegal and direct copying of logos, mascots, or copyrighted sprites is
prohibited. This skill describes design grammar, layout, color, type, and
interaction character so an AI can create original work in the style,
including lawful parody and homage. It does not grant rights to any brand's
assets, and it does not forbid lawful, transformative, or licensed use.
When a rights holder's guidelines permit fan work or secondary creation,
follow those guidelines.

## Sources

- <https://www.edgepedia.org/constructivist-graphic-design>
- <https://designbycurio.com/learn/constructivism-russian>
