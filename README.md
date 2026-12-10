# Floor Plan

Draw 2D floor plans in your browser. Every wall length and room area appears as you draw. When you're done, print to scale or save the plan as a picture, a drawing or a room list. It's free and has no account or sign-up. Nothing you draw is uploaded anywhere.

**Use it now:** https://instantsolverlab.github.io/floor-plan/

You don't need to know GitHub, download anything or install anything. Open the link and start drawing.

---

## What it does

- **Rooms to size.** Drag a rectangle, or click a corner and type a size such as `12x10`. Walls are added around the outside automatically.
- **Rooms of any shape.** Click each corner of an L-shaped or angled room. Type a length and press Enter to set a side exactly.
- **Live measurements.** Every room shows its name, floor area and size, and each side shows its length. The side panel keeps a running list of rooms and the total floor area.
- **Walls, doors, windows and openings.** Click a wall to add a door, window or doorway. Drag it along the wall, type its exact position, flip the door swing or swap its hinge side.
- **Furniture and fixtures at real sizes.** These include beds, sofas, tables, kitchen appliances, bathroom fixtures, stairs and a car. Move them, rotate them and resize them to match your own furniture.
- **Dimensions and labels.** Add dimension lines between any two points, and add notes anywhere on the plan.
- **Trace over a picture.** Put a photo or scan of an existing plan underneath, set its scale from one known distance, and draw over it.
- **Feet and inches, or metres.** Switch at any time.
- **Exports:**
  - Print or PDF, fitted to the page or to scale at ¼″ = 1′, ⅛″ = 1′, 1:50 or 1:100
  - Picture (PNG)
  - Drawing (SVG)
  - Room schedule (CSV), with area, perimeter, width, length, doors and windows for each room
  - Plan file (.json) that you can open again later, on this computer or any other
- **Works on phones and tablets.** Pinch to zoom, drag to pan, and double-tap a room's side to add a corner.

## Quick start

1. Open https://instantsolverlab.github.io/floor-plan/ and choose **New blank plan**. You can also open the **Sample plan** to explore.
2. Click the plan's name at the top to set the name, the units, the wall thickness and the grid.
3. Pick **Room**, click one corner, type a size such as `16x14` and press **Enter**.
4. Add the rooms beside it. Points snap to the corners you've already drawn, so the rooms line up wall to wall.
5. Add doors, windows and furniture.
6. Open **Export** to print, save a PDF or download your files.

## Typing lengths

Wherever you can type a length, any of these work:

| You type | Means |
|---|---|
| `12'6"` · `12 ft 6 in` · `12-6` | 12 feet 6 inches |
| `12.5` | 12.5 feet in a feet-and-inches plan, 12.5 metres in a metric plan |
| `30"` · `30 in` | 30 inches |
| `3.5m` · `350cm` · `3500mm` | metric, in any plan |

For a room size, put an `x` between the two lengths: `12x10`, `12'6"x10'` or `4x3.5m`. A comma works as a decimal point.

## Mouse and keyboard

| Action | How |
|---|---|
| Select and move | **V**, then click and drag. Drag empty space to pan. |
| Room · Shape · Wall | **R** · **P** · **W** |
| Door · Window · Measure · Label | **D** · **N** · **M** · **T** |
| Finish a shape | Click the first corner, press **Enter** or double-click |
| Stop drawing walls | **Esc**, **Enter** or double-click |
| Remove the last corner while drawing a shape | **Backspace** |
| Place freely (no snapping) | Hold **Shift** |
| Add a corner to a room | Double-click a side, then drag the new corner |
| Rename a room | Double-click inside it, or use the side panel |
| Edit a label | Double-click it |
| Nudge the selection | Arrow keys (with **Shift** for a bigger step) |
| Rotate furniture 90° | **Q** / **E**, or drag its round handle |
| Flip a door's swing · swap its hinge | **F** · **E** |
| Duplicate · Delete | **Ctrl+D** · **Delete** |
| Undo · Redo | **Ctrl+Z** · **Ctrl+Shift+Z** or **Ctrl+Y** |
| Zoom · Fit the plan | Scroll or pinch · **Ctrl+0** |

On a Mac, use **⌘** in place of **Ctrl**.

## Printing to scale

Choose a scale in the **Export** menu, then print on Letter or A4 paper in landscape at **100%**. Turn off "fit to page" or "shrink to fit" in the print dialog, or the scale will be wrong. If the plan is too big for the page at the scale you chose, it's printed fitted to the page instead, and the app tells you so.

## Your plans and your privacy

- Plans are saved automatically in your browser, on your device. Nothing is sent anywhere. The page's security policy blocks all network requests, so the app can't upload your plans even by accident.
- Plans belong to the browser and the address you used. A plan made at the link above won't appear in a different browser or in a downloaded copy of the app. To move plans, use **Export → Plan file (.json)**, or **Back up all plans** on the start screen, then open that file in the other copy.
- In a private or incognito window, the browser deletes your plans when the private session ends. If a browser blocks storage completely, the app warns you that plans will last only until you close the tab. Either way, export to keep your work.
- To open a plan file, choose **Open a plan file** on the start screen, or drag the file onto the page.

## Using it offline

The whole app is one self-contained HTML file, with no build step, libraries or other files. Once the page has loaded, it doesn't need the internet.

To keep a copy that works with no connection at all, save the page from your browser (**Ctrl+S**, or **⌘S** on a Mac). You can also download the HTML file from this repository and open it by double-clicking. Remember that plans saved in that copy are kept separately from plans made at the online address (see above).

## Hosting your own copy

The app is a single static HTML file, so it runs on any static host, including GitHub Pages, Netlify or a plain web server. It also runs straight from your disk. No server code is involved.

## Changelog

### 2026-12-09
- **Fixed: double-click didn't work on the plan.** Every click redraws the plan, so the browser never registered a double-click. This broke four actions: adding a corner by double-clicking a room's side, finishing a Shape room by double-click, ending a wall by double-click, and editing a label by double-click. Double-clicks are now detected directly, and double-tap works the same way on touch screens.
- **Fixed: the picture-strength slider moved only one step per drag.** The side panel was rebuilt under the slider as soon as its value changed, which ended the drag. The panel now waits while one of its controls is in use, so the slider follows the whole drag. The arrow keys also adjust it.
- **Fixed: double-clicking inside a room now puts the cursor in its name box**, ready to rename it.

## License

MIT © 2026 Instant Solver Lab. See the license text at the top of the HTML file.
