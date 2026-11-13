# Multiple plugin selection

![MOD Duo: available](https://img.shields.io/badge/MOD%20Duo-available-2ea44f) ![MOD Duo X: available](https://img.shields.io/badge/MOD%20Duo%20X-available-2ea44f) ![MOD Dwarf: available](https://img.shields.io/badge/MOD%20Dwarf-available-2ea44f)

Reorganising a pedalboard one plugin at a time is slow. The constructor now supports
selecting a group of plugins and acting on all of them at once.

![Marquee selection](/sejerpz/alabs-mod-custom-images/wiki/images/multi-selection/marquee-selection.png)
*Selected plugins keep their outline and full brightness, everything else is dimmed.*

---

## Making a selection

| Action | Result |
|---|---|
| `Shift` + drag on the background | Rubber-band box; everything it touches is selected |
| `Shift` + click a plugin | Adds it to the selection, or removes it if already selected |
| Click the background | Clears the selection |

The visual hint is deliberately obvious: selected plugins keep an outline and stay bright,
while everything not selected is dimmed.

---

## Acting on a selection

### Move them together

Drag any plugin in the selection and the whole group moves with it, keeping the relative
positions. Cables follow as usual.

### Delete them together

Press `Delete` (or `Backspace`) to remove every selected plugin.

> Removing more than one plugin asks for confirmation first — there is no undo, and a stray
> keypress could otherwise take out a whole board.

The delete key is ignored while you are typing, so plugin settings windows, the save dialog
and the plugin search all keep working normally.

---

## Related

Working on a large board is much easier with
[canvas zoom and auto-sizing](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Canvas-zoom-and-auto-sizing):
zoom out, marquee-select a whole section, move or delete it, and the canvas reclaims the
space by itself.
