---
name: sony-design
description: "Use when designing or reviewing a UI in the Sony design language. Covers Create New Standards, Kando, Visionary Integrity Empathy, Harmonic Presence, content-first cinematic layout, SST typography, and restrained premium product UI."
license: CC0-1.0
metadata:
  version: "1.0"
  language: "en"
---

# Sony Design — Design Skill

## Purpose

Use this skill to design, implement, or review an interface that should feel
like Sony: premium consumer electronics, entertainment, imaging, audio, and
creator tools. It is a portable summary for any AI assistant or human
designer, based on official Sony Design material.

Important difference from token-based systems: Sony does **not** publish a
single public UI design-token system comparable to Material, Fluent, Carbon,
Atlassian, or Ant Design. Sony design is a philosophy and a family of product
expressions (BRAVIA, Xperia, PlayStation, Alpha, Walkman, headphones), each
with its own personality. This skill therefore separates official philosophy
and documented product concepts from derived UI conventions. Never present a
spacing scale or color token in this file as an official Sony token.

## Core model

- Sony Design Philosophy: **Create New Standards**. Through design, Sony
  envisions new paradigms, gives meaning to ideas, and engages globally, in a
  process that resonates with a diversity of values and brings new standards
  into being.
- Three supporting attitudes are widely used to explain the philosophy:
  **Visionary** (do what has never been done, with curiosity and imagination),
  **Integrity** (sincere commitment and relentless refinement toward a distinct
  essence), and **Empathy** (deep understanding of people and social context,
  appealing to human emotion).
- Sony's Purpose is to fill the world with emotion through creativity and
  technology. The key concept is **Kando**: emotion that moves people, shared
  between creators and audiences. A Sony interface is judged by the emotional
  value created between the design and its user, not by feature count.
- Design at Sony spans product, service, UI/UX, communication, branding,
  spatial, and material design. The interface is one layer of a total
  experience that includes hardware form, materials, sound, and content.
- Inclusive design is a group-wide commitment: accessibility is treated as
  part of sharing Kando with more people, across seeing, hearing, and
  operating.

## Layout principles

Derived from documented Sony product concepts, especially BRAVIA
**Harmonic Presence** (2026 models) and **One Slate**:

- **Content is the hero.** Picture, sound, game, photo, or music fills the
  stage. Chrome, bezels, menus, and controls minimize distraction and appear
  when needed. One Slate fuses screen and bezel into a single slate to
  maximize experience.
- **Harmony with the space.** Shapes, textures, and spatial relationships
  blend elegantly into the living space. The room should feel better because
  the product is there. In UI terms: surfaces should sit calmly in their
  environment, not shout over it.
- **Harmony between devices.** Every product keeps a distinct personality and
  appeal while belonging to one family. Do not flatten BRAVIA, PlayStation,
  Xperia, and Alpha into one identical template; share principles, not skins.
- **Harmony with the experience.** Design naturally sparks and heightens the
  experience: watching, listening, using, connecting people, and deepening
  shared enjoyment. Even configuration can become an experience that builds
  anticipation, as in BRAVIA My Cinema, instead of complex text-based
  operation.
- **Beyond minimalism.** Sony previously limited product presence to protect
  immersion. Harmonic Presence asks whether subduing presence is the only
  answer, and moves toward design that harmonizes with life and enriches it.
  Minimal is a starting point, not the goal.

### Project convention (not official Sony tokens)

When a design tool needs numbers, a Sony-like starting convention is:

- Spacing steps: 4, 8, 12, 16, 24, 32, 48, 64, 96px, with larger cinematic
  margins on TV and hero surfaces.
- Screen side margin: 24px on phone, 48-80px on TV and desktop hero layouts.
- Corner radius: small and precise, 4-12px for controls and cards; large
  pill radii belong to other systems unless the product family uses them.
- One focal element per screen. Secondary controls recede in contrast, size,
  or opacity until focused or hovered.
- Focus states for remote and controller navigation must be unmistakable:
  scale, brightness, outline, or elevation change that reads from across a
  room.

Label these as conventions in design files and code comments.

## Design character and beauty

Sony beauty is **emotional precision**: technology refined until it feels
inevitable, then tuned until it moves you. The pleasure is not decoration; it
is the moment a screen, a sound, or a shutter feels exactly right.

### Visual signature

- Black and near-black stages with luminous content. Sony interfaces often
  behave like a cinema or a viewfinder: darkness around, brilliance in the
  center. White and light surfaces appear in creator, camera, and web
  contexts with the same restraint.
