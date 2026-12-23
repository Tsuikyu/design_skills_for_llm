---
name: 1990s-old-computer-and-game-console-design
description: "RETRO DESIGN. Use only when designing or reviewing a UI in 1990s old computer and game console style. Covers Windows 95 bevels and teal desktops against flashy 3D cyberpunk-decadent PlayStation and Sega Saturn console menus, memory-card save screens, chrome type, and CRT character."
license: CC0-1.0
metadata:
  version: "1.0"
  language: "en"
---

# 1990s Old Computer and Game Console — Design Skill

## Retro designation — read first

This is a **retro design** skill: a reconstruction of a past era's interface
character, kept for intentional period work, nostalgia, homage, games, and
art direction. It is **not** a modern design system and must not be blended
into modern design by default.

- Do not mix this era style with modern systems (Apple HIG and Liquid Glass,
  Material 3, Fluent 2, Carbon, Atlassian, Ant Design, Sony, Samsung One UI)
  unless the user explicitly asks for a hybrid or fusion.
- Do not modernize it silently: no contemporary radii, shadows, blur,
  typography, or component patterns from modern systems unless requested as
  an accessibility retrofit, and label any such retrofit clearly.
- When the user asks for modern, current, or present-day design, do not use
  this skill. Use the corresponding modern brand skill in this set instead.
- When the user asks for this era by name, commit to the period character
  fully, including its excesses and constraints.

## Purpose

Use this skill to design, implement, or review an interface in the style of
1990s personal computers and game consoles: Windows 95/98, Mac OS 8/9
Platinum, and the 16-bit to early 3D console generations. It is a portable
summary for any AI assistant or human designer. This is an era style built
from hardware constraints, not one official design system. Values marked
official are documented system colors of the period; other numbers are
labelled conventions reconstructed from period interfaces.

## Core model

- **Every control is a physical object.** Depth comes from bevels, not
  shadows. Raised means clickable; sunken means pressed, active, or ready
  for input. A billion users learned this grammar without a tutorial.
- **Constraint is the aesthetic.** Sixteen-color palettes, 640x480 screens,
  bitmap fonts, tiny memory, and CRT displays forced chunky shapes, limited
  color, and absolute clarity about state.
- **The desktop is a place.** Icons sit on a teal field, windows stack like
  paper, a taskbar holds the running world, and the Start button is a door.
- **Consoles are ceremonies.** Boot logos, memory-card checks, save screens,
  and chunky menu type turn starting a game into a ritual. Interfaces are
  operated by controller, read from across the room, and drawn in pixels.
- **Two opposite temperaments share one decade.** The old computer GUI is
  inorganic and office-gray: bevels, rationed color, instant state flips.
  The 1990s game console is its decadent twin: flashy, three-dimensional,
  cyberpunk, and theatrical. PlayStation and Sega Saturn menus glow purple
  and chrome in dark rooms. Never average the two into one beige retro style;
  choose the temperament and commit.

## Old computer: Windows 95/98 and Mac Platinum

### The bevel system

- One thin bevel creates all depth: light on the top and left edges, dark on
  the bottom and right. Raised controls use white outer highlight, light gray
  inner highlight, dark gray inner shadow, and black outer shadow. Sunken
  fields and pressed buttons invert the four edges.
- Pressing a button flips its bevel inward in a single frame and moves the
  label 1px down and right. Nothing is blurred, rounded, or animated.
- Focus is a 1px dotted black rectangle inside the control. Disabled text is
  gray with a white offset shadow, embossed into the surface.
- Corners are square, 0px radius, except radio buttons and check marks.
  Chunky scrollbars have beveled arrow buttons and a draggable thumb on a
  dithered track.

### Documented system colors (Windows 95/98)

