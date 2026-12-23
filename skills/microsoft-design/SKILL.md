---
name: microsoft-design
description: "Use when designing or reviewing a UI in Microsoft Fluent 2. Covers the 4px global spacing ramp, grid anatomy and types, alignment, breakpoints, responsive techniques, and touch targets."
license: CC0-1.0
metadata:
  version: "1.0"
  language: "en"
---

# Microsoft Fluent 2 — Design Skill

## Purpose

Use this skill to design, implement, or review an interface that should follow
Microsoft Fluent 2 layout guidance. It is a portable summary for any AI
assistant or human designer, based on the official Fluent 2 layout page. It is not a copy of Microsoft's documentation.

## Core model

Fluent layout uses space to show relationships, rank importance, and make
decisions comfortable on any screen.

- Elements placed close together read as related. More space weakens the
  perceived relationship.
- Repeating the same spacing pattern signals equal weight and connection.
- Space can group information and create sections without divider lines.
- Elements with more surrounding space draw focus and read as more important.
  Elements packed too tightly may be noticed as a group but not processed
  individually.
- White space is functional: it gives the eye rest, creates rhythm, and marks
  areas of focus. Dense screens still need a legible rhythm.

## Fluent 2 and WinUI: language versus framework (2026 state)

Checked 2026-12-23: Microsoft has not announced a new design language
replacing Fluent. The name that sounds like one is **WinUI** (Windows UI
Library), and it is a framework, not a design language. Keep the two apart:

- **Fluent 2** is the design language: principles, materials (mica, acrylic,
  smoke), color, type, shape, elevation, and motion in this file.
- **WinUI 3**, delivered through the Windows App SDK, is the recommended
  native UI framework for new Windows desktop apps. It implements Fluent:
  modern controls and styles, XAML with C# or C++, running on Windows 10
  version 1809 and later, including Windows 11.
- Designing "in WinUI" therefore means designing in Fluent with WinUI's
  control set and behaviors: NavigationView, command bars, dialogs, mica and
  acrylic backdrops, Segoe UI Variable, and system light/dark themes. Do not
  invent a separate "Windows UI" visual style on top of Fluent.

The 2026 movement is adoption, not a new language. Microsoft recommitted to
WinUI as the native framework for Windows 11, moved mainline WinUI
development into the open on GitHub, and is rewriting legacy shell surfaces
with it: Start menu, Windows Search, the Run dialog, AutoPlay, File Explorer
properties and context menus, and other Win32-era dialogs. The December 2026
update shipped the WinUI 3 Search rebuild and a Fluent Run dialog. The
design consequence is consistency arriving surface by surface: legacy
dialogs, Metro-era flyouts, and Win32 chrome are being replaced by centered
Fluent dialogs with rounded corners, system theme support, and consistent
spacing. When designing Windows software in 2026, match the modern Fluent
surfaces, not the legacy ones still being replaced.

One related experiment: **Microsoft.UI.Reactor** (announced October 2026) is
an experimental C#-first, declarative way to author WinUI interfaces without
XAML, in the spirit of React, SwiftUI, and Jetpack Compose. It renders real
WinUI controls, so the visual result is still Fluent. It does not replace
WinUI or XAML, and its API may change. Treat it as an authoring method, not
a style.

## Global spacing ramp

### Rules

- Base unit: **4px**. The ramp is a 4x system.
- The ramp is multi-platform: values are points (pt) on iOS,
  density-independent pixels (dp) on Android, and pixels (px) in Web React.
  Values follow native platform scaling and pixel density.
- Space is measured from an element's bounding box.
- Values 2, 6, and 10 intentionally sit off the 4px grid. They account for
  extra padding inside Fluent icons and align icons to the 4px grid.
- Use the ramp consistently, but do not apply the same spacer blindly when it
  breaks visual rhythm. Adjust spacers so text left-aligns and icons
  center-align in lists and repeated patterns.
- Spacing must still leave room for minimum touch targets:
  **44 × 44** on iOS and Web, **48 × 48** on Android.

### Ramp tokens

| Token | Value | Token | Value |
| --- | ---: | --- | ---: |
| sizeNone | 0 | size240 | 24 |
| size20 | 2 | size280 | 28 |
| size40 | 4 | size320 | 32 |
| size60 | 6 | size360 | 36 |
| size80 | 8 | size400 | 40 |
| size100 | 10 | size480 | 48 |
| size120 | 12 | size520 | 52 |
| size160 | 16 | size560 | 56 |
| size200 | 20 |  |  |

