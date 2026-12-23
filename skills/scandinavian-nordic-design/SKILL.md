---
name: scandinavian-nordic-design
description: "HISTORICAL STYLE. Use only when the user asks for Scandinavian Nordic design: light, honest materials, hygge warmth, democratic functionalism, for art, media, and UI."
license: CC0-1.0
metadata:
  version: "1.0"
  language: "en"
---

# Scandinavian Nordic design skills

## Historical designation — read first

This is a **historical design movement** skill: a reconstruction of a past
era's visual character for art, media, and UI work. It is not a modern brand
design system. Do not blend it into modern design, or modernize it silently,
unless the user explicitly asks for a hybrid, fusion, or accessibility
retrofit. When the user asks for this style by name, commit to its character
fully, including its excesses and constraints.

## Purpose

Use when designing interiors, product, editorial, branding, or UI in the
Scandinavian manner: Denmark, Sweden, Norway, Finland, and Iceland,
mid-twentieth century to today, from Aalto, Jacobsen, and Wegner to
contemporary Nordic studios.

## Core model

- **Function decides form.** Nothing is designed before its job is
  defined; form is earned through use, not decoration.
- **Light is a material.** Long dark winters made daylight scarce, so pale
  surfaces bounce it and evenings use several low warm light sources.
- **Honest natural materials.** Light wood, wool, linen, leather, ceramic,
  paper; grain and texture visible, aging gracefully.
- **Restraint, not emptiness.** Editing rather than subtracting: every
  object justifies its place, yet the room stays warm and lived in.
- **Democratic design.** Beautiful objects manufactured in quantity at a
  price ordinary families can pay; durability over replacement.

## Design character and beauty

### Philosophy
Functionalism softened by craft and egalitarianism. Hygge (Danish cozy
well-being) and lagom (Swedish just the right amount) name the goal:
comfort in adversity, minimal but not clinical.

### Visual signature
Pale wood and warm white, slim legs lifting furniture off the floor,
rounded corners, layered textiles, PH lamps with concentric shades hiding
the bulb, bent plywood curves.

### Color, type, and iconography
Warm whites, soft greys, oatmeal, pale wood, muted natural accents: moss,
clay, fjord blue. Humanist sans, generous line height, sentence case.
Icons are simple line drawings with rounded terminals, like carved wood.

### Shape and material
Soft rectangles, gentle curves from bent wood, visible joinery. Birch,
ash, oak, pine, wool, linen, stoneware with slight irregularity.

### What makes it beautiful, and what breaks it
Beautiful: warmth through texture, light treated as material, few good
things. Broken by: cold white minimalism, glossy plastic, clutter, or
dark heavy ornament.

### Beauty review questions
1. Does every element earn its place by function?
2. Does the palette bounce light rather than absorb it?
3. Is warmth present through texture, not decoration?
4. Would an ordinary family be able to own this?

## Practical application guidance

- **Art and poster:** warm white ground, one natural motif, muted accent,
  generous margins, humanist type.
- **Media and editorial:** airy columns, pale rules, photography of
  daylight and material texture, calm folios.
- **UI:** warm white surfaces, soft shadows, rounded corners, muted
  natural accent, large touch targets, layered cards like textiles.
  Suits home, health, education, and calm commerce; avoid cold grey.

## Application domains

This style must work across every medium below; keep the same character in
each, changing only the material.

- **Artistic expression and fine art:** functionalism softened by craft: comfort in scarce light. Signature: warm white, pale wood, muted natural accents, rounded corners.
- **Information display:** light as material, layered textiles, honest materials. Hierarchy must survive at poster,
  page, and screen sizes without adding foreign decoration.
- **Graphic design:** posters, editorial, packaging, and identity use the
  signature above with era-true type and palette; one motif, repeated
  with discipline, beats many motifs used once.
- **GUI:** translate the signature into surfaces, controls, icons, and
  states. Ornament frames content and never covers it; focus, hover, and
  error states stay visible and accessible.
- **App development:** soft shadows, large targets, layered cards, calm accent. Implement with the token sketch and motion
  behavior in this file; verify contrast, target sizes, and reduced
  motion in the real build.
- **AI image generation:** prompt recipe: "scandinavian interior, pale wood, warm white, layered textiles, soft daylight, simple furniture". Negative prompt:
  "cold minimalism, glossy black, neon, clutter". Generate the grammar, not a copy of a specific artwork, logo,
  mascot, or copyrighted sprite.

## Do / Don't

- Do: warm the whites; layer texture; design for scarce light.
- Do: choose few, durable, well-made elements.
- Don't: confuse it with austere minimalism; add hygge.
- Don't: use glossy black, neon, or heavy ornament.

## AI implementation checklist

1. Define function before form for each element.
2. Set warm white, pale wood, muted natural palette.
3. Add texture layers: textile, grain, ceramic irregularity.
4. Use rounded corners and soft, low shadows.
5. Check warmth at small size; remove anything cold or cluttered.

## Portable CSS token sketch

```css
:root {
  --nordic-white: #faf7f1;
  --nordic-oatmeal: #e8dfd0;
  --nordic-wood: #d9b98f;
  --nordic-moss: #7d8b6f;
  --nordic-clay: #b0765a;
  --nordic-ink: #33302b;
}
```

## Motion behavior

- Motion is calm and physical: soft fades, gentle slides, 250-400ms
  ease-out, like light changing in a room. Nothing bounces or flashes.
- State change is shown by warmth: a surface brightens, a shadow deepens
  slightly.
- Reduced motion: crossfades only, which suits the style natively.

## Source notes

Scandinavian design emerged through early-to-mid twentieth-century
functionalism (Stockholm Exhibition 1930, Swedish funkis) and peaked in
the 1950s. Strictly, Scandinavia is Denmark, Norway, Sweden; Nordic adds
Finland and Iceland. Numeric values are labelled conventions.

## Intellectual property note

Illegal and direct copying of logos, mascots, or copyrighted sprites is
prohibited. This skill describes design grammar, layout, color, type, and
interaction character so an AI can create original work in the style,
including lawful parody and homage. It does not grant rights to any brand's
assets, and it does not forbid lawful, transformative, or licensed use.
When a rights holder's guidelines permit fan work or secondary creation,
follow those guidelines.

## Sources

- <https://culturedeye.com/en/design/guides/scandinavian-design>
- <https://visuraarchitecture.com/the-formula-behind-scandinavian-design/>
