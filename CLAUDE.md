# CLAUDE.md

Index page that links to all the psychology study sites. Published at https://pasquinell.github.io/guias-psicologia/. Text in Spanish (rioplatense).

Everything is in `index.html` (HTML, CSS and JS inline, no build). `og.png` is the link preview image (1200×630).

## Order

1. **Facultad:** courses of the Facultad de Psicología (Udelar), one block per semester, newest semester first.
2. **Por gusto:** sites that belong to no course, from general to specific.

Every new site must be added here. It is not finished until it is.

## Add a site

1. Copy an `<article class="curso k-…">` inside its block. Change the `id`, texts, `aria-label` and URL (absolute, exact case of the repo name).
2. Add its color as a `.k-name{--cl:…;--cd:…}` class: `--cl` for light mode, `--cd` for dark mode. Take it from the site's own palette. It must contrast with the card, because it is used for text and for the button.
3. Draw its diagram: an SVG with `class="ver"` and `viewBox="0 0 360 250"`. Strokes are `class="draw"` with `pathLength="1"`; points and text are `class="pop"`; `--i` sets the order. Do not use `vector-effect:non-scaling-stroke`: it cuts the strokes when the SVG is scaled up.
4. Add a link to the list at the top (`nav.indice`).
5. For a new semester, copy the whole `<div class="semestre">` above the previous one, and add a group for it in `nav.indice`.

## Rules

- Say only what the site really contains. Check it in its `index.html` and README. No invented numbers.
- Never use raw `vh`. Use `calc(var(--vh,1vh)*N)`.
- Text and links must stay visible without JavaScript. Only the diagrams are animated.

## Verify

Check at 1400, 820 and 390 px, in light and dark: no horizontal overflow, diagrams complete, no JS errors, and every link returns 200. The sibling projects have `doc/tools/cdp.mjs` for screenshots.