- Essential geometric forms. Cylinders, cubes, slates, and circles reflect
  function and role, from home-theater hardware to graphic identity. The
  circle recurs as a touchpoint symbol, from lens and dial to spectrum and
  dream motifs.
- Materials matter. Sony design stories repeatedly explore material dialogue:
  textures, finishes, recycled and blended materials, lenticular surfaces,
  low-reflection films, and tactile button shaping. In UI, material honesty
  means surfaces should suggest what they are: glass, metal, matte, light.
- Distinct family personalities: PlayStation is sculptural and futuristic,
  BRAVIA is architectural and calm, Xperia is a creator's viewfinder, Alpha
  is an instrument, Walkman and headphones are intimate and tactile. Unity
  comes from philosophy and refinement, not identical components.

### Color, type, and iconography

- Color serves content fidelity first. Imaging and display products promise
  authentic color; UI color must not distort or compete with the picture,
  photo, or video being judged. Accent color is used sparingly as a signal.
- There is no single public Sony UI accent token. Product families carry
  their own accents. Choose one accent per surface, derive it from the
  product or content, and keep neutrals dominant.
- Typography: **SST**, Sony's corporate typeface developed with Monotype,
  hybrids Frutiger's organic readability with Helvetica's sharp geometrics.
  It supports 93 languages, with ample apertures and counters for legibility
  at small sizes and optical corrections so lines look consistent. Its
  notable feature is having no notable features: it lets products and brands
  speak for themselves.
- Type hierarchy is quiet and confident. Large light or regular headlines,
  generous line spacing, and restrained weights are more Sony than heavy
  marketing boldness everywhere.
- Iconography is precise and minimal, drawn like product markings. PlayStation
  shape symbols (triangle, circle, cross, square) are brand marks with deep
  recognition; use them only where PlayStation meaning is intended, never as
  generic decoration.

### Motion and interaction feel

- Motion should feel like light and sound: smooth, anticipatory, and
  emotional. Transitions build expectation before content starts, as in a
  cinema dimming its lights.
- Controls respond with tactile certainty. Shaped button surfaces, tactile
  dots, dials, and shutter-like feedback show that Sony treats touch as part
  of the interface, including for inclusive design.
- Sound is a design material. UI sounds, startup tones, and spatial audio
  cues are part of the experience; design them with the same restraint as
  visuals, and always provide silent operation.

### What makes it beautiful, and what breaks it

- Beautiful: a dark quiet stage, one luminous focal point, exact alignment,
  honest materials, SST type at calm weights, and a single emotional moment
  the whole screen exists to deliver.
- Broken: generic SaaS cards with drop shadows, rainbow gradients, playful
  rounded everything, feature-list clutter over content, and copying another
  brand's token system while calling it Sony.

### Beauty review questions

1. What is the Kando moment on this screen, in one sentence?
2. Does content lead while chrome recedes?
3. Would this harmonize with the room, the device family, and the experience?
4. Is the product family's personality distinct, or flattened into a template?
5. Are materials, type, and motion refined to a distinct essence?

## Practical application guidance

- TV and living-room UI: design for distance and remote focus first. Large
  type, few choices per row, cinematic imagery, settings expressed as
  experiences rather than text forms where possible.
- Camera and creator UI: instrument clarity. Exposure, focus, and recording
  state must read instantly; color must not lie about the image.
- Audio UI: intimacy and tactility. Show the signal path, the space, and the
  feeling of sound, not only numeric settings.
- Mobile UI: viewfinder thinking. Full-bleed content, controls at the edges,
  creation actions within thumb reach.
- Always design light, dark, and accessibility variants together, including
  reduced motion, captions, audio description hooks, and high contrast.

## Application domains

This style must work across every medium below; keep the same character in
each, changing only the material.

- **Artistic expression and fine art:** emotional precision: dark quiet stage, one luminous focal point, Kando. Signature: SST typeface, honest materials, product-family personalities.
- **Information display:** exact alignment, calm spacing conventions, inclusive design. Hierarchy must survive at poster,
  page, and screen sizes without adding foreign decoration.
- **Graphic design:** posters, editorial, packaging, and identity use the
  signature above with era-true type and palette; one motif, repeated
  with discipline, beats many motifs used once.
- **GUI:** translate the signature into surfaces, controls, icons, and
  states. Ornament frames content and never covers it; focus, hover, and
  error states stay visible and accessible.
