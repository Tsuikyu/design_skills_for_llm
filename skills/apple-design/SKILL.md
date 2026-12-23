---
name: apple-design
description: "Use when designing or reviewing a UI for Apple platforms under the Human Interface Guidelines. Covers layout adaptability, safe areas, layout guides and margins, size classes, grouping, Dynamic Type, and official control-size values."
license: CC0-1.0
metadata:
  version: "1.0"
  language: "en"
---

# Apple Human Interface Guidelines — Design Skill

## Purpose

Use this skill to design, implement, or review an interface for Apple platforms
(iOS, iPadOS, macOS, watchOS, tvOS, visionOS) that should follow Apple's Human
Interface Guidelines (HIG) for layout. It is a portable summary for any AI
assistant or human designer, based on the official HIG Layout and Accessibility
pages. It is not a copy of Apple's documentation.

Important difference from token-based systems: Apple does **not** publish a
universal spacing-token scale or a single general margin value for iOS/iPadOS
in the HIG Layout page. Apple instead provides system safe areas, layout
margins, and layout guides, and expects layouts to respect them. Any fixed
spacing scale in an Apple-style design is a project convention and must be
labelled as such, not presented as an Apple token system.

## Core principles

- Make the layout adapt consistently across display sizes, orientations, and
  multitasking configurations, and make its structure understandable
  immediately when it opens.
- Order content by importance. Place the most important items near the top and
  toward the leading side in the reading direction.
- Prefer standard system components so right-to-left languages, Dynamic Type,
  and platform behaviors adapt automatically.
- Align elements so the interface scans easily and related elements read as
  related. Use indentation to show subordination.
- Group related items with whitespace, container shapes, or separators, and
  separate unrelated items clearly.
- When information is dense, limit the initial display with progressive
  disclosure, menus, nested views, or scrollable sections.
- Visually distinguish controls from content so interactive elements are
  recognizable without experimentation.

## Safe areas, margins, and layout guides

- A **layout guide** is a rectangular region used for placement, alignment, and
  spacing. System-defined guides apply standard margins and can limit text
  width for readability.
- The **safe area** is the part of the window not covered by hardware features
  or system interface such as the status bar, toolbars, tab bar, or Dynamic
  Island. Keep content and controls inside it so nothing important is hidden.
- Backgrounds and decorative artwork may extend beyond the safe area;
  interactive foreground content should not.
- Respect system-defined safe areas, margins, and guides instead of hard-coding
  insets for a specific device. Safe-area insets can be asymmetric; handle each
  side independently.
- The HIG Layout page does not state a universal iOS/iPadOS margin, safe-area
  inset, or maximum readable-content width in points. Do not invent one and
  attribute it to Apple.
- macOS qualitative rules from the Layout page: do not place controls or
  important information at the very bottom of the window, and do not display
  content behind a camera housing at the top edge.

### Project convention (not an Apple token system)

When a design tool or cross-platform codebase needs numbers before system
margins are available, a common convention is:

- Spacing steps: 4, 8, 12, 16, 20, 24, 32, 40, 48pt.
- Screen side margin starting point: 16pt on compact-width iPhone, 20pt on
  larger widths, then replace with the actual system layout margins in code.
- Card internal padding: 16pt; gap between cards: 12–16pt.
- Long-form text: constrain line length for readability and let the readable
  content guide widen with Dynamic Type.

Label these as conventions in design files and code comments. In SwiftUI and
UIKit, prefer system padding, layout margins, safe-area insets, and the
readable content guide over fixed values.

## Adaptability

Design for change in all of these dimensions:

- Screen size, orientation, and aspect ratio.
- Window size, including resizable iPad and Mac windows, Split View, and other
  multitasking configurations.
- System elements such as Dynamic Island, status bar, toolbars, and tab bars.
- External displays and Display Zoom.
- Text size, including large Dynamic Type sizes.
- Locale: reading direction, formats, and text length. Some languages need far
  more horizontal space than English; others need less.

