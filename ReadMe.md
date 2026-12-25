# kilmepls draws :3

A simple, lightweight drawing app that runs in a single HTML file—no installs or servers needed.

**Features**

Drawing tools — brush, pixel-style pencil, eraser (with live circular cursor), paint bucket fill, and eyedropper color picker

shapes — line, rectangle, circle, triangle, and star with optional fill toggle

layers & tabs — multiple tabs (Ctrl+M for a new tab, double-click to rename) and full layer management (add, delete, reorder by dragging, hide/show, rename)

independent images & text — upload images or add editable text that stay independent from your drawings underneath:

move, resize, rotate, flip, crop (rectangle or freehand deform), and restore back to the original

painting on top of an image on the same layer automatically saves those strokes onto the image without duplicating or erasing what's underneath

double-click a stamped image or text with Move Whole Layer (V) to reopen and edit it with all your painted strokes intact

copy & paste — press Ctrl+C on any selected image, text, or Cut & Move (M) area selection, then Ctrl+V to paste it as a movable, editable image

move tools — Cut & Move (M) for moving/deleting selected areas, and Move Whole Layer (V) to shift a layer's drawings together with all stamped images and text on that layer

clear — clears the active layer's drawings, all stamped images/text on that layer, and any active floating image/text

draggable toolbar — drag and drop tools on the left toolbar to reorder them (saved in localStorage), with a Reset button at the bottom

saving — export as .png with whatever name you want, or save/load .kilmepls files to keep all your layers, images, and text. closing a tab with any drawings, text, or images pops up a confirmation warning so you don't accidentally lose your work

undo/redo & zoom — up to 500 undo steps per tab (plus dedicated undo/redo for active images/text) and 25% to 400% zoom

**How to use it**

Open index.html in any modern web browser.

pick a tool from the left toolbar (or use keyboard shortcuts like B, P, E, G, I, M, V).

use the right panel to change colors, brush size, opacity, background color, and manage layers.

click Save Project to keep working later (.kilmepls) or Save PNG to export your drawing.
