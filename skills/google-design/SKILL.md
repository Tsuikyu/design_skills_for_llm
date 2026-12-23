---
name: google-design
description: "Use when designing or reviewing a UI in Google Material Design 3, including the 2026 Material 3 Expressive layout and spacing system. Covers breakpoints, panes, bars, rails, spacing tokens, and adaptive layout decisions."
license: CC0-1.0
metadata:
  version: "1.0"
  language: "en"
---

# Google Material Design — Design Skill

## Purpose

Use this skill to design, implement, or review an interface that should feel like
current Google Material Design 3, including Material 3 Expressive as it stood in
late 2026. It is a portable summary for any AI assistant or human designer. It is
not a copy of Google's documentation; check the official sources above before
shipping a product that claims Material compliance.

## 2026 status — read this first

- At Google I/O 2026 (published 2026-05-19), Material announced the **Expressive
  layout system**: a layout scaffold for mobile, desktop, spatial, watch, and XR
  contexts, plus a **new spacing system** built into Material components.
- The new spacing system is built on an **8dp scale** where **space100 = 8dp**.
  Spacing tokens are applied to margins, padding, and gaps so spacing can adapt
  programmatically to device type and density settings.
- By 2026-12-17, Google reported that **Compose Material 3 1.5.0 is stable,
  including Material 3 Expressive APIs**, and that adaptive layouts can be built
  with the Navigation 3 library in the Material adaptive library.
- Do not treat Material 2 as the target for new work. Do not describe Material 3
  Expressive as "Material 4"; it is an evolution of Material 3.
- Expressive does not mean "add decoration everywhere." Use stronger shape,
  color, type emphasis, and spring-like motion to clarify hierarchy and state,
  while keeping labels, targets, and reading order clear.

## Core model

Material layout is organized as a scaffold inside a window:

- **Window** — frames the app or product; it may be resized, moved, split, or
  shown beside other windows.
- **Bars** — frame content and hold navigation or essential actions, such as an
  app bar at the top or a navigation bar on compact widths.
- **Rails** — occupy perimeter space around panes and hold navigation, toolbars,
  chat inputs, floating action buttons, or other primary controls.
- **Panes** — hold the actual content. A layout normally has **1 to 3 panes**.
  All content belongs in a pane.
- **Grid and rulers** — global alignment lines that keep columns, margins, and
  building blocks consistent across the product.
- **Containment** — panes may blend with the background (implicit grouping) or be
  separated by color or outline (explicit grouping). In spatial/XR contexts,
  container color separates panes from the environment.
- **Drag handles** — let people resize flexible panes or collapse/expand fixed
  panes between one-pane and two-pane arrangements.

## Breakpoints

Design for window width, not for a named device. A device changes breakpoint when
it rotates, unfolds, enters multi-window mode, or its window is resized.

| Breakpoint | Width | Typical context | Recommended panes |
| --- | ---: | --- | ---: |
| Compact | under 600dp | Phone in portrait | 1 |
| Medium | 600–839dp | Tablet portrait, unfolded foldable portrait | 1, sometimes 2 |
| Expanded | 840–1199dp | Phone/tablet landscape, desktop | 2, sometimes 1 |
| Large | 1200–1599dp | Desktop | 2, sometimes 1 |
| Extra-large | 1600dp and up | Desktop, ultra-wide monitor | 2, sometimes 1 or 3 |

Navigation guidance by breakpoint:

| Breakpoint | Navigation starting point |
| --- | --- |
| Compact | Navigation bar; modal expanded navigation rail when needed |
| Medium | Navigation bar or modal expanded navigation rail |
| Expanded | Modal or standard expanded navigation rail |
| Large | Modal or standard expanded navigation rail |
| Extra-large | Modal or standard expanded navigation rail |

When moving across breakpoints, explicitly decide what to:

1. **Reveal** — show navigation, metadata, or a second pane that was hidden.
2. **Divide** — split one pane into list/detail or primary/supporting panes.
3. **Resize** — grow cards, feeds, lists, imagery, or panes; keep body text
   roughly within 40–60 characters per line by adjusting margins and type.
4. **Reposition** — move actions toward the leading edge, add a column, or add
   negative space while preserving reachability.
