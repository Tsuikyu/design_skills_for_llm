---
name: atlassian-design
description: "Use when designing or reviewing a UI in the Atlassian Design System. Covers the 8px base unit, space tokens from space.0 to space.1000, negative spacing, and layout principles of similarity, proximity, hierarchy, rhythm, and optical adjustment."
license: CC0-1.0
metadata:
  version: "1.0"
  language: "en"
---

# Atlassian Design — Design Skill

## Purpose

Use this skill to design, implement, or review an interface that should follow
Atlassian Design System spacing and layout guidance, as used across products
such as Jira, Confluence, and Trello. It is a portable summary for any AI
assistant or human designer, based on the official Atlassian spacing foundation. It is not a copy of Atlassian's documentation.

## Core model

- Consistent, intentional spacing creates a harmonious experience and lays the
  foundation for responsive design and customizable UI density.
- A layout is components plus the space between them. Correct spacing lets
  people scan and digest a page quickly because relationships are visible.
- Users expect semantic grouping. Similar spacing around similar items signals
  that they belong together, as in a list or table.
- Distance creates meaning: close elements are assumed related; distant
  elements are assumed separate. Put items from the same flow or action closer
  together.
- Hierarchy is ranking by size and whitespace. Larger elements and elements
  with more surrounding whitespace read as more important.
- Alternating elements and whitespace create visual rhythm. Repeated spacing,
  as in tables and lists, makes scanning predictable; deliberate variation
  creates points of attention and contrast.
- Optical adjustment is allowed and expected: visual weight may require minor
  spacing changes from the standard pattern to achieve balance. Adjust with
  scale units and visual judgment, not arbitrary values.

## Spacing system

### Rules

- Base unit: **8px**, expressed as token **space.100**.
- Every space token is a multiple of the base unit. The numeric suffix is the
  percentage of the base unit: space.200 = 200% of 8px = 16px.
- Use space tokens instead of raw pixel or rem values when adding space
  between components or objects.
- The scale is a limited set, from 0px to 80px. Staying inside the set is what
  produces consistency across apps and layouts.

### Space tokens

| Token | Multiplier | rem | px |
| --- | ---: | ---: | ---: |
| space.0 | 0× | 0 | 0 |
| space.025 | 0.25× | 0.125 | 2 |
| space.050 | 0.5× | 0.25 | 4 |
| space.075 | 0.75× | 0.375 | 6 |
| space.100 | 1× | 0.5 | 8 |
| space.150 | 1.5× | 0.75 | 12 |
| space.200 | 2× | 1 | 16 |
| space.250 | 2.5× | 1.25 | 20 |
| space.300 | 3× | 1.5 | 24 |
| space.400 | 4× | 2 | 32 |
| space.500 | 5× | 2.5 | 40 |
| space.600 | 6× | 3 | 48 |
| space.800 | 8× | 4 | 64 |
| space.1000 | 10× | 5 | 80 |

Note the rem values assume a 16px root font size: space.100 = 0.5rem = 8px.

### Negative spacing

- Negative tokens run from **space.negative.025 (-2px)** to
  **space.negative.400 (-32px)** and are available in code.
- Use them sparingly, for breaking out of a container's padding or overlapping
  elements.
- Before using a negative token, check whether the **Bleed** primitive fits;
  it exists specifically to handle negative whitespace.

## Choosing a token by range

### Small: space.0 to space.100 (0–8px)

For small and compact UI:

- Gap between small icons and text.
- Container padding of small components: badges, icon buttons, table cells.
- Gap between repeating elements, such as button groups.
- Padding within input components.
- Vertical spacing inside a card between title, description, and actions when
  density is high.
- Gap between a trigger and its elevated element, such as a dropdown button
  and its menu.

### Medium: space.150 to space.300 (12–24px)

For larger, less dense UI:

- Container padding of larger components, such as buttons.
- Space between an avatar or large icon and its content, such as in section
  messages.
- Vertical spacing between elements in cards at comfortable density.
- Spacing between items in less densely packed or larger components.

### Large: space.400 to space.1000 (32–80px)

For the largest UI pieces and layout elements:

- Space between page regions, such as page top to header.
- Alignment space inside larger content blocks.
- Section separation and page-level breathing room.

## Layout principles in practice

1. **Similarity** — group similar items with similar spacing. A list whose rows
   alternate gaps randomly stops reading as one collection.
2. **Proximity** — related objects closer, unrelated objects farther. A label
   belongs near its field; the next field group sits farther away.
3. **Hierarchy** — rank with scale and whitespace together. Do not give every
   element the same visual importance.
4. **Rhythm** — repeat spacing patterns for predictable scanning; vary them
   deliberately to create contrast and focal points.