### Applying spacing at four levels

- **Component spacing** — small spacers inside a component. Related parts stay
  close enough to read as one unit, but distinct enough to perceive separately.
  Typical starting range: 4–12.
- **Pattern spacing** — repeated spacing across a pattern, such as list rows,
  cards, or form fields. Consistency creates familiar rhythm across products.
  Typical starting range: 8–16.
- **Layout spacing** — larger gaps that direct the eye to important areas and
  guide reading order between sections. Typical starting range: 16–48.
- **Responsive spacing** — spacing changes with device and window scale.
  Reconsider component, pattern, and layout spacing at each breakpoint instead
  of scaling everything proportionally.

The ranges above are application guidance derived from the ramp; the official
page defines the ramp and the four levels, not a single mandatory value per
level.

## Grid

### Anatomy

Every grid is built from:

- **Columns** — vertical fields where elements are placed. A **12-column**
  framework is common because it divides cleanly into halves, thirds, fourths,
  and sixths and adapts responsively.
- **Gutters** — negative space between columns. Gutter width should be a
  multiple of the 4px base unit and may change at breakpoints.
- **Margins** — space outside the columns and rows. Margins may be fixed or
  percentage-based and may change at breakpoints.
- **Regions** — groupings of columns, rows, or modules. The most important
  content occupies the largest regions.

There is no single grid behavior for all content. Choose fixed, stretch, or
hybrid behavior according to the content type, then apply it consistently.

### Grid types

- **Baseline grid** — dense horizontal rows that align text baselines and create
  vertical rhythm. Especially useful for text spanning multiple columns.
- **Column grid** — evenly spaced vertical fields; the common web layout.
  Usually 12 columns.
- **Manuscript grid** — one large text block surrounded by margins; protects
  line length and readability for long-form content.
- **Modular grid** — columns plus rows forming cells/modules for dashboards,
  galleries, and card matrices.

## Alignment

- **Vertical alignment** — top, center, and bottom edges share a horizontal
  plane.
- **Horizontal alignment** — left, center, and right edges share a vertical
  plane.
- **Object alignment** — icons and images vary in size, so center-align objects
  while left-aligning text beside them.
- **Central alignment** — use when focus should sit in the middle of a region;
  do not center long body text or dense data by default.
- Consistent horizontal rhythm improves legibility. Check alignment across
  neighboring components, not only inside one component.

For right-to-left languages, mirror leading/trailing alignment and reading
order; do not leave navigation or primary actions stranded on the wrong side.

## Breakpoints

| Size class | Range (px) |
| --- | ---: |
| small | 320–479 |
| medium | 480–639 |
| large | 640–1023 |
| x-large | 1024–1365 |
| xx-large | 1366–1919 |
| xxx-large | 1920 and up |

Breakpoints are a foundation, not a device list. Design the layout behavior for
each range and test at the boundaries, especially 479/480, 639/640, 1023/1024,
1365/1366, and 1919/1920.

## Responsive versus adaptive

- **Responsive** — one fluid layout adapts continuously, typically with media
  queries. Build once; content reflows across sizes.
- **Adaptive** — distinct fixed layouts load for different available space,
  progressively enhancing as space grows.
- A mix is acceptable: a responsive content area inside an adaptive shell, for
  example. State which model each region uses.

### Responsive techniques

Use one or more of these when width changes:

1. **Reposition** — move stacked elements side by side as width grows, keeping
   natural reading order and balance.
2. **Resize** — change element size and margins; let a hero stretch full width
   while body content keeps readable margins.
3. **Reflow** — rearrange one column into two or more columns, reducing
   vertical scrolling without shrinking text.
4. **Show/hide** — reveal more detail, metadata, or controls when space allows;
   hide secondary detail first, never the primary task.
5. **Re-architect** — fork or collapse regions, such as list-plus-detail
   becoming list-then-detail, following progressive disclosure.

## Design character and beauty

Fluent beauty is **calm focus with a Microsoft signature**. The design
principles are: natural on every platform, built for focus, one for all and
all for one, and unmistakably Microsoft. Reuse native platform components and
patterns most of the time, and spend design energy on signature moments that
connect products into one family.

### Visual signature

- The historic Fluent ingredients remain visible: light, depth, motion,
  material, and scale. Depth is literal: components sit at elevations along a
  z-axis, with a consistent perceived light source.
