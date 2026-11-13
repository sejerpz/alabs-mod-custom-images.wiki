# Canvas zoom and auto-sizing

![MOD Duo: available](https://img.shields.io/badge/MOD%20Duo-available-2ea44f) ![MOD Duo X: available](https://img.shields.io/badge/MOD%20Duo%20X-available-2ea44f) ![MOD Dwarf: available](https://img.shields.io/badge/MOD%20Dwarf-available-2ea44f)

Two changes that make large pedalboards practical to work with: the canvas now grows and
shrinks to fit what is on it, and the mouse wheel zooms again.

---

## Mouse-wheel zoom

Scrolling the wheel over the pedalboard **zooms in and out**, centred on the pointer.

Wheel zoom existed originally but had been disabled, because scrolling over a knob changed
its value by accident. It is back, with guards that decide at the *first* event of a
gesture what the wheel is for and stick to that decision for the rest of it:

* over a **knob or a value control**, the wheel edits the parameter, as before
* over an **open list** — a file selector, an enumeration — the wheel scrolls the list
* anywhere else, the wheel zooms

![Scrolling an open path list](/sejerpz/alabs-mod-custom-images/wiki/images/zoom/path-list-scroll.png)
*An open file list keeps the wheel for scrolling, even though it overflows its plugin's box.*

Locking the gesture at the start matters because zooming moves the canvas under the
pointer: without it, a zoom that started over empty background could end up editing
whichever knob happened to slide under the cursor.

| Action | Result |
|---|---|
| Wheel over the background | Zoom in / out around the pointer |
| Pinch gesture (trackpad) | Zoom in / out |
| Double click on the background | Zoom out |
| Wheel over a knob | Changes the parameter |
| Wheel over an open list | Scrolls the list |

---

## Canvas auto-sizing

### More room to drop the next plugin

The margin kept around the outermost plugins used to be a small fixed value, which made
adding plugins at the edges of a full board awkward.

The margin is now **as large as the biggest plugin currently on the board**, so there is
always room for one more of whatever you are working with, instead of having to shove a
plugin against an edge first and rearrange afterwards.

### The canvas shrinks back

Previously the canvas could only grow. Deleting plugins, or moving them inwards, left the
vacated space behind forever, and a board that had once been large stayed large to scroll
through.

The canvas is now recomputed from the plugins actually on it, and gives the space back
down to the size of the viewport. Right and bottom edges are reclaimed automatically;
the left and top edges still grow on demand when you drag a plugin there, since pulling
them in would mean moving every plugin on the board.

---

## Related

Zooming out and using
[multiple plugin selection](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Multiple-plugin-selection)
is the fastest way to reorganise or clean up a large pedalboard.
