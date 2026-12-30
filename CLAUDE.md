# CLAUDE.md

This repo is the index of all the psychology study sites. Each site has its own repo and points back here in its README and CLAUDE.md. Published at https://pasquinell.github.io/guias-psicologia/. Text in Spanish (rioplatense).

Everything is in `index.html` (HTML, CSS and JS inline, no build). `og.png` is the link preview image (1200×630).

## Order

1. **Facultad:** courses of the Facultad de Psicología (Udelar), one block per semester, earliest semester first (4th, 5th, 6th…). A semester without sites yet shows a "Pendiente" sign.
2. **Formación complementaria** (called "Por gusto" until December 2026): sites that belong to no course, from general to specific.

Every new site must be added here. It is not finished until it is.

## Add a site

1. Copy an `<article class="curso k-…">` inside the `<div class="fila">` of its block (two cards per row on desktop; an odd last card takes the full width by CSS). Change the `id`, texts, `aria-label` and URL (absolute, exact case of the repo name).
2. Add its color as a `.k-name{--cl:…;--cd:…;--fl:…;--fd:…}` class: `--cl` for light mode, `--cd` for dark mode. `--fl` and `--fd` are the diagram background, light and dark, in a warm tone from the painting *Senecio* (terracotta, old pink, ochre, cream, plum). Take it from the site's own palette. It must contrast with the card, because it is used for text and for the button.
3. Draw its diagram: an SVG with `class="ver"` and `viewBox="0 0 360 250"`. Strokes are `class="draw"` with `pathLength="1"`; points and text are `class="pop"`; `--i` sets the order. Do not use `vector-effect:non-scaling-stroke`: it cuts the strokes when the SVG is scaled up.
4. Add an `<li>` to its group in the box at the top (`nav.indice`): short name, one-line description, direct link to the site.
5. For a new semester, copy the whole `<div class="semestre">` after the previous one, and add a `<section class="grupo">` for it after the previous one in `nav.indice`. "Formación complementaria" stays last. The 6th semester already has both, with a "Pendiente" sign (`.pend`): replace the sign with a `.fila` and a `<ul>` when its first site arrives.
6. Add the site to the table below and to `README.md`. If the text of the cover changes, regenerate `og.png`: it is a screenshot of it.
7. In the new site's repo, say in its `README.md` and `CLAUDE.md` that this repo indexes it.

## Indexed repos

| Repo | Group |
|---|---|
| `clinica1_fund_PsA` | 4th semester |
| `herramientas-clinicas` | 4th semester |
| `psico-y-salud` | 4th semester |
| `arti4` | 4th semester |
| `clinica2-teorias-y-tecnicas-de-las-intervenciones` | 5th semester |
| `psicopatologia-clinica-de-adultos` | 5th semester |
| `psicopatologia-clinica-de-infancia-y-adolescencia` | 5th semester |
| `guia-completa-psicoterapias` | Formación complementaria |
| `tcc_terapia` | Formación complementaria |

## Rules

- Keep the unofficial-material notice (`.aviso`) under the title. There is no feedback form.
- Background, ink colors and typefaces are the ones of `clinica1_fund_PsA` (Fraunces, Source Serif 4, IBM Plex Sans).
- `.tema` (theme button) needs its `z-index`: without it `.hero` covers it and takes the clicks. Test it with a real click, not only by emulating the color scheme.
- Images must be public domain or freely licensed, with visible credit on the page and in `README.md`.
- Say only what the site really contains. Check it in its `index.html` and README. No invented numbers.
- Never use raw `vh`. Use `calc(var(--vh,1vh)*N)`.
- Text and links must stay visible without JavaScript. Only the diagrams are animated.

## Verify

Check at 1400, 820 and 390 px, in light and dark: no horizontal overflow, diagrams complete, no JS errors, and every link returns 200. The sibling projects have `doc/tools/cdp.mjs` for screenshots.
