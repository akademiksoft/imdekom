# ImDeKom — Generative Plotter Art Studio

**▶ Open the app: [akademiksoft.github.io/imdekom](https://akademiksoft.github.io/imdekom/)**

![ImDeKom: generated pen-plotter drawings in several styles](preview.png)

ImDeKom is a free generative art studio for **pen plotters** that runs entirely in your browser. You pick a style and press **Generate**, and every press draws a new composition. You then export it as **SVG with one layer per pen colour**, ready to plot, or as PNG/JPG.

There is no account, no installation, no advertising and no tracking. Your images are generated on your own computer and are never uploaded.

---

## What you can do

- **Choose a style.** A growing library of generators, each made individually for one style (not one algorithm with different presets): architectural scenes, botanical drawings, isometric cities, ornamental tiles, landscapes, neurographic patterns, and more. Every style has its own parameters, with sensible ranges.
- **Generate endlessly.** Each image comes from a numeric **seed**, so any result can be reproduced exactly. **◀ Previous / Next ▶** steps back through your last 8 images (keyboard ← →).
- **Inspect it closely.** Zoom with the mouse wheel, **+ / −**, **Fit**, **1:1** (1 mm of paper = 1 mm on screen), double-click, or two-finger pinch. Drag to move around.
- **Set up the sheet.** Paper size (A-series or custom), orientation, margin, number of pens, ink colours (the style's own or random), and pen width.
- **Sign it.** A small single-stroke signature, *ImDeKom – Style name vN – seed* (with the style's version), is drawn in the bottom margin with the darkest pen. It aligns to the left or right edge of the drawing. You can choose the side, or turn it off in **Options**.
- **Hybrid (beta).** Combine 2–3 styles into a new one. Whole objects from each style are arranged in a new composition (landscape, centrepiece, specimen grid, rows, or one style in front of another), and their textures are exchanged.
- **Save and reopen.** A scene can be saved as JSON, including style, version, parameters and seed, and opened again later.
- **Arrange your styles.** Drag the style cards into the order you like. The order is remembered in your browser.

## How the styles are made

Each style is made individually, as its own generator. The generators are not hand-coded line by line: each style's code was written with an AI assistant, working from 2–3 reference images and my directions, and I reviewed, corrected and curated the results. The reference images only describe the look of a style; they are not stored or copied into the drawings. Styles are versioned and improved over time.

## Export

| Export | Use |
|---|---|
| **PNG / JPG** (96, 150 or 300 dpi) | Screen, web, print previews |
| **SVG** | All layers in one file, for plotter software or vector editors |
| **SVG 1 layer per colour (.zip)** | One SVG file per pen. Plot one colour, change the pen, plot the next. |

Options: **Export without signature** (the preview keeps it; only the files are clean), **Export background color in SVG** (off by default; plotters do not need it) and **optimize pen paths** (simplifies, joins and sorts the lines to reduce pen-up travel).

### Path optimisation

It runs on each colour layer separately and is on by default (Options → *optimize pen paths*):

- **Simplification:** removes redundant points from each line (Ramer–Douglas–Peucker, 0.03 mm tolerance), with no visible change.
- **Ordering:** after each line, the next one is the line whose nearest end is closest to the pen, reversed if needed, so the pen doesn't keep crossing the sheet.
- **Merging:** lines whose ends meet (within 0.12 mm) are joined into one continuous path, so the pen lifts less often.
- **Clean-up:** fragments shorter than 0.04 mm are dropped.

The status bar shows pen-down length, pen-up travel and the estimated plot time, so you can see the effect. It doesn't yet do a full global optimisation (TSP / 2-opt) or loop re-starting like [vpype](https://github.com/abey79/vpype); that's next on the list.

## Your outputs are yours — free for any use

Everything you generate with ImDeKom belongs to you, without conditions:

- **Ownership.** Akademik Soft claims no copyright, licence, royalty or other right in the images and files you generate. To the extent possible under law, all such rights are waived, in the spirit of the [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) public-domain dedication.
- **Any use, permanently.** Personal or professional, worldwide, without time limit, and the permission cannot be revoked.
- **Commercial use is allowed.** Sell prints and plots, use the outputs in products, designs or client work. No fee or revenue share is owed.
- **No attribution required.** Credit is welcome, never required. The signature can be turned off.

The ImDeKom application itself (source code, style generators, name) remains © 2026 Akademik Soft. These terms cover what you generate, not copying or redistributing the application. ImDeKom is provided "as is", without warranty of any kind. The full terms are in the app, under **Free to use: terms** at the bottom of the page.

## Support

ImDeKom is made for the community and stays free. If it is useful to you, you can [buy me a coffee ☕](https://buymeacoffee.com/catastef). It is voluntary and never a condition.

## How the site is organised

| Path | Content |
|---|---|
| `index.html` | The Generator, the public app |
| `styles/` | One `.json` file per style, plus `styles.json`, the list and order the Generator shows |
| `manage.html` | Style management for the site owner (install, remove, reorder, publish) |
| `site.json` | Site settings (Buy Me a Coffee link, optional password for `manage.html`) |
| `preview.png` | The image shown when the link is shared |

The app is a single self-contained HTML file. It needs no server code and no database, and it works offline once loaded. New styles are added to `styles/` and appear for every visitor.

---

Version 44.2026 · © 2026 Akademik Soft

*“Akademik Soft” is only the name under which the author, a private individual, publishes this work. It is not a company or any other registered business entity; it is a generic identifying name.*