5. **Swap** — replace a component with a functionally equivalent one, such as a
   bottom navigation bar becoming a navigation rail. Never swap unlike things,
   such as a button for a chip, merely to fill space.

Adaptive strategies for panes are **show/hide**, **levitate** (a pane floats
above others, like a dialog), and **reflow** (panes rearrange as space changes).
Panes may be fixed, flexible, floating, or semi-permanent; at least one pane in
a layout should be flexible.

## Spacing system (2026)

### Rules

- Base unit: **space100 = 8dp**.
- A token number is a percentage of the base unit: space50 = 4dp,
  space150 = 12dp, space200 = 16dp, space300 = 24dp.
- Main spacing units are multiples of 8dp. Smaller nested units such as 2dp,
  4dp, 6dp, and 10dp exist where components need finer alignment.
- Apply tokens to **padding**, **gaps**, and **margins**. Prefer parent padding
  and container gaps before child margins; child margins tend to become uneven
  and multiply tokens.
- Use directional language: horizontal, vertical, leading, trailing, top,
  bottom, gap. Leading and trailing swap in right-to-left layouts.
- Spacing may remap by context: mobile versus desktop, density setting, form
  factor, or component state. Tokenize that remapping instead of scattering
  one-off values.
- Official note: the spacing-system tokens described on the Material site are
  used in Jetpack Compose; web and Android Views availability was listed as
  unavailable on the spacing documentation. On the web, mirror the
  token values in CSS variables rather than claiming official token support.

### System spacing tokens

| Token | Value | Token | Value |
| --- | ---: | --- | ---: |
| space0 | 0dp | space250 | 20dp |
| space25 | 2dp | space300 | 24dp |
| space50 | 4dp | space400 | 32dp |
| space75 | 6dp | space450 | 36dp |
| space100 | 8dp | space500 | 40dp |
| space125 | 10dp | space600 | 48dp |
| space150 | 12dp | space700 | 56dp |
| space175 | 14dp | space800 | 64dp |
| space200 | 16dp | space900 | 72dp |

Custom tokens should follow the same multiplier pattern. For example,
space225 = 18dp because 8dp × 2.25 = 18dp.

## Design character and beauty

Material beauty is **systematic emotion**: color, shape, type, and motion are
generated from rules, then tuned until the result feels personal and alive.
Material 3 aims for personal, adaptive, and expressive experiences. M3
Expressive goes further with vibrant styles, flexible components, and fully
integrated motion, because expressive interfaces create an emotional
connection and a stronger sense of mood.

### Visual signature

- Large, soft, contrasting shapes. Fully rounded buttons, pill-shaped active
  navigation indicators, rounded-rectangle FABs, and segmented expressive
  lists are recognizable at a glance.
- The expanded shape library offers 35 shapes for decorative detail and shape
  morphing in image crops, avatars, loading indicators, and progress. Shape
  itself communicates state: toggle icon buttons rest round when unselected,
  become square when selected, and morph squarer while pressed.
- Surfaces are tonal, not just shadowed. Surface container roles from lowest
  to highest create layering with color tone; elevation and shadow support
  rather than replace that tonal hierarchy.

### Color, type, and iconography

- **Dynamic color** derives an accessible scheme from a wallpaper or content
  seed color. A product may use a static baseline or brand scheme instead, but
  it must still speak in color roles.
- Color roles are the connective tissue: primary for the most important
  actions, secondary for lower emphasis, tertiary for small special emphasis,
  container roles as fills, and "on" roles for text and icons on top of their
  paired fill. Accessible pairings are built into the system; do not break
  them by mixing roles freely.
- Typography has 15 baseline and 15 emphasized styles. Emphasized styles,
  added in the expressive update, carry higher weight for selection, actions,
  headlines, and editorial moments. A brand typeface may serve display and
  headline styles while a plain typeface keeps body and label text readable;
  Roboto is the default for both.
- Icons are simple, geometric, and friendly. Active navigation destinations
  switch from outlined to filled icons inside a pill indicator. Button leading
  icons are 20dp in M3.

### Motion and interaction feel

- The motion physics system is spring-based. The **Expressive** scheme, the
  recommended default, overshoots slightly and bounces into place for hero
  moments and key interactions; the **Standard** scheme is calmer.