5. **Optical adjustment** — correct imbalances caused by visual weight with
   small scale-unit changes. Perfect token math can still look unbalanced.

## Design character and beauty

Atlassian beauty is **friendly teamwork at scale**: bold, optimistic, and
practical with a wink. The system serves teams doing dense collaborative work,
so the aesthetic balances saturated brand energy against neutral, scannable
product surfaces. Delight is allowed, but it must survive contact with a
10,000-issue backlog.

### Visual signature

- Neutral surfaces carry most backgrounds, text, and shapes. Saturated color
  infuses meaning, highlights UI, or links similarly colored elements.
- Design tokens are the single source of truth for color, typography, spacing,
  elevation, border, and radius. A screen that cannot be described in tokens
  is not yet an Atlassian screen.
- Elevation is layered surfaces plus restrained shadow: surface for the page,
  raised for movable cards such as Kanban cards, overlay for modals, dialogs,
  dropdowns, and floating toolbars. Radius tokens standardize corner
  roundness; corners are friendly but not pill-shaped by default.
- Bold geometric brand shapes exist in marketing, but inside apps they are
  softened: angular brand qualities are combined with the rounded features of
  Atlassian Sans so expression does not overpower the UI.

### Color, type, and iconography

- Color is chosen by role, not by shade: neutral for default text and
  secondary UI, brand for primary actions, information, success, warning, and
  danger for meaning, accent colors only when interchangeable decoration is
  intended, and inverse tokens on bold backgrounds.
- Emphasis ranges from subtlest to boldest. Bolder color means more contrast
  and more attention; spend boldness on the primary action and true status.
  Interaction states use hovered, pressed, selected, focused, and disabled
  tokens rather than invented shades. Contrast follows WCAG AA.
- Typography uses Atlassian Sans for product UI and Atlassian Mono for code,
  consistent across browsers. Principles: optimize for readability, create
  visual harmony, and contextualize for different users. Heading, body, and
  code styles carry optimized spacing and use rem units so text scales with
  user settings.
- Icons are 16 by 16px by default, drawn with a 1.5px stroke, rounded corners
  and curves paired with sharp interior corners and square line caps. That
  mix of round and square terminals is the recognizable Atlassian detail.
  Small icons are 12 by 12px. Larger decorative moments use icon tiles with
  accessible color pairings.

### Motion, voice, and interaction feel

- Voice is bold, optimistic, and practical with a wink. Content informs to
  build trust, empowers action, encourages progress, and delights with
  unexpectedly pleasing experiences, while error states stay direct and
  helpful. The wink is used with discernment inside product UI.
- Illustrations convey complex ideas simply, especially in empty states and
  onboarding, without turning work surfaces into posters.
- Interaction feedback is tokenized and consistent: hover, press, selection,
  and focus look the same across Jira, Confluence, and Trello, which is itself
  a form of beauty for people who live in these tools all day.

### What makes it beautiful, and what breaks it

- Beautiful: calm neutral boards, one bold blue primary action, semantic
  status colors, Atlassian Sans hierarchy, and icons whose rounded-square
  detail matches the type.
- Broken: accent colors carrying meaning they do not have, every card at
  overlay elevation, marketing geometry shouting inside a dense app, playful
  copy in an error or destructive flow, and hard-coded colors outside tokens.

### Beauty review questions

1. Is every color a role token with the right emphasis?
2. Does boldness point at the primary action and true status only?
3. Do icons show the rounded-corner, square-terminal detail at 16px?
4. Is the wink present in success and empty states, absent in errors?
5. Would this screen feel at home beside Jira and Confluence?

## Practical application guidance

Derived starting points from the token ranges:

- Page content padding: space.300 (24px) on desktop product screens;
  space.200 (16px) on narrow screens.
- Card padding: space.200 (16px); card title-to-body gap: space.100 (8px);
  body-to-actions gap: space.150 (12px).
- Button-group gap: space.100 (8px); icon-to-label gap: space.050–space.100
  (4–8px).
- Form field separation: space.200 (16px) between fields, space.300 (24px)
  between field groups; label-to-input gap: space.050 (4px).
- Table cell padding: space.100 (8px) vertical rhythm with space.150–space.200
  (12–16px) horizontal padding, adjusted for density.
- Section separation: space.400 (32px) minimum, space.600 (48px) for major
  page sections.
- Dense productivity surfaces may shift one step down the scale; comfortable
  or marketing surfaces may shift one step up. Shift the system, not single
  elements at random.

## Application domains

This style must work across every medium below; keep the same character in
each, changing only the material.