| Role | Value | Use |
| --- | --- | --- |
| Desktop teal | #008080 | Default desktop field behind windows |
| Button face | #c0c0c0 | Windows, buttons, panels, dialogs, taskbar |
| Button highlight | #ffffff | Top-left outer edge of raised elements |
| Light shadow | #dfdfdf | Inner light edge |
| Button shadow | #808080 | Inner dark edge, disabled text |
| Dark shadow | #000000 | Bottom-right outer edge |
| Title navy | #000080 | Active title bar, selection background |
| Window background | #ffffff | Documents, lists, input fields |
| Window text | #000000 | Body copy |

- Chrome is gray with black text; strong color is rationed. Navy marks the
  active title and selection, teal sits behind everything, and icons carry
  the small bright accents. Windows 98 added a navy-to-blue title gradient.
- Mac OS 8/9 Platinum is the parallel dialect: light gray surfaces, beveled
  controls, striped title bars with collapse and close boxes, Chicago and
  Charcoal type, and the smiling Finder face. Same bevel grammar, softer
  accent.

### Typography and icons

- Bitmap system type designed sharp at low resolution: MS Sans Serif and
  Tahoma on Windows, Chicago and Charcoal on Mac. Small sizes, bold title
  bars, no letterspacing tricks.
- Pixel icons at 16x16 and 32x32, drawn on the pixel grid with limited
  palette and hard edges. Selected icons invert or tint navy with the label.
- Text labels under desktop icons, white on teal, inverting to navy when
  selected. Alignment to an invisible icon grid.

### Layout

- Free-floating windows with 3px frames over the desktop; no page grid.
- Taskbar fixed at the bottom: raised Start button at left, window buttons
  in the middle, sunken clock tray at right.
- Dialogs are dense and honest: group boxes with etched borders, tabs with
  raised top edges, status bars split into sunken panes.
- Menus drop from a menu bar, highlight navy, and show accelerator keys and
  check marks. Right-click context menus everywhere.

## Game consoles: 16-bit to early 3D

### Menu and save-screen grammar

- Title screens: big logo, PRESS START blinking, copyright line at the
  bottom, one hero image or animated backdrop. The blink is the call to
  action.
- Menus are vertical lists with a cursor: a hand, arrow, or bouncing icon
  moves in discrete steps with a blip. Selected text may flash, invert, or
  change color. No hover states; focus is always visible and singular.
- Save and memory-card screens are sacred UI: slot grids, file icons drawn
  as tiny pixel pictures, play time, date, and character level. Warnings
  about not removing the memory card or turning off power are part of the
  design language.
- Dialog boxes in games use bordered windows with typewriter text, a blinking
  advance arrow, and character portraits. Text appears letter by letter with
  a soft blip per character.
- HUD elements hug screen edges: hearts, bars, score, lives, and minimaps
  in chunky pixels, readable on a curved CRT from the sofa.

### The flashy 3D console temperament: PlayStation and Sega Saturn

Where the PC GUI apologizes for existing, the CD-era console shows off. New
3D hardware, CD-ROM capacity, and FMV made menus into demo scenes.

- **PlayStation BIOS as acid dream.** The original PlayStation menu is a
  strange purple screen with two options, MEMORY CARD and CD PLAYER,
  highlighted by neon splotches and floating spheres over a dark blue void.
  Nothing about it is office-like; it is a club flyer that manages save data.
  Regional variants differ: PAL and PS one menus use a grey blocked
  background with square icons, proving even the sober version kept chunky
  symbolic icons instead of PC windows.
- **The CD player as instrument.** Console CD players are full interfaces:
  track numbers, elapsed time, program, shuffle, repeat, and on some
  PlayStation models reverberation presets named like places, DOME, HALL,
  CHURCH, plus music visualizations with color cycling and motion blur.
  A settings screen that performs is the era's signature luxury.
- **Sega Saturn as shattered glass and chrome.** The Saturn boot plays a
  shattering-glass animation into the SEGA SATURN logo, then a system menu
  of CD player, clock, language, and memory manager rendered with metallic,
  three-dimensional styling. Settings feel like operating a futuristic
  appliance from a music video.