Rules:

- Rotation, resizing, or moving to another device should keep the experience
  familiar. The same feature should not change identity because space changed.
- With Dynamic Type, avoid truncation and overlap: stack horizontal arrangements
  vertically, increase row height, and allow multiple lines.
- Preview and test maximum and minimum layouts, different size classes,
  localization, and text sizes — not only the default size on one device.

## Size classes

- On iOS and iPadOS, available space is described by horizontal and vertical
  size classes, each **compact** or **regular**.
- Base layout decisions on size class, not on device type or orientation.
- Consider every size-class combination the app can encounter, including
  multitasking panes that are narrower than the full screen.
- Keep functionality constant across size classes; change how much is shown.
  For example, a tab bar may become a sidebar in a regular-width layout, and
  features hidden in overflow may be shown directly when space allows.

## Control sizes and spacing (official values)

From the HIG Accessibility page, control size default / minimum:

| Platform | Default | Minimum |
| --- | ---: | ---: |
| iOS / iPadOS | 44 × 44pt | 28 × 28pt |
| macOS | 28 × 28pt | 20 × 20pt |
| tvOS | 66 × 66pt | 56 × 56pt |
| visionOS | 60 × 60pt | 28 × 28pt |
| watchOS | 44 × 44pt | 28 × 28pt |

- Design to the **default** size. The minimum is a floor for exceptional cases,
  not a target for dense layouts. In particular, 44 × 44pt on iOS is the
  default; 28 × 28pt is the stated minimum.
- Spacing around controls matters as much as size. Padding of about **12pt**
  around bezeled elements and about **24pt** around the visible edges of
  borderless elements works well, per the Accessibility page.
- A small visible glyph may sit inside a larger hit area. Expand the hit area
  rather than enlarging the artwork when space is tight.

## Platform-specific layout values (official)

- **tvOS:** place primary content at least **60pt** from the top and bottom
  edges and **80pt** from the left and right edges. The HIG provides a grid
  table from 2 to 9 columns; examples checked: 2 columns at 860pt content
  width, 3 columns at 560pt, 4 columns at 410pt, each with 40pt horizontal
  spacing and 100pt minimum vertical spacing.
- **visionOS:** give controls generous surrounding space; for example, keep
  button centers at least **60pt** apart.
- **watchOS:** do not place more than 2–3 controls side by side. As a general
  rule, at most 3 glyph buttons or 2 text buttons in one row.

## Design character and beauty

Apple beauty is **restraint with precision**: the interface recedes, content
leads, and every radius, symbol weight, and motion curve feels machined to fit
the hardware. The classic HIG themes still explain the look: clarity (legible
type, precise icons, obvious function), deference (the UI does not compete
with content), and depth (layers and motion communicate hierarchy).

### Visual signature

- Two layers: a **content layer** where brand and imagery may be expressive,
  and a **UI layer** of familiar standard controls floating above it. Since
  the Liquid Glass update (WWDC25), bars, toolbars, and sidebars sit on a
  translucent glass material that bends and refracts light, adapts to the
  content beneath, and lifts navigation into a distinct functional layer.
- Use Liquid Glass for the most important controls and navigation only. Glass
  everywhere destroys hierarchy and legibility. The regular variant adapts for
  legibility; the clear variant is permanently transparent and needs a dimming
  layer plus rich underlying content.
- **Concentricity** is the quiet geometry: corner radii and margins align
  around a shared center so nested shapes, windows, and the device bezel share
  one rhythm. Fixed-radius, capsule, and concentric shapes are chosen by
  relationship to the container, not by taste per component.
- Materials and vibrancy: translucent surfaces blur and tint what is behind
  them; foreground text and symbols stay bright and legible in light, dark,
  tinted, clear, and increased-contrast appearances.

### Color, type, and iconography

