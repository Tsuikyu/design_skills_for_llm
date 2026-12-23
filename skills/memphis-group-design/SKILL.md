---
name: memphis-group-design
description: "HISTORICAL STYLE. Use only when the user asks for Memphis Group design: 1980s Milan postmodern patterns, clashing colors, squiggles and terrazzo, for art, media, and UI."
license: CC0-1.0
metadata:
  version: "1.0"
  language: "en"
---

# Memphis Group design skills

## Historical designation — read first

This is a **historical design movement** skill: a reconstruction of a past
era's visual character for art, media, and UI work. It is not a modern brand
design system. Do not blend it into modern design, or modernize it silently,
unless the user explicitly asks for a hybrid, fusion, or accessibility
retrofit. When the user asks for this style by name, commit to its character
fully, including its excesses and constraints.

## Purpose

Use when designing posters, packaging, interiors, games, or UI in the
Memphis manner: the Milan collective led by Ettore Sottsass, debuting
18 September 1981, dominating early-1980s postmodern design.

## Core model

- **Liberation from good taste.** Against modernist restraint, Memphis
  treated decoration, surprise, and humor as functions in their own right.
- **Clashing color.** Hot pink, turquoise, sunshine yellow, cobalt, lime,
  with pastels, black, and white, side by side without apology.
- **Pattern everywhere.** Squiggles (Sottsass's Bacterio), terrazzo
  speckle, dots, dashes, leopard, snakeskin, mosaic, printed on plastic
  laminate.
- **Toy geometry.** Cylinders, cones, spheres, zigzags, and tilted blocks
  stacked so each part stays readable; furniture like robots and totems,
  above all the Carlton bookcase (1981).
- **Cheap material, expensive context.** Kitchen-counter laminate on
  gallery furniture; high and low deliberately mixed.

## Design character and beauty

### Philosophy
Design is not about making beautiful objects but a new way of living:
irony, cultural pastiche, and visual competition over quiet harmony.
Named after a Bob Dylan lyric, pointing at Tennessee, Egypt, and rock and
roll at once.

### Visual signature
Bacterio squiggle, terrazzo speckle, tilted shelves, bulb-studded lamps,
thick black outlines, hard offset shadows like cut-out paper.

### Color, type, and iconography
Saturated primaries plus pastels on speckled cream. Bold geometric sans,
often tilted or stacked; type as another patterned object. Icons are
chunky shapes with black outline and flat fill.

### Shape and material
Zigzags, arcs, cones, and spheres at odd angles. Plastic laminate, printed
glass, neon tube, zinc sheet, glitter finishes.

### What makes it beautiful, and what breaks it
Beautiful: controlled chaos, pattern against flat, humor with precision.
Broken by: tasteful beige restraint, soft gradients, or random clutter
without outline discipline.

### Beauty review questions
1. Do colors clash deliberately rather than harmonize?
2. Is pattern set against flat fields with black outline?
3. Does geometry tilt and stack like a toy?
4. Is there humor a modernist would have removed?

## Practical application guidance

- **Art and poster:** speckled ground, squiggle and zigzag shapes, tilted
  type, thick outlines, hard shadows.
- **Media and editorial:** pattern bands, sticker-like shapes, clashing
  section colors, playful folios.
- **UI:** cream ground, outlined cards with offset shadows, squiggle
  dividers, saturated primary actions, tilted badges. Keep body text on
  plain fields. Suits youth, music, food, and playful commerce.

## Application domains

This style must work across every medium below; keep the same character in
each, changing only the material.

- **Artistic expression and fine art:** liberation from good taste: decoration and humor as function. Signature: clashing color, squiggles, terrazzo, toy geometry, black outline.
- **Information display:** pattern bands, tilted type, hard offset shadows. Hierarchy must survive at poster,
  page, and screen sizes without adding foreign decoration.
- **Graphic design:** posters, editorial, packaging, and identity use the
  signature above with era-true type and palette; one motif, repeated
  with discipline, beats many motifs used once.
- **GUI:** translate the signature into surfaces, controls, icons, and
  states. Ornament frames content and never covers it; focus, hover, and
  error states stay visible and accessible.
- **App development:** outlined cards, squiggle dividers, saturated actions, tilted badges. Implement with the token sketch and motion
  behavior in this file; verify contrast, target sizes, and reduced
  motion in the real build.
- **AI image generation:** prompt recipe: "memphis pattern, squiggles, terrazzo speckle, clashing pink turquoise yellow, geometric shapes, black outlines". Negative prompt:
  "tasteful beige, soft gradients, pattern behind text". Generate the grammar, not a copy of a specific artwork, logo,
  mascot, or copyrighted sprite.

## Do / Don't

- Do: clash pink with turquoise and yellow; outline in black.
- Do: mix one pattern with flat fields per view.
- Don't: mute the palette into tasteful pastels only.
- Don't: pattern behind body text.

## AI implementation checklist

1. Set speckled cream ground and black outline system.
2. Choose three clashing colors plus pastel support.
3. Add squiggle or terrazzo pattern in bands, not everywhere.
4. Tilt badges and shapes; keep text horizontal.
5. Verify contrast on plain fields.

## Portable CSS token sketch

```css
:root {
  --memphis-cream: #f6efe3;
  --memphis-pink: #ff5da2;
  --memphis-turquoise: #19b8b0;
  --memphis-yellow: #ffd23f;
  --memphis-cobalt: #2743c7;
  --memphis-black: #161616;
}
```

## Motion behavior

- Motion pops and tilts: shapes bounce in with slight overshoot, badges
  wiggle once, patterns slide in bands, 250-450ms springy ease-out.
- Hover lifts cards along their hard shadow; nothing fades politely.
- Reduced motion: remove bounce and wiggle, keep color change.

## Source notes

Memphis formed in Milan in December 1980 and exhibited 1981-1987;
Sottsass left in 1985. Key works: Carlton bookcase, Bacterio pattern,
du Pasquier textiles. Numeric values are labelled conventions.

## Intellectual property note

Illegal and direct copying of logos, mascots, or copyrighted sprites is
prohibited. This skill describes design grammar, layout, color, type, and
interaction character so an AI can create original work in the style,
including lawful parody and homage. It does not grant rights to any brand's
assets, and it does not forbid lawful, transformative, or licensed use.
When a rights holder's guidelines permit fan work or secondary creation,
follow those guidelines.

## Sources

- <https://designmuseum.org/memphis>
- <https://designbycurio.com/learn/memphis-sottsass-1981>