- **Cyberpunk decadence.** Chrome and gradient-metal lettering, lens flares,
  wireframe grids receding to a horizon, pre-rendered CG backdrops, acid
  purple, cyan, and magenta on black, scanline glow, and techno typography
  with stretched, italic, or beveled letterforms. Menus borrow from rave
  flyers, arcade attract modes, and late-night television.
- **3D objects as buttons.** Rotating cubes, floating spheres, extruded
  logos, and perspective floors replace flat lists. Selection is shown by
  glow, scale, spin, or a spotlight, not by a gray highlight bar.
- **Excess with a straight face.** Warning screens, memory checks, and clock
  settings receive the same chrome and glow as title screens. The decadence
  is sincere: the machine believes it is the future, and for a few years it
  was right.

### Palette, type, and rendering

- Limited palettes per screen, chosen like paint: saturated primaries on
  black or deep blue, dithered gradients where colors run out. CD-era
  consoles break the rationing on purpose: purple voids, neon splotches,
  chrome gradients, and acid accents are the palette.
- Pixel fonts with hard edges, often outlined or shadowed for legibility
  over busy backgrounds. Japanese console text uses chunky dot-matrix kana
  and kanji with generous spacing.
- Sprites and tiles align to grids; scaling is integer and nearest-neighbor.
  Anti-aliasing is absent or minimal; edges sparkle on CRT scanlines.
- Early 3D consoles add wobbling polygons, affine texture warping, fog, and
  pre-rendered backgrounds. Menus stay 2D and chunky even when the game is 3D.
- Boot sequences, BIOS menus, and CD-player screens on PlayStation, Saturn,
  and Dreamcast show the console as a computer: memory-card managers, clock
  settings, and music players in system type.

### Sound and motion

- UI sound is identity: cursor blips, confirm chimes, cancel buzzes, save
  jingles, boot tones. Every action answers audibly.
- Motion is discrete: blinking prompts, stepped cursor movement, screen
  wipes, fade to black, and sprite animation at low frame counts.
- Loading is shown, not hidden: NOW LOADING text, spinning discs, progress
  bars, and tips. Waiting is part of the ritual.

## Design character and beauty

1990s beauty has two faces. The computer face is **honest machinery**: gray
plastic, visible screws, chunky pixels, and interfaces that show exactly how
they work. The console face is **decadent machinery**: chrome, purple glow,
floating spheres, and menus that perform like demo scenes. Both share ritual
weight and constraint; one spends it on clarity, the other on theater.

### Visual signature

- Silver-gray chassis with navy and teal, square corners, and bevels
  catching imaginary light from the top left.
- Pixel everything: icons, fonts, cursors, borders. The pixel is the unit of
  drawing, visible and proud.
- Console screens glow in dark rooms: saturated color on black or purple,
  blinking prompts, chrome lettering, floating 3D objects, and chunky type
  sized for a television across the room.
- Physicality: cartridge labels, memory cards, controller ports, and
  manuals share the interface's colors and type. The box is part of the UI.

### Color, type, and iconography

- Rationed color. Gray does the work; navy, teal, and icon accents signal.
  On consoles, black does the work and saturated color performs.
- Bitmap type at fixed sizes. Hierarchy by boldness, inversion, and position,
  not by elegant scale.
- Icons are tiny pictures with hard outlines, readable at 16 pixels because
  every pixel was placed by hand.

### Motion and interaction feel

- Instant state changes. Press, flip, done. Animation budgets were spent on
  games, not window chrome.
- Controller-first focus: one cursor, discrete steps, confirm and cancel
  buttons with consistent meanings, and sound for every move.
- Ritual pacing: boot, logo, memory check, title, menu, save. Skipping is
  possible but the ceremony is the flavor.

### What makes it beautiful, and what breaks it

- Beautiful: a teal desktop with three gray windows, navy title bars, dotted
  focus, and a taskbar clock; or a purple PlayStation void with neon
  splotches, floating spheres, and two glowing choices; or Saturn glass
  shattering into chrome before a memory manager that looks like a nightclub.