- Color is semantic and sparing in controls and navigation, so content can
  infuse the glass and shine through. Move brand-color moments into the
  content area and give color a purpose: action, status, or feedback.
- System colors are tuned across light, dark, and increased contrast to keep
  hue differentiation while retaining an optimistic character. Prefer semantic
  system colors over fixed hex values.
- Typography is the San Francisco family with Dynamic Type text styles.
  Recent system typography is bolder and left-aligned in key moments such as
  alerts and onboarding. Custom fonts are allowed for brand expression but
  must support Dynamic Type and stay readable at a glance.
- SF Symbols match the system font in weight and scale. Rendering modes are
  monochrome, hierarchical (one color, layered opacity), palette, and
  multicolor. Bars and menus increasingly rely on symbols; use a symbol once
  to introduce a related group and let text do the rest.

### Motion and interaction feel

- Motion is fluid, physical, and interruptible. Glass elements materialize,
  flex, and energize with light in response to touch; highlights and shadows
  react to geometry and sometimes device motion.
- Transitions preserve spatial continuity: elements grow from where they were
  tapped and return to the same place. Nothing teleports without a reason.
- Feedback is immediate and subtle: highlight on touch, haptics where the
  platform supports them, and no decorative animation competing with content.

### What makes it beautiful, and what breaks it

- Beautiful: generous whitespace, one clear focal point, concentric shapes,
  symbols matched to type weight, color used as a signal, and standard
  controls behaving exactly as users expect.
- Broken: glass on every card, rainbow gradients as a substitute for
  hierarchy, custom controls that ignore platform conventions, tiny light-gray
  text, and brand expression smeared across the UI layer instead of living in
  the content.

### Beauty review questions

1. If all decoration were removed, would hierarchy still be obvious?
2. Is glass limited to navigation and key controls?
3. Do nested corners look concentric with their containers and the device?
4. Do symbols match adjacent type weight and scale?
5. Does brand expression live in content while controls stay familiar?

## Practical application guidance

- Start from the content hierarchy, then choose platform patterns: tab bar
  in compact width, sidebar in regular width, sheets for focused tasks,
  popovers where a pointer or large canvas exists.
- Lay out with safe areas and layout margins first, spacing conventions
  second. Test at the largest Dynamic Type size, in RTL, rotated, and in
  split view before calling a screen done.
- Use system components and SF Symbols before custom controls; customize
  color and material, not behavior.
- Keep Liquid Glass on navigation and controls, content on the layer
  beneath, and verify legibility over bright and busy backgrounds.

## Application domains

This style must work across every medium below; keep the same character in
each, changing only the material.

- **Artistic expression and fine art:** restraint with precision: clarity, deference, depth, concentric corners, semantic color. Signature: SF Symbols matched to type, Liquid Glass only on navigation.
- **Information display:** safe areas, size classes, Dynamic Type, 44pt targets. Hierarchy must survive at poster,
  page, and screen sizes without adding foreign decoration.
- **Graphic design:** posters, editorial, packaging, and identity use the
  signature above with era-true type and palette; one motif, repeated
  with discipline, beats many motifs used once.
- **GUI:** translate the signature into surfaces, controls, icons, and
  states. Ornament frames content and never covers it; focus, hover, and
  error states stay visible and accessible.
- **App development:** SwiftUI/UIKit native components, adaptivity over fixed pixels. Implement with the token sketch and motion
  behavior in this file; verify contrast, target sizes, and reduced
  motion in the real build.
- **AI image generation:** prompt recipe: "clean minimal product scene, soft depth, frosted glass controls, generous white space, precise alignment". Negative prompt:
  "clutter, decorative gradients, fake chrome, tiny text". Generate the grammar, not a copy of a specific artwork, logo,
  mascot, or copyrighted sprite.

## Do / Don't

Do:

- Respect safe areas, system margins, and layout guides on every device and
  window size.
- Decide layout by size class and available space, not device name.
- Put important content top-leading; group with alignment and whitespace.
- Design Dynamic Type, localization, and RTL states from the start.
- Keep controls at default sizes with generous surrounding padding.