- Spatial specs animate position, size, shape, and orientation with overshoot.
  Effect specs animate color and opacity without overshoot. Speeds are default,
  fast, and slow, chosen by element size and travel distance.
- Motion is centralized through tokens and theme, so custom components inherit
  the same feel instead of inventing scattered animation specs.

### What makes it beautiful, and what breaks it

- Beautiful: a confident seed color expanded into tonal surfaces, one or two
  expressive shape moments per screen, emphasized type at editorial points,
  and springs that make state changes feel physical.
- Broken: every component in a different bright color, decorative shapes with
  no state or hierarchy role, Material 2 habits (small slightly rounded
  buttons, elevation-only surfaces), and motion that bounces everything
  equally until nothing feels important.

### Beauty review questions

1. Can the whole palette be explained by color roles and one seed?
2. Does shape communicate state, or is it only decoration?
3. Are emphasized type styles reserved for real emphasis?
4. Do spatial springs overshoot while color and opacity effects do not?
5. Would the screen still feel personal if dynamic color changed the seed?

## Practical application guidance

These are application defaults derived from the token scale, not a substitute
for component specifications:

- Compact page side margin: start at **16dp** (space200).
- Medium and wider page side margin: start at **24dp** (space300).
- Gap between panes: start at **24dp** (space300); use a spacer with a drag
  handle when panes are resizable.
- Card internal padding: **16dp** (space200); gap between stacked cards:
  **8dp** (space100) unless the feed pattern specifies otherwise.
- Icon-to-label and tightly related inline gaps: **8dp** (space100).
- Section separation inside a pane: **24dp** (space300), increasing to
  **32dp** (space400) for major sections.
- Touch targets: keep interactive targets at least **48 × 48dp** even when the
  visible glyph or container is smaller.
- Dialog padding commonly starts at **24dp**, with **8dp** between action
  buttons; verify against the current component page for the exact variant.

## Expressive design guidance

- Use shape as a hierarchy tool: related actions may share a shape family, and
  pressed/selected states may morph shape when the component supports it.
- Use emphasized type and color for the primary action or key data, not for
  every element. If everything is emphasized, nothing is.
- Motion should feel physical and explain cause and effect: where an element
  came from, where it went, and what changed. Respect reduced-motion settings.
- Floating toolbars, split buttons, button groups, and expressive chips, text
  fields, lists, menus, and time pickers are part of the late-2026 Expressive
  component set; use them only when their function matches the task.
- Keep text labels on important actions. Removing labels to look minimal can
  reduce usability.
- Dynamic color and personalization must still pass contrast checks in light
  and dark themes.

## Application domains

This style must work across every medium below; keep the same character in
each, changing only the material.

- **Artistic expression and fine art:** systematic emotion: dynamic color, tonal surfaces, morphing shapes, emphasized type. Signature: 35-shape library, filled active icons in pill indicators.
- **Information display:** 8dp spacing scale, scaffold panes, breakpoints 600/840/1200/1600. Hierarchy must survive at poster,
  page, and screen sizes without adding foreign decoration.
- **Graphic design:** posters, editorial, packaging, and identity use the
  signature above with era-true type and palette; one motif, repeated
  with discipline, beats many motifs used once.
- **GUI:** translate the signature into surfaces, controls, icons, and
  states. Ornament frames content and never covers it; focus, hover, and
  error states stay visible and accessible.
- **App development:** Compose Material 3 components, spring motion, color roles. Implement with the token sketch and motion
  behavior in this file; verify contrast, target sizes, and reduced
  motion in the real build.
- **AI image generation:** prompt recipe: "expressive material design poster, bold shapes, dynamic color palette, large typography, tonal layers". Negative prompt:
  "skeuomorphism, random rainbow, thin unreadable type". Generate the grammar, not a copy of a specific artwork, logo,
  mascot, or copyrighted sprite.

## Do / Don't

Do:

- Start from breakpoint and pane structure before styling components.
- Let a larger window reveal or divide content instead of merely stretching a
  phone layout.
- Tokenize spacing and remap tokens for density and form factor.
- Design compact, medium, and expanded states for every primary view.
- Test rotation, fold/unfold, multi-window, RTL, large text, and dark theme.

Don't:

