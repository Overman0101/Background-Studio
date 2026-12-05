# Manga Background Studio

A browser-based 2D editor for building manga-ready backgrounds: streets, classrooms, apartments, shops and cities. Draw with the mouse, snap to perspective guides, trace real-world reference photos, drop in scale-aware assets and 3D shapes, and finish with solid blacks, screentones and hatching.

It is a single file, `manga-background-studio.html`. There is no build step, no install and no server. Open it in a modern browser (Chrome, Edge, Firefox or Safari) and it works offline.

## Quick start

1. Open `manga-background-studio.html`.
2. The first launch shows a small sample street scene. Press **New page** (click twice to confirm) for a blank sheet.
3. Pick a tool on the left, or press its key.
4. Press **Export PNG** or **Export SVG** when you are done, or **Save project** to keep an editable copy.

## How it works

Everything you draw is stored as vector shapes, so you can move, resize, reshape and restyle it at any time. Fills, tones and hatching are patterns anchored to the page, like real screentone. The app saves your session automatically in the browser.

## Tools

| Key | Tool | What it does |
|---|---|---|
| V | Select | Click to select, drag to move, drag corners to scale. |
| T | Transform | Reshape, Rotate or Perspective. Press T again to cycle modes. |
| H | Pan | Drag to move around. You can also hold Space. |
| P | Pen | Freehand drawing with an adjustable stabilizer. |
| L | Line | Straight line. Locks to guide directions. |
| G | Polygon | Click corners. Click the first corner, press Enter or double-click to finish. |
| R | Rectangle | Hold Shift for a square. |
| E | Ellipse | Hold Shift for a circle. |
| B | Fill bucket | Fills a closed outline. |
| Shift+B | Fill eraser | Removes the fill under the cursor. |
| X | Eraser | Brush (partial) or whole object. |

### Fill bucket

Click inside a closed outline to fill it with the selected fill: solid black, a tone, hatching, cross-hatching or paper.

- **Tolerance** controls how different in color a pixel can be and still count as part of the area.
- **Close gaps** seals small breaks in an outline.
- Fills sit under the lines of the active layer and are normal objects afterwards.
- Lines on any visible layer act as boundaries. Hide layers such as Construction if you do not want them to stop a fill.
- If the outline is not closed, the app tells you rather than flooding the page.

### Eraser

- **Brush** rubs out part of anything, including strokes, fills, tones and photos, without deleting the object. Size presets are Fine (6), Medium (24) and Large (80), plus a slider. Press `[` and `]` to change size. Tick "Erase on all layers" to erase across layers.
- **Whole object** deletes entire objects when you click or drag across them.

### Transform modes

- **Reshape** has handles on each point of a line or polygon, and on every side and corner of rectangles, ellipses and images. Shift keeps proportions and Alt resizes from the center.
- **Rotate** uses the round handles. Shift snaps to 15°. The panel also has Rotate ±90° and a "Rotate by" field.
- **Perspective** lets you drag the four corners to pull a shape into perspective. Corners lock to your guide directions. Rectangles, ellipses and assets become editable line shapes the first time you warp them.
- **Flip** horizontal and vertical are in the Transform panel and in the Draw tab.

The Draw tab also has number fields for exact sizes: width and height for rectangles and ellipses, length and angle for lines.

## Perspective guides (Guides tab)

- Modes: Off, 1-point, 2-point, Isometric and Grid.
- Drag the blue handles on the canvas to move vanishing points and the horizon.
- With **Lock to guide directions** on, lines, polygon edges and perspective corners snap to the rays and to vertical.
- **Snap to corners and ends** snaps to existing points. **Snap to grid** is optional. Hold Shift while drawing a line for 45° steps.
- **Match guides to a photo:** press Trace VP 1, drag along two or more edges in the photo that run to the same vanishing point, then press Apply. Repeat with Trace VP 2 for a second point.
- A dashed frame shows the inner margin of the page. Pages: manga B5, wide 16:9, square and vertical strip.

