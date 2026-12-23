---
name: art-nouveau-design
description: "HISTORICAL STYLE. Use only when the user asks for Art Nouveau design: whiplash line, botanical ornament, Mucha posters, Guimard ironwork, for art, media, and UI."
license: CC0-1.0
metadata:
  version: "1.0"
  language: "en"
---

# Art Nouveau design skills

## Historical designation — read first

This is a **historical design movement** skill: a reconstruction of a past
era's visual character for art, media, and UI work. It is not a modern brand
design system. Do not blend it into modern design, or modernize it silently,
unless the user explicitly asks for a hybrid, fusion, or accessibility
retrofit. When the user asks for this style by name, commit to its character
fully, including its excesses and constraints.

## Purpose

Use when designing posters, illustrations, book covers, packaging, editorial
pages, game art, or UI in the Art Nouveau manner (roughly 1890-1910): the
international decorative style of Mucha, Klimt, Guimard, Horta, Tiffany, and
Gaudi. Regional names: Jugendstil (Germany), Secession style (Vienna),
Modernisme (Catalonia), Stile Liberty (Italy).

## Core model

- **The whiplash line governs.** One long asymmetrical curve, swelling and
  snapping back like a plant stem, wave crest, or strand of hair, organizes
  the whole composition. If the dominant line is a lazy S with a sting, it
  is Art Nouveau.
- **Ornament is structure.** Decoration grows out of the object: iron
  columns branch into tendrils, frames sprout lilies, lettering becomes
  vine. Nothing is applied on top.
- **Total design (Gesamtkunstwerk).** Building, furniture, wallpaper,
  cutlery, and invitation lettering share one visual language. In media and
  UI terms: frame, type, icons, and background are one drawing.
- **Nature stylized, not copied.** Lily, iris, orchid, poppy, wisteria,
  thistle, dragonfly, peacock, swan, and the flowing-haired female figure,
  observed closely then flattened into line and flat color.
- **Flat color in firm contour**, learned from Japanese woodblock prints:
  unmodelled color fields bounded by dark drawn line, asymmetrical cropped
  composition, halo arches behind figures.

## Design character and beauty

### Philosophy
A modern style owing nothing to historical revival, drawn from growth
itself. Against industrial shoddiness and academic historicism, Art Nouveau
proposed that beauty is organic: form follows the stem.

### Visual signature
Whiplash curves, Mucha's halo arch and life-size figure, Guimard's green
cast-iron Metro entrances, Tiffany's iridescent glass, Klimt's gold mosaic
fields, peacock feathers, and hair that becomes landscape.

### Color, type, and iconography
Muted botanical palette: sage, olive, mauve, dusty gold, peacock teal,
cream paper, with gold leaf or iridescence as light. Hand-drawn display
lettering with swelling strokes and botanical terminals; text integrated
into the image, never pasted over it. Icons are drawn specimens: one
flower, one insect, one profile, in contour line.

### Shape and material
Asymmetry, arches, ovals, and tendril frames. Materials: wrought and cast
iron, stained and Favrile glass, ceramic tile, enamel, lithographic ink on
cream paper.

### What makes it beautiful, and what breaks it
Beautiful: one governing curve, ornament that is load-bearing, flat color
held by confident line, everything designed as one work. Broken by: clip-art
vines on a grid layout, gradients and drop shadows, symmetrical corporate
composition, or mixing in Art Deco geometry.

### Beauty review questions
1. Does one whiplash line organize the piece?
2. Is ornament structural rather than applied?
3. Are color fields flat inside firm contours?
4. Do frame, type, and image read as a single drawing?

## Practical application guidance

- **Art and poster:** life-size figure or single motif, halo arch, flat
  color, hand lettering woven into the border, generous cream ground.
- **Media and editorial:** tendril rules and initial letters, botanical
  chapter ornaments, asymmetrical image crops, muted two-to-four-color
  printing logic.
- **UI:** use as a themed skin, not a system: arched cards, vine dividers,
  contour-line icons, serif display type with botanical terminals, sage and
  gold on cream. Keep controls legible; ornament frames content, never
  covers it. Best for games, cultural, beauty, and fantasy products.

## Application domains

This style must work across every medium below; keep the same character in
each, changing only the material.

- **Artistic expression and fine art:** beauty is organic: form follows the stem, ornament is structure. Signature: whiplash line, halo arch, flat color in firm contour, botanical motifs.
- **Information display:** hand lettering integrated into artwork, asymmetrical composition. Hierarchy must survive at poster,
  page, and screen sizes without adding foreign decoration.
- **Graphic design:** posters, editorial, packaging, and identity use the
  signature above with era-true type and palette; one motif, repeated
  with discipline, beats many motifs used once.
- **GUI:** translate the signature into surfaces, controls, icons, and
  states. Ornament frames content and never covers it; focus, hover, and
  error states stay visible and accessible.
- **App development:** arched cards, vine dividers, contour icons, sage and gold on cream. Implement with the token sketch and motion
  behavior in this file; verify contrast, target sizes, and reduced
  motion in the real build.
- **AI image generation:** prompt recipe: "art nouveau poster, flowing whiplash curves, woman with halo arch, lilies and dragonflies, flat color, gold and sage". Negative prompt:
  "art deco geometry, drop shadows, clip-art vines, symmetry". Generate the grammar, not a copy of a specific artwork, logo,
  mascot, or copyrighted sprite.

## Do / Don't

- Do: let one curve lead; draw borders as growing stems; keep color flat.
- Do: integrate lettering into the artwork.
- Don't: add Deco sunbursts, Bauhaus primaries, or modern drop shadows.
- Don't: use photorealistic flowers; stylize into line and field.

## AI implementation checklist

1. Name the governing whiplash curve and the botanical motif.
2. Limit palette to muted botanical tones plus gold or cream.
3. Draw frame, type, and image as one composition.
4. Flatten color inside dark contours; remove gradients and shadows.
5. For UI, verify text contrast and target sizes under the ornament.

## Portable CSS token sketch

```css
:root {
  --nouveau-cream: #f3ead8;
  --nouveau-sage: #8a9a7b;
  --nouveau-olive: #5c6b4c;
  --nouveau-gold: #c9a227;
  --nouveau-mauve: #9b7b8f;
  --nouveau-teal: #2e6f6a;
  --nouveau-ink: #2b2b26;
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

- Motion grows: lines draw themselves like stems, tendrils unfurl, petals
  open with slow ease-out over 600-1200ms. Nothing snaps or bounces.
- Page and scene changes dissolve or wipe along a curve; hair, water, and
  vines keep a gentle continuous sway.
- UI feedback is soft: a gold glow blooms, a border tendril extends.
  Reduced motion: static ornament, crossfades only.

## Source notes

Art Nouveau ran roughly 1890-1910, named from Siegfried Bing's Paris
gallery Maison de l'Art Nouveau (1895), peaking at the Paris Exposition
Universelle of 1900. Numeric values here are labelled conventions
reconstructed from period work, not official tokens.

## Intellectual property note

Illegal and direct copying of logos, mascots, or copyrighted sprites is
prohibited. This skill describes design grammar, layout, color, type, and
interaction character so an AI can create original work in the style,
including lawful parody and homage. It does not grant rights to any brand's
assets, and it does not forbid lawful, transformative, or licensed use.
When a rights holder's guidelines permit fan work or secondary creation,
follow those guidelines.

## Sources

- <https://blog.fineartamerica.com/art-nouveau-explained/>
- <https://artmovements.com/movements/art-nouveau>