- Shadows combine a sharp directional key shadow with a soft ambient shadow.
  Crisp shadows mean closeness; larger, softer shadows mean distance. The
  shadow ramp runs from shadow 2 for pressed or edgeless cards to shadow 64
  for pop-up dialogs. On brand-color surfaces, shadow opacity is adjusted by
  surface luminosity so elevation reads the same.
- Four materials: **solid** (opaque, mode-aware, the default), **acrylic**
  (frosted-glass translucency for transient light-dismiss surfaces such as
  menus and popovers), **mica** (opaque, subtly tinted by the desktop
  background on the active window), and **smoke** (translucent black that dims
  everything beneath a modal).
- Shapes come from four simple forms: rectangle, circle, pill, and beak.
  Corner radius is restrained: 2px small, 4px medium default, 8px large,
  12px extra-large, 50% circle. Strokes are 1px thin by default, thickening
  only for emphasis.

### Color, type, and iconography

- Color tokens are organized as neutral, brand, status, and generic aliases.
  Neutrals build surfaces and text; brand color is a recognition signal, not
  a background wash; status colors carry meaning.
- Segoe is the signature typeface, friendly and legible, with Segoe UI
  Variable on Windows. Off Windows, Fluent defaults to native system fonts so
  the experience feels familiar and accessible on each platform.
- The type ramp gives semantic roles for scannable hierarchy. Sentence case is
  the default voice. Baseline alignment distributes vertical space; centered
  text is used sparingly to call attention.
- Icons are clean, geometric, and consistent with the 4px grid; the 2, 6, and
  10 spacing exceptions exist partly to align icon artwork to that grid.

### Motion and interaction feel

- Motion principles: functional, natural, consistent, and appealing. Motion
  identifies the next step, informs about change, and celebrates completion.
- Movement follows physical laws such as inertia, gravity, weight, and
  velocity. Larger elements get more time than smaller ones; easing keeps
  motion organic instead of rigid or linear.
- Common transitions are enter and exit, elevation change, top-level
  navigation, and container transform. Choreography animates in hierarchy
  order so the eye follows importance.

### What makes it beautiful, and what breaks it

- Beautiful: quiet neutral surfaces, one brand accent, acrylic only where a
  surface truly floats, consistent shadow direction, and typography doing the
  hierarchy work.
- Broken: acrylic or blur on static content, shadows pointing in several
  directions, large playful radii that belong to another system, brand color
  flooding backgrounds, and motion that entertains instead of guiding focus.

### Beauty review questions

1. Does the screen feel calm enough to stay in flow?
2. Is depth explained by one light source and the shadow ramp?
3. Is each material chosen for its role: solid, acrylic, mica, or smoke?
4. Are radii inside the 2/4/8/12 scale?
5. Is there one unmistakably Microsoft signature moment, not ten?

## Practical application guidance

Derived starting points, to be adjusted by component specifications:

- Page side margin: 16 (size160) on small, 24 (size240) on large, 32–48
  (size320–size480) on x-large and up, or a centered max-width region.
- Card padding: 16 (size160); gap between cards: 12–16 (size120–size160).
- Form field vertical gap: 12–16; label-to-field gap: 4–8.
- Icon-to-label gap: 8 (size80), using 6 or 10 only for optical icon alignment.
- Section gap: 24–40 (size240–size400); major page regions: 40–56.
- Keep every interactive target at least 44 × 44 on web/iOS contexts and
  48 × 48 on Android contexts, even if the visible control is smaller.

## Application domains

This style must work across every medium below; keep the same character in
each, changing only the material.

- **Artistic expression and fine art:** calm focus: acrylic and mica materials, one light source, signature shapes. Signature: Segoe type, radii 2/4/8/12, beak and pill forms.
- **Information display:** 4px spacing ramp, 12-column grid, six size classes. Hierarchy must survive at poster,
  page, and screen sizes without adding foreign decoration.
- **Graphic design:** posters, editorial, packaging, and identity use the
  signature above with era-true type and palette; one motif, repeated
  with discipline, beats many motifs used once.
- **GUI:** translate the signature into surfaces, controls, icons, and
  states. Ornament frames content and never covers it; focus, hover, and
  error states stay visible and accessible.
- **App development:** Fluent components across Windows, web, mobile; connected motion. Implement with the token sketch and motion
  behavior in this file; verify contrast, target sizes, and reduced
  motion in the real build.