- Broken: rounded corners, soft shadows, blur, gradient meshes, thin modern
  type, hover-only states, and fake pixel fonts smoothed by anti-aliasing.
  Also broken: nostalgia with no function, where bevels decorate but state
  is unreadable; and console menus made tasteful and gray, which deletes the
  flashy cyberpunk decadence that was the whole point.

### Beauty review questions

1. Can every control's state be read from its bevel or cursor alone?
2. Is color rationed, with gray or black doing the structural work?
3. Are pixels hard, aligned, and integer-scaled?
4. Does focus exist without a mouse, and does every move make a sound?
5. Does the screen respect the ritual: boot, title, menu, save?
6. For consoles: is it flashy, 3D, and decadent enough to glow in a dark room?

## Practical application guidance

- Retro desktop apps and websites: teal field, gray windows, navy titles,
  taskbar, draggable windows, dotted focus, bitmap-style type at readable
  sizes. Raise base type to at least 14px for modern screens.
- Game menus and indie games: title screen with blinking prompt, cursor
  list menus, save slots with icons and play time, typewriter dialog,
  blip sounds, integer pixel scaling. For the CD-era console flavor, go
  further: purple void, chrome type, floating 3D objects, neon selection
  glow, and a CD-player-style settings screen that performs.
- Music and creator tools: tracker and sequencer heritage. Grid editors,
  chunky buttons, LED-style readouts, and dense honest panels suit this era.
- Accessibility retrofit: keep the look, repair the weaknesses. Disabled
  gray-on-gray fails contrast; keep real secondary text dark. Provide
  visible focus beyond the dotted rectangle, keyboard operation for every
  mouse action, and reduced-blink options for photosensitivity.

## Application domains

This style must work across every medium below; keep the same character in
each, changing only the material.

- **Artistic expression and fine art:** two temperaments: honest machinery (PC) and decadent machinery (console). Signature: beveled grey windows, teal desktop, chrome console lettering, memory-card grids.
- **Information display:** instant state flips, dotted focus, cursor menus, PRESS START. Hierarchy must survive at poster,
  page, and screen sizes without adding foreign decoration.
- **Graphic design:** posters, editorial, packaging, and identity use the
  signature above with era-true type and palette; one motif, repeated
  with discipline, beats many motifs used once.
- **GUI:** translate the signature into surfaces, controls, icons, and
  states. Ornament frames content and never covers it; focus, hover, and
  error states stay visible and accessible.
- **App development:** retro game/OS skins, pixel icons 16/32px, UI sounds as feedback. Implement with the token sketch and motion
  behavior in this file; verify contrast, target sizes, and reduced
  motion in the real build.
- **AI image generation:** prompt recipe: "1990s computer desktop, grey beveled windows, teal background, pixel icons; or PlayStation BIOS, purple void, floating spheres, chrome text". Negative prompt:
  "modern flat minimalism, soft shadows, rounded glass". Generate the grammar, not a copy of a specific artwork, logo,
  mascot, or copyrighted sprite.

## Do / Don't

Do:

- Build depth from bevels and cursor position, not shadows.
- Use the documented gray, navy, and teal roles on computer surfaces.
- Draw icons and type on the pixel grid with hard edges.
- Give consoles one visible cursor, discrete steps, and UI sounds.
- Show loading, saving, and warnings as designed states.

Don't:

- Round corners, blur, or animate chrome smoothly.
- Smooth pixel art with bilinear filtering.
- Hide focus or require hover to reveal actions.
- Use modern thin type and call gray paint a 1990s interface.
- Illegally and directly copy specific logos, mascots, or copyrighted
  sprites. Lawful parody, homage, and evoking the grammar are the point of
  this skill; direct asset copying that infringes rights is not.

## AI implementation checklist

1. Choose the dialect: Windows 95/98, Mac Platinum, 16-bit console, or
   flashy CD-era console in the PlayStation and Sega Saturn manner. Do not
   blend the gray office temperament with the decadent console temperament.
