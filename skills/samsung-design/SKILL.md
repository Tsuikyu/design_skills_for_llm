---
name: samsung-design
description: "Use when designing or reviewing a UI in Samsung One UI. Covers viewing and interaction areas, focus blocks, rich solid color with Samsung blue, One UI Sans typography, rounded cards and icons, and comfortable reachability."
license: CC0-1.0
metadata:
  version: "1.0"
  language: "en"
---

# Samsung One UI — Design Skill

## Purpose

Use this skill to design, implement, or review an interface that should follow
Samsung One UI, the design system across Galaxy phones, tablets, watches,
earbuds, PCs, and TVs. It is a portable summary for any AI assistant or human
designer, based on official Samsung Developer One UI guidance. It is not a copy of Samsung's documentation.

## Core model

One UI aims for joyful and comfortable experiences on any device. Four core
design principles govern decisions:

1. **Focus on the task at hand** — simple, intuitive design helps users focus
   on content.
2. **Interact naturally** — simple, natural actions and motions move users
   through tasks without interruption. The screen is divided into a viewing
   area at the top and an interaction area below.
3. **Be visibly comfortable** — readability and viewing comfort through Dark
   mode, high-contrast options, and variable font sizes and styles.
4. **Make things responsive** — layout adapts to device and screen size;
   interface and interaction elements stay within reach, and content and
   functions are added or removed to enhance usability.

## Layout: viewing area and interaction area

This split is the defining One UI structure, designed for reachability on
large phones.

### Viewing area (top)

- Contains titles and content users simply look at. Avoid touch components
  here.
- Wide margins create open space and a natural connection between the eyes
  and the flow of action through margin contrast with the interaction area.
- Content is recognized at a glance. Center-aligned text gives the top of the
  screen greater visual stability and distinguishes it from the interaction
  area below.
- When an image sits in the viewing area, separate it from the interaction
  area with straight lines. Simple cuts reduce complexity and minimize
  content loss.

### Interaction area (below)

- Actionable components are grouped and placed in logical order, within thumb
  reach. Margins focus attention on grouped content.
- Grid types: list grid, card grid, 2-column grid, and 3-column grid, chosen
  by content and margin size.
- **Focus blocks** group content by category for at-a-glance viewing. Three
  types: card (multiple items inside one card), list (grouped list), and
  image (one singular item).
- Multiple-card variants include image plus text divided, full-bleed image
  under text, title below image, text only for long body copy, and clustered
  images plus text. For text plus controller, place text at top left and the
  on/off controller at bottom right.
- Margins at the screen edges focus attention on focus blocks and are
  optimized per focus-block type. Samsung publishes these as layout images
  rather than a public spacing-token table; do not invent official margin
  tokens.

### Project convention (not official Samsung tokens)

When a design tool needs numbers, a One UI-like starting convention is:

- Screen side margin: 24px, keeping focus blocks inset from the edge.
- Focus-block corner radius: large and soft, about 24-28px for cards,
  smaller for nested elements.
- Gap between focus blocks: 12-16px of background showing through.
- Viewing-area title: large, about 30-34px, center-aligned, with generous
  space above and below before the interaction area begins.
- List rows and controls: tall, comfortable touch heights with clear spacing
  between targets to prevent missed touches.

Label these as conventions in design files and code comments.

## Color system

- One UI relies on **rich, solid colors** for a sleek modern look, with
  brightness and saturation kept in ranges that keep important information
  identifiable and readable.
- App-icon color continues into the app for cohesion. The green of the Phone
  icon appears on its call button, selected tab, and scrollbar, adjusted for
  placement and importance.
- Backgrounds use simple, calm colors that comfort and focus. Focus blocks
  use monotone colors in light and dark mode by default, or full-bleed images
  as the alternative.
- Gradients use detailed patterns or analogous colors for a simple,
  sophisticated scheme. Calm colors cover large areas; bright distinctive
  colors cover small areas for an uplifting impression. Gradients should show
  what to tap next and what deserves attention. Use gradation in focus blocks
  with caution; it can complicate the screen and distract.
- Focus-block color types: type 1 standard monotone for function-driven
  content such as message lists; type 2 light colors from the app scheme for
  toggles; type 3 gradation, used sparingly.

### Samsung blue (official values)

Blue symbolizes trust, hope, and stability, and is central to Samsung
heritage and brand identity. A bright, optimistic blue is adjusted three ways
for light and dark readability:

| Role | Light theme | Dark theme | Use |
| --- | --- | --- | --- |
| Primary dark | #0072de | #3e91ff | Contained button backgrounds, sub text |
| Primary | #0381fe | #0381fe | Floating action buttons, sliders |
| Color control activated | #3e91ff | #3e91ff | Checkboxes, on/off toggles |

- Informative colors keep the same meaning and the same color in light and
  dark mode, so functional components stay easy to recognize: notification,
  accept, and reject must never swap meanings between themes.