- **AI image generation:** prompt recipe: "calm productivity interface, frosted acrylic panels, soft shadows, blue accent, clean grid". Negative prompt:
  "heavy ornament, competing accents, inconsistent spacing". Generate the grammar, not a copy of a specific artwork, logo,
  mascot, or copyrighted sprite.

## Do / Don't

Do:

- Choose spacing from the ramp and name the token in design and code.
- Let proximity, not borders, do most grouping work.
- Give the primary action or key data more surrounding space.
- Reconsider spacing at each breakpoint; test boundary widths.
- Align text to a consistent edge and center icons optically.

Don't:

- Invent spacing values such as 14, 18, or 22 outside the ramp.
- Use identical spacers where they break a repeated pattern's rhythm.
- Fill every region equally; hierarchy needs contrast in space and size.
- Shrink touch targets to fit a dense layout.
- Treat breakpoints as specific devices.

## AI implementation checklist

1. Pick the grid type and column count; define gutters and margins per
   breakpoint as ramp tokens.
2. Assign component, pattern, layout, and responsive spacing separately.
3. Lay out small first, then apply reposition/resize/reflow/show-hide/
   re-architect for wider classes.
4. Check alignment of text edges, icon centers, and repeated rows.
5. Verify touch targets, RTL mirroring, text scaling, and keyboard focus
   visibility.
6. Report tested breakpoint boundaries, not only tested devices.

## Portable CSS token sketch

```css
:root {
  --fluent-size-none: 0px;
  --fluent-size-20: 2px;
  --fluent-size-40: 4px;
  --fluent-size-60: 6px;
  --fluent-size-80: 8px;
  --fluent-size-100: 10px;
  --fluent-size-120: 12px;
  --fluent-size-160: 16px;
  --fluent-size-200: 20px;
  --fluent-size-240: 24px;
  --fluent-size-280: 28px;
  --fluent-size-320: 32px;
  --fluent-size-360: 36px;
  --fluent-size-400: 40px;
  --fluent-size-480: 48px;
  --fluent-size-520: 52px;
  --fluent-size-560: 56px;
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

- **Principles.** Functional, natural, consistent, appealing. Motion
  connects an action to its outcome and follows physical intuition:
  inertia, gravity, weight, velocity. Larger elements and longer distances
  get more time.
- **Duration tokens.** Ultra fast 50ms, faster 100ms, fast 150ms, normal
  200ms, gentle 250ms, slow 300ms, slower 400ms, ultra slow 500ms. Most
  product motion lives at 100-300ms; nothing routine exceeds 500ms.
- **Curve tokens.** Decelerate for entering (max cubic-bezier(0.1, 0.9, 0.2,
  1), mid (0, 0, 0, 1), min (0.33, 0, 0.1, 1)); accelerate for exiting (max
  (0.9, 0.1, 1, 0.2), mid (1, 0, 1, 1), min (0.8, 0, 0.78, 1)); easy-ease
  (0.33, 0, 0.67, 1) and easy-ease max (0.8, 0, 0.2, 1) for movement within
  the screen and container transforms; linear only for constant-rate motion
  such as spinners.
- **Patterns.** Enter/exit, elevation change, top-level quick fade, and
  connected container transform where position, size, and corner radius
  interpolate together. Reveal highlight follows the pointer; acrylic and
  mica stay still while content moves over them.
- **Reduced motion.** Provide a no-motion path: replace movement with a
  short fade or instant change, honoring system animation settings.

## Source notes

Reference basis: the official Fluent 2 layout page. Ramp values,
breakpoint ranges, grid anatomy, and touch-target sizes are official.
"Application guidance" ranges are practical starting points derived from the
ramp and must yield to current component specifications.


## Intellectual property note

Illegal and direct copying of logos, mascots, or copyrighted sprites is
prohibited. This skill describes design grammar, layout, color, type, and
interaction character so an AI can create original work in the style,
including lawful parody and homage. It does not grant rights to any brand's
assets, and it does not forbid lawful, transformative, or licensed use.
When a rights holder's guidelines permit fan work or secondary creation,
follow those guidelines.

## Sources

- <https://fluent2.microsoft.design/layout>
- <https://fluent2.microsoft.design/design-principles>
- <https://fluent2.microsoft.design/material>
- <https://fluent2.microsoft.design/elevation>
- <https://fluent2.microsoft.design/motion>
- <https://fluent2.microsoft.design/typography>
- <https://fluent2.microsoft.design/shapes>
