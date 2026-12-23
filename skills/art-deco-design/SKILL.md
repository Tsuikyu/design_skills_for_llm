---
name: art-deco-design
description: "HISTORICAL STYLE. Use only when the user asks for Art Deco design: geometric glamour, sunbursts, chevrons, stepped silhouettes, gold and black, for art, media, and UI."
license: CC0-1.0
metadata:
  version: "1.0"
  language: "en"
---

# Art Deco design skills

## Historical designation — read first

This is a **historical design movement** skill: a reconstruction of a past
era's visual character for art, media, and UI work. It is not a modern brand
design system. Do not blend it into modern design, or modernize it silently,
unless the user explicitly asks for a hybrid, fusion, or accessibility
retrofit. When the user asks for this style by name, commit to its character
fully, including its excesses and constraints.

## Purpose

Use when designing posters, packaging, invitations, games, or UI in the
Art Deco manner: the decorative style of the 1920s-1930s, named from the
1925 Paris Exposition des Arts Decoratifs, dressing skyscrapers, cinemas,
ocean liners, and cigarette cases in one geometric language.

## Core model

- **Geometry instead of tendrils.** Where Art Nouveau drew ornament from
  plants, Deco draws it with ruler and compass: sunbursts, chevrons,
  zigzags, stepped ziggurats, fan shapes, frozen fountains.
- **Rigorous symmetry.** Compositions mirror around a central axis; the
  stepped silhouette rises to a crown, like the Chrysler Building (1930)
  with its stainless sunburst arches.
- **Luxury in modern materials.** Gold leaf, ebony, lacquer beside chrome,
  Bakelite, vitrolite, and neon. Plain form, rare surface.
- **Speed and the machine.** Liners, locomotives, skyscrapers quoted even
  on perfume bottles; after 1930, the streamlined curve softens the zigzag.
- **Borrowed antiquity, abstracted.** Tutankhamun's gold (1922), Aztec and
  Maya steps, Egyptian and African motifs reduced to geometry.

## Design character and beauty

### Philosophy
Modern life celebrated: geometry, speed, and luxury made by machines and
finished by hand. Not a manifesto movement but a climate of shared
instincts across Paris, New York, Shanghai, and Napier.

### Visual signature
Sunburst over the entrance, chevron friezes, stepped crown, central fin,
Cassandre's bold geometric posters of ships and trains, gold on black.

### Color, type, and iconography
Black, gold, cream, silver, with jewel accents: emerald, ruby, sapphire.
Display lettering with inline strokes, high contrast, and geometric
construction; all-caps, letterspaced, centered. Icons are emblems:
sunburst, fan, gazelle, wing, all symmetrical.

### Shape and material
Steps, fans, arcs, and chevrons; strong vertical emphasis. Polished stone,
stainless steel, glass block, lacquer, terrazzo.

### What makes it beautiful, and what breaks it
Beautiful: symmetry with confidence, one motif repeated with discipline,
gold used as light. Broken by: organic vines (that is Nouveau), asymmetry,
pastel softness, or gold gradient clip-art.

### Beauty review questions
1. Is the composition rigorously symmetrical?
2. Does one geometric motif repeat with discipline?
3. Does the silhouette step upward to a crown?
4. Is luxury in the material, not in clutter?

## Practical application guidance

- **Art and poster:** centered emblem, sunburst rays, stepped frame,
  gold on black, all-caps geometric lettering.
- **Media and editorial:** chevron rules, fan ornaments, centered folios,
  jewel-tone chapter pages.
- **UI:** dark ground, gold hairlines and stepped card corners, centered
  display type, emblem icons. Suits hotels, cinema, jazz, luxury, and
  celebration products; keep body text plain and legible.

## Application domains

This style must work across every medium below; keep the same character in
each, changing only the material.

- **Artistic expression and fine art:** modern life celebrated: geometry, speed, luxury finished by hand. Signature: sunbursts, chevrons, stepped silhouette, gold on black, symmetry.
- **Information display:** centered emblem, all-caps geometric lettering, jewel accents. Hierarchy must survive at poster,
  page, and screen sizes without adding foreign decoration.
- **Graphic design:** posters, editorial, packaging, and identity use the
  signature above with era-true type and palette; one motif, repeated
  with discipline, beats many motifs used once.
- **GUI:** translate the signature into surfaces, controls, icons, and
  states. Ornament frames content and never covers it; focus, hover, and
  error states stay visible and accessible.
- **App development:** stepped card corners, gold hairlines, emblem icons. Implement with the token sketch and motion
  behavior in this file; verify contrast, target sizes, and reduced
  motion in the real build.
- **AI image generation:** prompt recipe: "art deco poster, gold sunburst, black background, chevrons, stepped skyscraper, symmetrical glamour". Negative prompt:
  "organic vines, asymmetry, pastel softness". Generate the grammar, not a copy of a specific artwork, logo,
  mascot, or copyrighted sprite.

## Do / Don't

- Do: mirror the composition; repeat one motif; step the silhouette.
- Do: pair black with gold and one jewel tone.
- Don't: use whiplash curves or asymmetry; that breaks the spell.
- Don't: scatter many motifs; discipline is the glamour.

## AI implementation checklist

1. Choose one motif: sunburst, chevron, fan, or steps.
2. Build a symmetric layout with a crown or fin.
3. Set black, gold, cream, one jewel accent.
4. Letter in all-caps geometric display, centered.
5. For UI, keep controls simple inside the stepped frame.

## Portable CSS token sketch

```css
:root {
  --deco-black: #101010;
  --deco-gold: #c9a227;
  --deco-cream: #f2e8d5;
  --deco-silver: #c0c0c0;
  --deco-emerald: #0f5c4d;
  --deco-ruby: #7a1f2b;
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

- Motion is ceremonial: sunburst rays fan open, curtains part
  symmetrically, gold light sweeps across lettering, 500-900ms ease-out.
- Entrances rise in steps, like an elevator or a skyline lighting up.
- Reduced motion: static emblem, crossfade only.

## Source notes

Art Deco flourished c.1910-1939, named by the 1925 Paris exposition; the
term was popularized in 1968. Numeric values are labelled conventions.

## Intellectual property note

Illegal and direct copying of logos, mascots, or copyrighted sprites is
prohibited. This skill describes design grammar, layout, color, type, and
interaction character so an AI can create original work in the style,
including lawful parody and homage. It does not grant rights to any brand's
assets, and it does not forbid lawful, transformative, or licensed use.
When a rights holder's guidelines permit fan work or secondary creation,
follow those guidelines.

## Sources

- <https://ecampusontario.pressbooks.pub/artcultures/chapter/art-deco/>
- <https://worldarchjournal.com/magazine/architectural-history-styles/art-deco/>