- Never convey information by color alone. Provide additional marks, and
  check the UI in grayscale. Small text needs at least 4.5:1 contrast; large
  text at least 3:1.

## Typography and accessibility

- One UI Sans is the Samsung system typeface family across Galaxy and Tizen
  devices, designed for legibility at many sizes. Samsung Sharp Sans appears
  in brand and marketing headlines; product UI stays with the system sans.
- Text is scalable: all text except subtitles and text inside images should
  resize up to 200% without losing content or functionality. Provide enough
  space at large font sizes so text is not cut off.
- Hierarchy comes from size, weight, and negative space tuned to information
  priority. One UI 4 simplified the color system and readjusted font size and
  thickness for a clearer, more cohesive visual experience.
- Touch areas must be large and spaced to prevent missed touches, including
  for users with limited mobility. Provide pop-up labels on touch-and-hold
  for icons without visible text labels.
- Dark mode reduces eye fatigue and glare; high-contrast keyboard and
  variable font styles support comfortable use for anyone.

## Components and iconography

- Buttons are easy to understand and provide immediate action. Use only one
  button style on any given screen. Flat buttons suit low emphasis, toolbars,
  and dialogs; contained buttons use gray for moderate emphasis and color for
  high emphasis.
- App icons use bright, vibrant background colors that project confidence,
  with white symbols producing an intuitive, distinct identity. Backgrounds
  are generally a single solid color; analogous colors may appear in parts of
  the symbol, and gradients use three or fewer analogous colors to preserve
  app identity.
- Rounded corners unify the family: icons, cards, components, menu styles,
  and layouts share rounded geometry across smartphones, tablets, watches,
  and PCs, so changing devices still feels familiar.
- Customization is part of the character. Users can match themes, colors,
  and layouts to their lifestyle; design defaults that look complete before
  customization and survive it afterward.

## Design character and beauty

Samsung beauty is **comfortable generosity**: big titles, open air at the
top, soft rounded cards within thumb reach, and one trustworthy blue telling
you where to press. It feels like a well-made appliance: friendly, clear, and
ready for everyone in the family.

### Visual signature

- The two-zone screen is recognizable instantly: a large center-aligned title
  floating in open space, then rounded focus blocks below on a calm ground.
- Cards are separated by tone and background gaps more than by heavy shadow.
  Light mode is near-white cards on light gray; dark mode is charcoal cards
  on near-black, preserving layout and the same blue.
- Rich solid color in small areas, calm monotone in large areas. App identity
  color flows from icon into interface, so each app feels like itself inside
  one system.
- Rounded everything: squircle app icons, pill toggles, large card radii,
  circular quick-settings controls. Sharp corners read as foreign.

### Color, type, and iconography

- One blue for action, semantic colors for meaning, app color for identity.
  That discipline is the beauty; a second competing action color breaks it.
- Large titles orient by scale. Body text stays regular and readable;
  hierarchy is size and space, not decoration.
- Icons are simple white glyphs on vibrant solid or analogous-gradient
  grounds, confident at home-screen distance and consistent inside apps.

### Motion and interaction feel

- Motion strings simple, natural actions together so tasks flow without
  interruption. Movement should feel like the interface is helping the thumb,
  not performing for the eye.
- Scrolling collapses the large viewing-area title into a compact bar,
  handing space to the interaction area exactly when reach matters.
- Feedback is immediate and comfortable: clear pressed and selected states,
  generous targets, and no precision tapping.

### What makes it beautiful, and what breaks it

- Beautiful: open air above, soft cards below, one blue, large calm type, and
  everything important inside thumb reach.
- Broken: controls stranded at the top, sharp-cornered dense cards, multiple
  action colors, tiny text that cannot scale to 200%, and gradients covering
  large areas until nothing feels calm.

### Beauty review questions

1. Is the top for eyes and the bottom for the thumb?
2. Does one blue mark where to press?
3. Are focus blocks rounded, grouped, and separated by calm background?
4. Does app identity color flow from icon into interface?
5. Does the screen stay comfortable at 200% text and in dark mode?

## Practical application guidance

- Phone apps: title in the viewing area, primary actions and lists in the
  interaction area, focus blocks for grouped settings and content.
- Settings and lists: grouped-list focus blocks, monotone type 1 color,
  toggles at bottom right of their rows or cards.
- Media apps: image focus blocks and full-bleed viewing-area imagery with
  simple straight cuts into the interaction area.
- Tablets, foldables, and PCs: keep the same rounded components and color
  roles; add columns and panes instead of shrinking phone layout.
- Watch and earbuds: glanceable dark surfaces, identity color in main text,
  minimal choices per screen.

## Application domains

This style must work across every medium below; keep the same character in
each, changing only the material.

