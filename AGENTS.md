# ScribeVG — Illustrated-Book Focused SVG Text Editor

A self-contained web app (no build step, no dependencies): an illustrated-book writing
workspace in a modern rounded flat-pane design inspired by novelWriter.

## Run

Open `index.html` directly in a browser, or serve the folder:

```
python3 -m http.server 8000
```

## Layout (novelWriter-style flat panes)

- **Left pane — Book Tree**: Scenes / Characters / World groups; add, rename (double-click), delete.
- **Center pane — Editor**: rich text editing with a formatting toolbar (bold, italic, headings,
  block quote, alignment), live word count, auto-save to localStorage.
- **Right pane — Gallery**: per-page SVG illustration strips.
- **Inspector / SVG Editor**: click an illustration to open the SVG editor panel — draw shapes,
  pen paths, freehand, text; edit fill, stroke, opacity; fine-tune via the XML tab; insert
  finished SVGs inline into the manuscript.

## License

GPLv3 (see `LICENSE`). All code is original — no Krita code, icons, or brush
resources are used or bundled. Krita-style behaviors (pressure brush,
blend/shade airbrush) are re-implemented from scratch, which GPL fully permits.

## Brush engine (svg-editor.js)

- **Live brush (🖌)** — stylus pressure (`PointerEvent.pressure`) drives stroke
  width and opacity when a pen is present; on mouse it simulates pressure from
  stroke velocity (slow = thick, fast = thin). Quadratic-midpoint smoothing
  produces continuous tapered strokes; the **Shade** slider shifts stroke color
  toward black (positive) or white (negative) for shadow/highlight passes.
- **Blend / shade airbrush (☁)** — soft gaussian-blurred, low-opacity strokes
  that sample the topmost color beneath the cursor (via `elementsFromPoint`)
  and repaint it as fog, giving smudge/color-carry blending between shapes.

## Architecture

- `index.html` — page shell and layout containers.
- `style.css` — rounded flat-pane design tokens (CSS variables) and all component styles.
- `app.js` — data model (book tree, pages, illustrations), pane logic, autosave.
- `svg-editor.js` — SVG illustration editor: select/rect/ellipse/line/pen/
  freehand/text tools plus the live brush and blend airbrush described above.

All state persists in `localStorage` under the `scribevg` key; use **File ▸ Export HTML** or
**Export Book (JSON)** to back up. Reset via **File ▸ New Book**.