Don't:

- Hard-code margins or bar heights for one device model.
- Place interactive content under Dynamic Island, the status bar, a tab bar,
  or a camera housing.
- Present a project spacing scale as an official Apple token system.
- Shrink controls to the minimum size to fit more on screen.
- Truncate or overlap text at large Dynamic Type sizes instead of reflowing.

## AI implementation checklist

1. Identify platforms, size classes, and multitasking configurations.
2. Lay out inside the safe area using system margins and guides; let only
   backgrounds bleed to the edges.
3. Order by importance, top and leading first; group related items and indent
   subordinate items.
4. Define behavior for compact and regular widths: what becomes a sidebar,
   what leaves overflow, what stacks.
5. Apply official control sizes and control padding; expand hit areas where
   glyphs are small.
6. Test rotation, window resize, Split View, largest Dynamic Type, longest
   localization, RTL, Display Zoom, and external display where relevant.
7. Report which configurations were actually tested, and label any fixed
   spacing values as project conventions.

## Portable CSS token sketch

```css
:root {
  /* Convention for mockups and cross-platform code.
     Replace with system margins and safe-area insets on Apple platforms. */
  --apple-space-1: 4px;
  --apple-space-2: 8px;
  --apple-space-3: 12px;
  --apple-space-4: 16px;
  --apple-space-5: 20px;
  --apple-space-6: 24px;
  --apple-space-8: 32px;
  --apple-space-10: 40px;
  --apple-space-12: 48px;
  --apple-touch-target-default: 44px;
  --apple-control-padding-bezeled: 12px;
  --apple-control-padding-borderless: 24px;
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

- **Springs, not fixed tweens.** Apple motion is physics-based and
  interruptible: gestures drive animations directly, velocity carries over
  when direction reverses, and nothing waits for an animation to finish
  before accepting input. In code, prefer spring parameters (response and
  damping) over duration-and-curve pairs; a common convention is response
  0.3-0.5s with damping near 0.8-1.0 for UI, lower damping only for playful
  moments.
- **Continuity of place.** Sheets rise from the bottom edge, navigation
  pushes from the trailing side, zoom transitions grow from the tapped
  thumbnail, and Liquid Glass controls morph and refract as they move.
  The user should always know where a surface came from and where it goes.
- **Direct manipulation.** Scrolling, dragging, and pinching track the
  finger 1:1 with rubber-band resistance past the edge and momentum on
  release. Press states respond instantly; highlight is immediate, action
  fires on release.
- **Subtle by default.** Fades and small translations for routine change;
  large motion reserved for navigation and spatial context. Symbol
  animations (bounce, pulse, variable color) are accents, not decoration.
- **Reduce Motion.** Honor the system setting: replace large translations,
  parallax, and zooming with crossfades, and remove auto-playing motion.

## Source notes

Reference basis: the official HIG Layout and Accessibility pages.
Control sizes, control padding, and tvOS/visionOS/watchOS values are official.
The Layout page states no universal iOS/iPadOS margin, safe-area inset, or
readable-width value; the spacing steps in this skill are labelled project
conventions for that reason.


## Intellectual property note

Illegal and direct copying of logos, mascots, or copyrighted sprites is
prohibited. This skill describes design grammar, layout, color, type, and
interaction character so an AI can create original work in the style,
including lawful parody and homage. It does not grant rights to any brand's
assets, and it does not forbid lawful, transformative, or licensed use.
When a rights holder's guidelines permit fan work or secondary creation,
follow those guidelines.

## Sources

- <https://developer.apple.com/design/human-interface-guidelines/layout>
- <https://developer.apple.com/design/human-interface-guidelines/accessibility>
- <https://developer.apple.com/documentation/technologyoverviews/liquid-glass>
- <https://developer.apple.com/design/human-interface-guidelines/sf-symbols>