## Importing references and photos

- Use **Add reference** (Assets tab) to place a photo on the Reference layer, or **Place in scene** to put it on the active layer.
- Formats: PNG, JPEG, WebP and SVG. You can pick several files at once, drop them on the canvas, or paste from the clipboard.
- Photos over 2400 px are downscaled on import to keep the app fast.

### Editing a photo (Image tab)

Edits are non-destructive, so Original or Reset look brings the photo back.

- **Looks:** Original, Black and white, Ink lines (edge detection), Hard blacks (threshold), Posterize and Halftone.
- **Adjust:** brightness, contrast, smoothing, threshold or sensitivity, tone steps, dot size and invert.
- **Ink only, paper clear** makes white areas transparent so the photo's lines can sit over your own work.
- **Place:** opacity, rotation, Fit to page and Actual size.

## Assets

**Scale-aware assets** (door, window, person 170 cm, school desk, chair, utility pole, vending machine, building, street tree, stairs) all share one scale, so they stay in proportion. Click the canvas to set the base point.

**3D solids** are real 3D shapes drawn as clean line art with tone shading: cube, sphere, cylinder, cone, pyramid, triangular prism, hexagonal prism, wedge, octahedron, icosahedron and icosphere. Select one and use the **3D** tab to change:

- the shape,
- pitch, yaw, roll and perspective (with Front, Top, 3/4 and Isometric presets),
- width, height and depth,
- shading: Tones, Hatch, Flat or Wire (all edges, hidden ones dashed),
- light direction and height.

## Layers

Default layers are Reference, Construction, Line art and Blacks & tones. You can add, delete, rename, reorder, hide, lock and set opacity per layer. **Hidden layers are left out of exports**, so hide Construction before exporting.

## Saving and exporting

| Button | Output |
|---|---|
| Export PNG | Raster image at up to 2x, capped at 4096 px on the longest side. |
| Export SVG | Vector file with patterns and images embedded. |
| Save project | A `.json` file you can reopen later with **Open**. |

The app also autosaves to the browser's local storage. If a project has large images the browser may refuse the autosave. The app tells you when that happens, and **Save project** is the safe way to keep your work.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| Ctrl/Cmd+Z | Undo |
| Ctrl/Cmd+Shift+Z or Ctrl/Cmd+Y | Redo |
| Ctrl/Cmd+D | Duplicate selection |
| Delete / Backspace | Delete selection |
| Arrow keys | Nudge by 1 px (Shift for 10 px) |
| `[` and `]` | Line width, or eraser size when the eraser is active |
| + and - | Zoom in and out |
| 0 | Fit page |
| Space (hold) | Pan |
| Enter | Finish a polygon |
| Esc | Cancel the current action |
| Mouse wheel | Zoom at the cursor |

## Known limits

- No cropping of photos yet, and photos cannot be warped in Perspective mode (use Rotate, or trace a vanishing point to match your guides to the photo).
- No multi-select or grouping. Each object is edited on its own.
- 3D solids do not snap to the perspective guides. Use their own View controls.
- When an asset is converted to a warped shape, small rounded corners become square.
- Typing in a number field takes the keyboard, so click the canvas before using Ctrl+Z.

## Roadmap ideas

Raster brush layer, box-in-perspective tool, snapping that follows a shape's perspective, user-saved asset libraries, photo cropping, photo perspective warp, a magic-wand selection, and vector tracing of extracted photo lines.

## Technical notes

- Plain HTML, CSS and JavaScript in one file, with no libraries. All drawing is SVG.
- The bucket fill works by rendering the page to a bitmap, finding the area, and converting its outline back into vector shapes.
- The eraser brush stores its strokes as masks on each object, so nothing is destroyed and undo works.
- The 3D solids use a small built-in renderer with back-face culling, edge detection for contours and creases, and tone-banded lighting.
