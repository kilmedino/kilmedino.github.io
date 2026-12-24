# kilmepls draws :3

a simple drawing app i made that runs in a single html file. no installs, no weird setup, just open `index.html` in your browser and draw :3

## what it has
- **layers** — add, delete, rename (double-click), hide/show, and drag them around to reorder
- **tabs** — draw on multiple canvases at once and double-click tabs to rename them
- **tools** — brush, pencil, eraser (with a circle cursor), color picker, and paint bucket fill
- **shapes** — line, rect, circle, triangle, and a star that scales/rotates as you drag it. also has a fill toggle and icons that match your picked color
- **move stuff** — cut & move an area, or move the whole layer
- **text & images** — add text that you can drag around before placing, or drop in images from your device
- **draggable toolbar** — you can drag the tool buttons around to reorder them however you want (theres a reset button too)
- **click-to-edit numbers** — click the size, opacity, zoom, or hex color values to type exact numbers
- **colors** — 12 preset swatches ordered from black to white, plus pickers for your brush and background color (or remove the bg for transparency)
- **saving** — export as `.png` with whatever name you want, or save/load `.kilmepls` files to keep all your layers. it even warns you if you have unsaved changes
- **undo/redo & zoom** — up to 40 undo steps per tab and 25% to 400% zoom

## how to use it
1. download or clone this repo
2. open `index.html` in your browser
3. click anywhere to close the little tip and start drawing

## shortcuts
- `B` - Brush
- `P` - Pencil
- `E` - Eraser
- `G` - Fill
- `I` - Eyedropper
- `M` - Cut & Move (Area)
- `V` - Move Whole Layer
- `L` - Line
- `R` - Rectangle
- `C` - Circle
- `T` - Triangle
- `S` - Star
- `Ctrl + Z` - Undo
- `Ctrl + Y` / `Ctrl + Shift + Z` - Redo
- `Ctrl + S` - Save PNG
- `Ctrl + M` - New Tab
- `Ctrl + +` / `Ctrl + -` - Zoom In / Out
- `Ctrl + 0` - Reset Zoom (100%)
- `Ctrl + Delete` - Clear Active Layer
- `Enter` - Stamp Placed Image
- `Esc` - Cancel Placed Image
- `Delete` / `Backspace` - Delete Selection

## files
- `.png` — flattened image export
- `.kilmepls` — project file (just json) that saves your layers, visibility, and background

free to use and mess around with :3