- **Artistic expression and fine art:** comfortable generosity: viewing area above, interaction area in thumb reach. Signature: focus blocks, Samsung blue, large calm type.
- **Information display:** split layout, card/list/2-3 column grids, 200% text resize. Hierarchy must survive at poster,
  page, and screen sizes without adding foreign decoration.
- **Graphic design:** posters, editorial, packaging, and identity use the
  signature above with era-true type and palette; one motif, repeated
  with discipline, beats many motifs used once.
- **GUI:** translate the signature into surfaces, controls, icons, and
  states. Ornament frames content and never covers it; focus, hover, and
  error states stay visible and accessible.
- **App development:** One UI components, one button style per screen, collapsing headers. Implement with the token sketch and motion
  behavior in this file; verify contrast, target sizes, and reduced
  motion in the real build.
- **AI image generation:** prompt recipe: "smartphone interface, large title area, rounded cards below, blue accent, thumb-reach controls". Negative prompt:
  "controls at top, color-only meaning, cramped cards". Generate the grammar, not a copy of a specific artwork, logo,
  mascot, or copyrighted sprite.

## Do / Don't

Do:

- Split viewing and interaction areas on tall screens.
- Group content into focus blocks with edge margins.
- Use Samsung blue roles for action and activated controls.
- Keep one button style per screen.
- Design dark mode, 200% text, and grayscale checks from the start.

Don't:

- Put primary touch targets in the viewing area.
- Invent official One UI spacing tokens Samsung has not published.
- Use gradation focus blocks as the default.
- Swap informative color meanings between light and dark themes.
- Shrink targets or text to fit more content.

## AI implementation checklist

1. Define the viewing area: title, glanceable content, no touch targets.
2. Define the interaction area: grid type, focus blocks, logical order.
3. Assign color: calm background, monotone focus blocks, app identity color,
   Samsung blue action roles.
4. Set type hierarchy with scalable sizes; test at 200%.
5. Choose one button style; place toggles and controllers for thumb reach.
6. Round cards, icons, and controls consistently across devices.
7. Test dark mode, grayscale, contrast ratios, and large-font layout.
8. Report which margins and radii are conventions, not official tokens.

## Portable CSS token sketch

```css
:root {
  /* Official One UI blue roles */
  --oneui-primary-dark-light: #0072de;
  --oneui-primary-dark-dark: #3e91ff;
  --oneui-primary: #0381fe;
  --oneui-control-activated: #3e91ff;
  /* Project conventions for mockups */
  --oneui-screen-margin: 24px;
  --oneui-card-radius: 26px;
  --oneui-card-gap: 14px;
  --oneui-title-size: 32px;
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

- **Character.** Motion is comfortable and responsive: it confirms touch,
  keeps the viewing area stable, and moves controls within thumb reach
  without startling the eye. Samsung publishes motion guidance
  qualitatively; values here are project conventions.
- **Timing convention.** 100-200ms for press, toggle, and ripple feedback;
  250-350ms for cards, sheets, and focus-block expansion; 400-500ms for
  full-screen and app-open transitions. Exits are shorter than entrances.
- **Easing convention.** Smooth ease-out cubic-bezier(0.2, 0, 0, 1) for
  entering, ease-in for exiting, with a gentle overshoot only on playful
  confirmations. No harsh linear movement except progress.
- **Patterns.** Bottom sheets rise from the interaction area and can be
  dragged with the finger, collapsing headers shrink the viewing title as
  content scrolls, cards expand from their grid cell, the app icon morphs
  into the opening app, and One UI's signature is spatial: things move
  toward the thumb, not away from it.
- **Reduced motion.** Honor system remove-animations settings: replace
  slides and morphs with fades, keep haptic confirmation.

## Source notes

Reference basis: official Samsung Developer One UI guidance and
Samsung Newsroom design stories. Principles, layout zones, focus blocks, blue
values, icon color rules, and accessibility requirements are official.
Margin and radius numbers are labelled project conventions because Samsung
publishes them as layout images rather than a public token table.


## Intellectual property note

Illegal and direct copying of logos, mascots, or copyrighted sprites is
prohibited. This skill describes design grammar, layout, color, type, and
interaction character so an AI can create original work in the style,
including lawful parody and homage. It does not grant rights to any brand's
assets, and it does not forbid lawful, transformative, or licensed use.
When a rights holder's guidelines permit fan work or secondary creation,
follow those guidelines.

## Sources

- <https://developer.samsung.com/one-ui/index.html>
- <https://developer.samsung.com/one-ui/layout/basic.html>
- <https://developer.samsung.com/one-ui/color/system.html>
- <https://developer.samsung.com/one-ui/iconography/color.html>
- <https://developer.samsung.com/one-ui/comp/button.html>
- <https://developer.samsung.com/one-ui/accessibility/color-contrast.html>
- <https://developer.samsung.com/one-ui/accessibility/layout-and-typo.html>
- <https://news.samsung.com/global/design-story-behind-the-design-of-one-ui-4>
