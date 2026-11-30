# Design direction

A personal site for Cihat Karaboğa, a mobile software engineer. It helps a
prospective collaborator understand his specialty, inspect his work, and
contact him.

It is set as an engineer's monograph. The person speaks in a book serif;
everything measured, labelled or clickable is technical lettering; each project
is shown as a fine-line drawing of how it works. The two themes are the two
classic copies of one drawing: a blueline print and its blueprint.

Text is sparse and static. No live readouts (a clock, a measurement), no
numbering, no caption that repeats the text beside it: a small label has to
tell the reader something the page does not already say.

## Two voices

- **Newsreader is the voice.** Name, headings and body copy. It is a variable
  font with an optical-size axis, so the name is sharp at display size and the
  body stays readable; keep `font-optical-sizing: auto`.
- **Sofia Sans Semi Condensed is the lettering**, in the DIN tradition of
  drawing lettering. Navigation, the title strip, title blocks, figure labels,
  dates, buttons, the footer. Sentence case, tabular figures.
- System monospace appears only for code in the notes.

Never swap the roles. If something is a sentence the person would say, it is
serif; if it is a label on the drawing, it is lettering. Italic is real emphasis
inside a sentence (the term being defined, *boring releases*), not decoration.

## Colour

| Token | Blueline (light) | Blueprint (dark) |
|---|---|---|
| `--ground` | `#f3f4f1` | `#0d2038` |
| `--ink` / `--ink-2` / `--ink-3` | `#141a2b` / `#4a5266` / `#5c6478` | `#edf2fb` / `#b3c0d6` / `#8b9ab3` |
| `--line` / `--line-strong` | `#d5d9e0` / `#99a1b4` | pale blue at 18% / 44% |
| `--accent` (links, focus) | `#2b3fae` | `#9ec1ff` |
| `--fig` (drawing lines) | `#2b3fae` | `#dbe7ff` |
| `--red` (redline) | `#c7372b` | `#ff8872` |

Redline is rare: the period after the name, the year a role is still running,
the current nav item, selection, the grid overlay. The availability dot keeps a
semantic green (`--ok`). Every text token passes WCAG AA on its ground. A faint
paper grain (an inline SVG noise tile) sits in the page background; it should be
felt, not seen.

## Line and measure

- Two line colours do the work of line weights: `--line` for hairlines between
  rows, `--line-strong` for the rule that opens a section and for frames.
- Figures share one set of drawing conventions, as classes: `o` object line,
  `b` bold, `h` hairline, `d` dashed (a frame), `c` centreline (dash-dot),
  `f` solid, `ft` tint, `hatch` a sectioned part.
- Corners are square; controls get 2px.
- 80rem wrap on a 12-column grid. The rule under the header is a ruler with one
  tick per column, and "Show grid" in the footer overlays the columns.
- A dimension line (`.dim`) is `├────────┤`. Under the name it is exactly as
  wide as the name is set.

## Composition

```text
[mark] karaboga.dev     Work  Notes  Experience  About  Contact    EN | TR  ◐
 ╵   ╵   ╵   ╵   ╵   ╵   ╵   ╵   ╵   ╵   ╵   ╵   ╵
│ role │                                             ● open to new projects │

Cihat                                       the mark as it is built:
Karaboğa.                                   anchors, bézier handles,
├────────────────────────────────────┤      axis, 72 × 66
subtitle          lead, "Get in touch", work link

Selected work ─────────────────────────────────────────── More on GitHub ↗
┌ figure (8 columns) ────────────────────┐  title, description,
└────────────────────────────────────────┘  title block: type, year, built with
Notes        date   title, summary
Experience   year strip, dates   company, role, outcome
About        one large statement, two supporting notes
Stack        a parts list
Contact      large question, large address + copy, alternate address
footer       ©, links, Show grid
```

Sections alternate between the margin layout (title in columns 1–3, content in
4–12) and the full-width plates, so the page has more than one rhythm.

## Figures

Inline SVG, decorative (`aria-hidden`); the caption beside each one carries the
facts. A figure only draws what the text already says: no invented numbers.

- **Frontispiece**: the bull mark from `favicon.svg`, in the icon's own
  100-unit square, with its real path anchors and bézier handles.
- **Plates**: mirro (iPhone → USB → Mac window), Flutter App Boilerplate (the
  `lib/` tree and the three layers, dependencies pointing at the domain),
  Traffic Racer (the road in plan, the Flame loop), karaboga.dev (the page as a
  sheet with its twelve columns).
- **Year strip**: six cells, 2021 to 2026, above each role's dates. The strips
  share a width, so down the page they read as one schedule. Add a cell when
  the calendar does.

Labels are few: technical tokens that need no translation (`USB`, `lib/`,
`update(dt)`), never a repeat of the caption. They are set in the figure's own
units, so container queries step them up as a sheet narrows. Do not build a
figure from `<use>`: rules like `.fig .h` do not reach inside it.

## Motion

- **One opening.** The mark is constructed, the name rises out of its mask, the
  dimension line extends. CSS only.
- **Plates draw as they scroll in**, once. The script arms only figures that
  are still below the fold, and disarms everything if the observer has not
  reported within 1.5s.
- **Changing theme** exposes the new sheet over the old one (View Transitions);
  without the API it swaps.
- **Answers to actions**: a hovered or focused plate runs a small signal, the
  copy icon becomes a tick.

Every entrance keeps its "from" state inside the keyframes and fills backwards,
so an animation that does not run leaves the final state. Reduced motion removes
all of it. Nothing is hidden waiting for a script.

## Interaction and accessibility

All content and links work without JavaScript; enhancement controls (language,
theme, copy, Show grid) appear only with it. Links and
controls get 44px targets, visible focus, and clear selected states. A plate's
title is its link, stretched over the plate, so the link's name is the project.
English and Turkish switch in place: the markup is English and every
`data-i18n` element is a leaf whose text is replaced. Clipboard success and
failure are announced accurately. There are no single-key shortcuts.

## Files

`site.css` is the one shared stylesheet, in cascade layers:
`reset, tokens, base, chrome, components, page`. Tokens, the header and footer,
buttons, the dimension line, note lists and document typography (`main.doc`:
the notes and the privacy policy) live there. A page's own rules go in its
`<style>` inside `@layer page`, which always wins over the shared layers.
Scripts stay inline. The pre-paint theme snippet and the `theme-color` pair
(`#0d2038` / `#f3f4f1`) are repeated in each page and in the manifest; `og.html`
is not deployed and copies the blueprint colours by hand.

## Logo assets

*Karaboğa* means "black bull", so the mark is literally that: an off-white bull
head on an ink `#111113` tile — a crescent of horns, a tapering head, and two
angular eye cutouts that echo code chevrons. Three shapes, no outline, no badge.

`favicon.svg` is the production vector source. The 16/32/48px ICO frames and the
180/192/512px PNGs are rendered from it (each size rendered natively, not
downscaled) with transparent corners. In page headers the bull appears without
its tile, as a mask in `site.css` (`--mark`), so it takes the text colour in both
themes. `logo-concept.png` preserves an earlier exploration and is not deployed.