- **Artistic expression and fine art:** friendly teamwork at scale: bold, optimistic, practical with a wink. Signature: saturated semantic color, 16px icons with 1.5px stroke.
- **Information display:** 8px base unit space tokens, proximity and hierarchy. Hierarchy must survive at poster,
  page, and screen sizes without adding foreign decoration.
- **Graphic design:** posters, editorial, packaging, and identity use the
  signature above with era-true type and palette; one motif, repeated
  with discipline, beats many motifs used once.
- **GUI:** translate the signature into surfaces, controls, icons, and
  states. Ornament frames content and never covers it; focus, hover, and
  error states stay visible and accessible.
- **App development:** Atlassian components, tokenized color/elevation/radius. Implement with the token sketch and motion
  behavior in this file; verify contrast, target sizes, and reduced
  motion in the real build.
- **AI image generation:** prompt recipe: "friendly team software, rounded cards, bold blue, clear status colors, simple illustration". Negative prompt:
  "sterile grey, tiny icons, delight in error states". Generate the grammar, not a copy of a specific artwork, logo,
  mascot, or copyrighted sprite.

## Do / Don't

Do:

- Name the space token for every padding, margin, and gap.
- Keep similar items similarly spaced and related items close.
- Use whitespace to rank importance before adding borders or color.
- Make optical adjustments in scale units and document them.
- Prefer the Bleed primitive over negative tokens for negative whitespace.

Don't:

- Use raw values such as 10px, 14px, or 18px outside the scale.
- Space unrelated groups as tightly as related items.
- Give every element equal whitespace and expect hierarchy to survive.
- Reach for negative spacing to fix a layout that should be restructured.
- Change one element's spacing for density while leaving its siblings behind.

## AI implementation checklist

1. Define token variables for the full space scale before styling components.
2. Assign each gap to the small, medium, or large range by component density.
3. Check similarity: repeated items must share spacing.
4. Check proximity: labels, actions, and their objects must read as units.
5. Check hierarchy: primary content should have more space and scale.
6. Apply optical adjustments only in scale units; note any deviation.
7. Test narrow widths, text scaling, RTL, and dense versus comfortable
   density settings.
8. Report any place a raw value or negative token was unavoidable, and why.

## Portable CSS token sketch

```css
:root {
  --ads-space-0: 0px;
  --ads-space-025: 2px;
  --ads-space-050: 4px;
  --ads-space-075: 6px;
  --ads-space-100: 8px;
  --ads-space-150: 12px;
  --ads-space-200: 16px;
  --ads-space-250: 20px;
  --ads-space-300: 24px;
  --ads-space-400: 32px;
  --ads-space-500: 40px;
  --ads-space-600: 48px;
  --ads-space-800: 64px;
  --ads-space-1000: 80px;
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

- **Character.** Motion is friendly and purposeful: it explains where
  things came from, confirms actions, and adds small delight without
  slowing dense teamwork down. Error states stay direct, with no playful
  motion.
- **Timing convention.** Atlassian publishes motion guidance qualitatively;
  as a project convention use 100-150ms for hover and press feedback,
  200-250ms for menus, popovers, and inline expansion, 300-400ms for
  modals, drawers, and page-level change. Exits run faster than entrances.
- **Easing convention.** Ease-out cubic-bezier(0.2, 0, 0, 1) entering,
  ease-in (0.4, 0, 1, 1) exiting, ease-in-out (0.4, 0, 0.2, 1) moving
  within the screen. A slight overshoot is reserved for success moments
  such as a completed task check.
- **Patterns.** Popovers scale and fade from their trigger, modals fade
  with a small rise, drawers slide from their edge, drag-and-drop lifts the
  card with elevation while siblings part to show the drop slot, and list
  reordering animates neighbors rather than teleporting them.
- **Reduced motion.** Replace slides and scales with fades; keep drag
  feedback through elevation and outline instead of movement.

## Source notes

Reference basis: the official Atlassian spacing foundation. Token
values, ranges, negative tokens, and layout principles are official.
"Practical application guidance" values are starting points derived from the
ranges and must yield to current Atlassian component specifications.


## Intellectual property note

Illegal and direct copying of logos, mascots, or copyrighted sprites is
prohibited. This skill describes design grammar, layout, color, type, and
interaction character so an AI can create original work in the style,
including lawful parody and homage. It does not grant rights to any brand's
assets, and it does not forbid lawful, transformative, or licensed use.
When a rights holder's guidelines permit fan work or secondary creation,
follow those guidelines.

## Sources

- <https://atlassian.design/foundations/spacing>
- <https://atlassian.design/foundations/color>
- <https://atlassian.design/foundations/typography>
- <https://atlassian.design/foundations/iconography>
- <https://atlassian.design/brand/>