2. Set the field: teal desktop, gray dialog, or black title screen.
3. Build bevels with the four-edge system; invert for pressed and sunken.
4. Set bitmap-style type at fixed sizes; bold the title bars.
5. Draw or select pixel icons on the grid; invert selection navy.
6. Add taskbar, menu bar, status panes, or console cursor and save slots.
7. Add UI sounds and discrete motion; add reduced-blink alternatives.
8. Test keyboard-only and controller-only operation end to end.

## Portable CSS token sketch

```css
:root {
  /* Documented Windows 95/98 system colors */
  --win95-desktop: #008080;
  --win95-face: #c0c0c0;
  --win95-highlight: #ffffff;
  --win95-light: #dfdfdf;
  --win95-shadow: #808080;
  --win95-dark: #000000;
  --win95-navy: #000080;
  --win95-window: #ffffff;
  --win95-text: #000000;
  /* Console convention */
  --console-black: #000000;
  --console-cursor: #ffffff;
}
.win95-raised {
  background: var(--win95-face);
  box-shadow:
    inset -1px -1px var(--win95-dark),
    inset 1px 1px var(--win95-highlight),
    inset -2px -2px var(--win95-shadow),
    inset 2px 2px var(--win95-light);
}
.win95-sunken {
  background: var(--win95-window);
  box-shadow:
    inset -1px -1px var(--win95-highlight),
    inset 1px 1px var(--win95-shadow),
    inset -2px -2px var(--win95-light),
    inset 2px 2px var(--win95-dark);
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

- **Computers: instant.** State flips with no tween: menus snap open,
  buttons invert their bevel and shift the label 1px, windows drag as an
  outline or in coarse steps, hourglass cursor replaces animation. The
  only continuous motion is the blinking text cursor and marquee
  screensavers. Frame rates are low and steps are visible; that honesty
  is the style.
- **Consoles: ceremonial and discrete.** Boot logos assemble, shatter, or
  zoom in chunky steps; PRESS START blinks at a fixed cadence; cursors hop
  between menu items with a blip; dialog text types out character by
  character with a blinking advance arrow; save screens show slot grids
  filling one block at a time. Sprite animation runs at low frame counts
  with integer scaling and nearest-neighbor pixels.
- **Cyberpunk-decadent motion.** Chrome logos extrude and rotate, wireframe
  horizons scroll, spheres float and bob over the void, selection glows,
  scales, or spins, CD-player visualizations cycle color with motion blur
  and trails. Pre-rendered CG camera moves are slow, sweeping, and
  uninterruptible.
- **Sound is half the motion.** Every hop, confirm, cancel, and save has a
  short synthesized sound; silence feels broken.
- **Accessibility retrofit.** Offer blink reduction, typewriter skip, and
  photosensitivity-safe alternatives while keeping the look.

## Source notes

Reference basis: Windows 95/98 interface references. System colors
and bevel grammar are documented period values. Console guidance summarizes
widely shared 1990s menu, save-screen, and HUD conventions across 16-bit and
early 3D systems, including the flashy cyberpunk-decadent PlayStation and
Sega Saturn BIOS temperament; no single console's assets or logos are
reproduced.


## Intellectual property note

Illegal and direct copying of logos, mascots, or copyrighted sprites is
prohibited. This skill describes design grammar, layout, color, type, and
interaction character so an AI can create original work in the style,
including lawful parody and homage. It does not grant rights to any brand's
assets, and it does not forbid lawful, transformative, or licensed use.
When a rights holder's guidelines permit fan work or secondary creation,
follow those guidelines.

## Sources

- <https://designbycurio.com/learn/windows-95-start-menu>
- <https://chrislemke.github.io/website_designs/designs/Windows_95_98.html>
- <http://blink.copetti.org/writings/consoles/playstation/operating-system/>
- <http://blink.copetti.org/writings/consoles/sega-saturn/operating-system/>
- <https://www.retroreversing.com/ps1-bios>