- Design for one phone model and assume it scales.
- Hard-code arbitrary spacing values that are not on the token scale.
- Put margins on every child instead of padding/gaps on the parent.
- Use three panes on a compact window or squeeze two dense panes into medium
  width when one pane would read better.
- Copy Material 2 patterns into a new Material 3 Expressive product.

## AI implementation checklist

1. Identify the target breakpoints and pane count for each.
2. Choose bars and rails per breakpoint; confirm navigation remains reachable.
3. Define spacing tokens first; map page margin, pane gap, card padding, and
   section gaps to tokens.
4. Build compact first, then reveal/divide/resize/reposition/swap for wider
   windows.
5. Apply Expressive shape, color, type, and motion only where they clarify
   hierarchy or state.
6. Verify 48dp targets, contrast, RTL leading/trailing behavior, large text,
   reduced motion, and keyboard/pointer use on desktop.
7. Report which breakpoint states were actually tested.

## Portable CSS token sketch

```css
:root {
  --md-space-0: 0px;
  --md-space-25: 2px;
  --md-space-50: 4px;
  --md-space-75: 6px;
  --md-space-100: 8px;
  --md-space-125: 10px;
  --md-space-150: 12px;
  --md-space-175: 14px;
  --md-space-200: 16px;
  --md-space-250: 20px;
  --md-space-300: 24px;
  --md-space-400: 32px;
  --md-space-450: 36px;
  --md-space-500: 40px;
  --md-space-600: 48px;
  --md-space-700: 56px;
  --md-space-800: 64px;
  --md-space-900: 72px;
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

- **Two systems.** Expressive spring physics for component state change
  (press, drag, expand, morph, selection), and easing-plus-duration tokens
  for transitions (enter, exit, shared axis, container transform).
- **Springs.** Spatial springs may overshoot and settle; effect springs for
  color and opacity must not overshoot. Shape morphs between the 35-shape
  library ride the same spring as size and position.
- **Easing tokens.** Standard cubic-bezier(0.2, 0, 0, 1); standard
  decelerate (0, 0, 0, 1) for entering; standard accelerate (0.3, 0, 1, 1)
  for exiting; emphasized decelerate (0.05, 0.7, 0.1, 1) and emphasized
  accelerate (0.3, 0, 0.8, 0.15) for prominent surfaces. Things decelerate
  in and accelerate out.
- **Duration tokens.** Short 50/100/150/200ms for state layers, icons, and
  selection; medium 250-400ms for entering elements and expanding cards;
  long 450-600ms for large surfaces and full-screen transitions; extra-long
  700-1000ms only for rare ambient motion. Typical pairing: emphasized
  500ms on-screen, emphasized decelerate 400ms enter, emphasized accelerate
  200ms exit.
- **Choreography.** Container transform keeps the tapped element's identity
  as it becomes the next surface; shared-axis moves along one axis for
  related steps; fade-through for unrelated destinations. Ripple expands
  from the touch point; the active navigation pill slides and its icon
  fills.
- **Reduced motion.** Replace springs and large translations with short
  fades; keep state change legible without movement.

## Source notes

Reference basis: the official Material pages listed in the Sources section. Values in the breakpoint and spacing-token tables are official.
"Application defaults" are practical starting points derived from those tokens
and must yield to current component specifications.


## Intellectual property note

Illegal and direct copying of logos, mascots, or copyrighted sprites is
prohibited. This skill describes design grammar, layout, color, type, and
interaction character so an AI can create original work in the style,
including lawful parody and homage. It does not grant rights to any brand's
assets, and it does not forbid lawful, transformative, or licensed use.
When a rights holder's guidelines permit fan work or secondary creation,
follow those guidelines.

## Sources

- <https://m3.material.io/foundations/layout/layout-overview/parts-of-layout>
- <https://m3.material.io/m3/pages/breakpoints>
- <https://m3.material.io/styles/spacing>
- <https://m3.material.io/styles/spacing/tokens/>
- <https://m3.material.io/blog/whats-new-at-io26>
- <https://m3.material.io/blog/2026-wrapped>
- <https://m3.material.io/get-started>
- <https://m3.material.io/styles/color/roles>
- <https://m3.material.io/styles/typography/type-scale-tokens>