- **App development:** PlayStation/BRAVIA/Xperia/Alpha dialects kept distinct. Implement with the token sketch and motion
  behavior in this file; verify contrast, target sizes, and reduced
  motion in the real build.
- **AI image generation:** prompt recipe: "dark stage, single glowing product, cinematic light, minimal typography, emotional stillness". Negative prompt:
  "cluttered specs, generic tech blue, copied shape symbols as decoration". Generate the grammar, not a copy of a specific artwork, logo,
  mascot, or copyrighted sprite.

## Do / Don't

Do:

- Start from the emotional moment and work backward to layout.
- Keep one focal point; let everything else recede.
- Give each product family its own personality inside shared principles.
- Treat material, sound, and touch as interface layers.
- Label every numeric scale as a project convention.

Don't:

- Invent official Sony tokens, spacing scales, or color roles.
- Bury content under chrome, cards, and badges.
- Use PlayStation symbols or product marks as generic decoration.
- Copy Material, Fluent, or Apple components and call the result Sony.
- Pursue minimalism so far that presence, personality, and emotion disappear.

## AI implementation checklist

1. Name the product family and its personality in one line.
2. State the Kando moment the screen must deliver.
3. Lay out content first; place chrome at edges or on demand.
4. Choose neutrals plus one accent; verify content color fidelity.
5. Set type in SST or a close humanist sans; keep weights restrained.
6. Define focus, hover, and remote/controller states for distance viewing.
7. Design motion and sound as one anticipatory sequence, with silent and
   reduced-motion alternatives.
8. Test accessibility: contrast, captions, scalable text, inclusive operation.
9. Report which values are conventions rather than official Sony standards.

## Portable CSS token sketch

```css
:root {
  /* Convention for mockups. Sony publishes no public UI token system. */
  --sony-stage: #000000;
  --sony-surface: #101012;
  --sony-surface-raised: #1a1a1e;
  --sony-text: #f5f5f7;
  --sony-text-secondary: #a1a1a6;
  --sony-accent: #ffffff;
  --sony-space-1: 4px;
  --sony-space-2: 8px;
  --sony-space-3: 12px;
  --sony-space-4: 16px;
  --sony-space-6: 24px;
  --sony-space-8: 32px;
  --sony-space-12: 48px;
  --sony-space-16: 64px;
  --sony-radius-control: 8px;
  --sony-radius-card: 12px;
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

- **Character.** Motion serves Kando: one emotional moment, calmly staged.
  Sony publishes no public motion tokens, so the values here are project
  conventions. The interface recedes; content, light, and sound carry the
  feeling.
- **Timing convention.** 150-250ms for focus and selection change,
  300-500ms for scene and mode transitions, 600-1000ms only for brand
  moments such as boot, splash, and gallery reveals. Long, smooth
  ease-out curves; no bounce, no elastic overshoot.
- **Patterns.** Focus glides between items with a soft highlight rather
  than jumping; images crossfade and scale very slightly (Ken Burns at
  restrained speed) in ambient modes; menus fade in place instead of
  sliding aggressively; the luminous focal point brightens as surrounding
  UI dims. PlayStation-family surfaces may use sculptural 3D transitions,
  BRAVIA-family surfaces stay architectural and slow.
- **Sound pairing.** Interface sounds are short, warm, and sparse, timed to
  the visual settle, never to the start of movement.
- **Reduced motion.** Replace glides and scales with crossfades; disable
  ambient image movement entirely.

## Source notes

Reference basis: official Sony Design pages and the Monotype SST
case study. Create New Standards, Kando, Harmonic Presence, and One Slate are
documented Sony concepts. Numeric layout values in this skill are labelled
project conventions because Sony publishes no public UI token system.


## Intellectual property note

Illegal and direct copying of logos, mascots, or copyrighted sprites is
prohibited. This skill describes design grammar, layout, color, type, and
interaction character so an AI can create original work in the style,
including lawful parody and homage. It does not grant rights to any brand's
assets, and it does not forbid lawful, transformative, or licensed use.
When a rights holder's guidelines permit fan work or secondary creation,
follow those guidelines.

## Sources

- <https://www.sony.com/en/SonyInfo/design/about/>
- <https://www.sony.com/en/SonyInfo/design/>
- <https://www.sony.com/en/SonyInfo/design/stories/HarmonicPresence/>
- <https://www.sony.com/en/SonyInfo/design/stories/ExploraDream/>
- <https://www.monotype.com/resources/case-studies/one-typeface-93-languages-for-sony>
