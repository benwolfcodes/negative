# Negative.

A quiet, open-ended digital art studio inspired by masking tape, resist painting, and geometric printmaking. Create artwork by protecting areas of the paper, applying ink, and peeling away the masks to reveal what was underneath. There is no score, timer, or correct composition.

## Getting started

Open `index.html` in a modern browser. Negative works with a mouse, touchscreen, or pen and requires no installation, account, network connection, or external assets.

## Mask → Paint → Peel → Repeat

### 1. Mask

The masking tools are the first row, with tape selected when the app opens. The pointer is at the right end of that row.

- **Tape dispenser (default):** Click or tap a starting point, then an ending point to lay down a strip of tape. You can also press and drag in one gesture. The preview shows the strip before it is placed.
- **Circle / triangle:** Tap to place a mask at its default size, or drag to create a custom-sized shape.
- **Pointer:** Select an existing mask. Drag the mask itself to move it. Pull the square handles to resize; pull the circular rotation handle to turn tape or triangles. Tape can become a rectangle or square, and circles stay circular.
- **Duplicate:** Use the overlapping-squares icon beside a selected mask to create an offset copy with the same size and rotation.
- **Invert:** Circles and triangles have a contextual positive/negative toggle. A positive mask protects the inside of the shape; a negative mask protects everything outside it, leaving the shape open for ink. Tape cannot be inverted.

Masks can overlap and extend beyond the artwork. Tap repeatedly in an overlapping area to cycle through the masks at that location.

### 2. Paint

Choose a base ink color from the large circular swatches in the second row. Use the finish controls in the third row to customize the next coat:

| Control | Purpose |
| --- | --- |
| Solid square | Toggle an opaque base coat of your chosen ink. |
| Fine grain | Toggle a delicate speckled texture. |
| Coarse grain | Toggle a larger, more pronounced texture. |
| Small white, grey, black circles | Choose the grain color independently of the base ink. |
| Paint roller | Apply the chosen combination across the entire unmasked artwork using the wide button on its own bottom row. |

Fine and coarse grain are alternatives; tap an active grain button again to turn texture off. You can use solid ink alone, grain alone, or both together. With solid ink off, the grain is applied over the existing artwork rather than replacing it. The texture previews use a neutral backdrop when the solid base is off so light grain is easier to see.

Every coat preserves the exact mask arrangement at the moment it is applied. Changing the color, grain, or masking later does not alter older coats. The white paper margin stays unpainted.

### 3. Peel

Select a mask and press its contextual peel icon (the square with a folded corner). Only that mask is removed, even if other masks overlap it. Peel masks individually to reveal the artwork underneath.

### 4. Repeat

Add or move masks, select another ink or grain combination, paint another coat, and peel again. Build up colors, patterns, and textures until you are happy with the composition.

## Canvas controls

- **Undo / redo:** Reverse or restore edits, including painting, mask placement, transformations, duplication, inversion, peeling, and clearing.
- **Download:** Save a 1600 × 1600 PNG, including the paper margin. The exported image contains only the painted artwork, not the temporary masks or editing controls. Exporting does not change your working canvas.
- **Speaker:** Toggle the synthesized sound effects.
- **Clear:** Start with a blank canvas. This action is undoable.

Your current artwork and paint preferences are saved automatically in browser local storage where available. They stay on that browser and origin; they are not synced or uploaded. Export important artwork before clearing browser data or switching devices. Undo history is not retained after reload.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl/Cmd + Z | Undo |
| Ctrl/Cmd + Shift + Z | Redo |
| Escape | Cancel a pending mask placement or deselect |
| Enter (canvas focused, masking tool active) | Place a default mask |
| Arrow keys (canvas focused, mask selected) | Nudge the selected mask; hold Shift for larger steps |
| R (canvas focused, mask selected) | Rotate tape or triangle by 15° |
| Delete / Backspace (canvas focused, mask selected) | Peel the selected mask |

Hold Shift while drawing tape or rotating to snap angles to 15-degree increments.

## Hosting

Negative is a standalone HTML file containing its HTML, CSS, JavaScript, procedural textures, and Web Audio sound effects. To publish it, upload `index.html` to any static web host. For GitHub Pages, place `index.html` in the root of your selected publishing folder. No build step or backend is required. This README is separate from the app and is not required for it to run.

## Project

Negative is a companion to MondriApp, designed around tactile, minimalist, pressure-free creative play.
