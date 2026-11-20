# Pedalboard editor improvements

![MOD Duo: available](https://img.shields.io/badge/MOD%20Duo-available-2ea44f) ![MOD Duo X: available](https://img.shields.io/badge/MOD%20Duo%20X-available-2ea44f) ![MOD Dwarf: available](https://img.shields.io/badge/MOD%20Dwarf-available-2ea44f)

A set of changes to the pedalboard constructor of the web interface, all aimed at large pedalboards: moving
around the canvas, rearranging plugins, and keeping the cables readable.

- [Canvas zoom and auto-sizing](#canvas-zoom-and-auto-sizing): the wheel zooms, the canvas grows and shrinks with
  its contents
- [Multiple plugin selection](#multiple-plugin-selection): select a group of plugins, then move or delete them
  together
- [Stereo cables](#stereo-cables): a left/right pair is drawn as one cable
- [Cable teleporting](#cable-teleporting): cut a long cable in two and give it a name
- [Port menu](#port-menu): right-click a jack to split, join or disconnect its cables, or toggle its VU meter
- [Quick reference](#quick-reference): every mouse and keyboard action on one table

---

# Canvas zoom and auto-sizing

The canvas grows and shrinks to fit what is on it, and the mouse wheel zooms again.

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

# Multiple plugin selection

Reorganising a pedalboard one plugin at a time is slow. The constructor supports
selecting a group of plugins and acting on all of them at once.

![Marquee selection](/sejerpz/alabs-mod-custom-images/wiki/images/multi-selection/marquee-selection.png)
*Selected plugins keep their outline and full brightness, everything else is dimmed.*

## Making a selection

| Action | Result |
|---|---|
| `Shift` + drag on the background | Rubber-band box; everything it touches is selected |
| `Shift` + click a plugin | Adds it to the selection, or removes it if already selected |
| Click the background | Clears the selection |

The visual hint is deliberately obvious: selected plugins keep an outline and stay bright,
while everything not selected is dimmed.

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

Zooming out and selecting a whole section is the fastest way to reorganise or clean up a large pedalboard: move or
delete it, and the canvas reclaims the space by itself.

---

# Stereo cables

A stereo connection between two plugins is really two cables, left and right, following
almost the same path. Drawing both doubles the clutter without telling you anything you
did not already know.

Stereo pairs are drawn as a **single cable** that splits into its two legs only at the
ends, where it has to.

![Stereo cables](/sejerpz/alabs-mod-custom-images/wiki/images/stereo-cables/stereo-cables.png)
*The merged trunk is drawn with a stripe pattern; the short legs at each end stay plain.*

## When a pair is merged

Two connections are merged when they run between the same two plugins and their ports form
a matching left/right pair — port names ending in `l`/`r` or `left`/`right`, in any
combination of upper and lower case, so plugins that name their ports `InputL`/`InputR` and
plugins that use `inputl`/`inputr` are both recognised.

A **swapped** pair — left going to right and right going to left — is deliberately *not*
merged. That is a deliberate wiring choice, and it stays visible as two crossing cables.

## Turning it off

The feature is **on by default**. To go back to one cable per channel:

**Settings → Advanced → User Interface → Merge stereo cables**

---

# Cable teleporting

On a large pedalboard a few long cables crossing the whole canvas make everything else
harder to read. **Cable teleporting** lets you cut any cable in two: the connection stays
exactly as it was, but instead of one long wire you get a short stub with a label at each
end.

![Cable teleporting](/sejerpz/alabs-mod-custom-images/wiki/images/cable-teleport/cable-teleport.png)
*The reverb's outputs leave through labelled stubs and arrive at the mixer, with no cable drawn across the board.*

## Split a cable

Hover the mouse over a jack and press **`s`**, or right-click it and choose **Split cable** in the
[port menu](#port-menu).

The cable is replaced by a short stub ending in a label box, and a matching box appears at
the other end. A default name is generated from the plugin and the port it leaves from
(`TAL-Reverb-II Out L`), made unique automatically if that name is already taken.

## Put it back

Hover the same jack and press **`s`** again (or **Join cable** in the port menu). The cable is drawn as a normal
wire once more, and the name you gave it is remembered in case you split it again later.

## Rename a teleport

Click the label box **at the starting point** — the output side — and type. Names must be
unique across the pedalboard, since the name is what identifies the teleport. Clearing the
box removes the teleport and restores the cable.

| Action | Result |
|---|---|
| Hover a jack + `s` | Splits that cable into a teleport, or restores it if already split |
| Click the label on the output side | Rename the teleport |
| Clear the label | Removes the teleport, cable comes back |

## Things worth knowing

* **Stereo pairs travel together.** If a connection is drawn as a [stereo cable](#stereo-cables),
  pressing `s` teleports both legs, and restoring one restores both — a half-teleported
  pair is never left behind.
* **The key is ignored where it would get in the way**: while you are typing in any text
  field, while a cable is being dragged, and while a modifier key is held. Holding `s` down
  does not repeat.
* **Teleports are saved with the pedalboard**, names included, and come back when it is
  loaded. A pedalboard whose teleport data is unreadable simply loads with normal cables —
  it never fails to load.

## Label size

Label boxes are drawn at a fixed size that may be too small on a big screen or too
intrusive on a small one.

**Settings → Advanced → User Interface → Teleport label size** is a slider from `0.6x` to
`2.0x` that scales them.

---

# Port menu

The jacks of the plugins have a few hidden actions: keyboard shortcuts and modifier clicks are fast, but hard to
discover. The **port menu** collects them in one place.

## Opening it

**Right-click a jack that has cables.** A small menu opens next to the pointer:

| Item | Shortcut | What it does |
|---|---|---|
| **Split cable** / **Join cable** | `s` | Turns the cable into a [teleport](#cable-teleporting), or back into a normal cable |
| **Toggle VU Meter** | `v` | Shows or hides the [level monitor](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Per-Effect-Ouput-Level-Monitor) of the signal on that cable |
| **Disconnect** | | Removes the cable |

![Port menu on a jack with two cables](/sejerpz/alabs-mod-custom-images/wiki/images/port-menu/port-menu.png)

When the jack has more cables, the items act on all of them and say so: **Split cables**, **Toggle VU Meters**,
**Disconnect all**.

The shortcut is written next to each item: hover the jack and press the key to do the same without opening the
menu.

The menu closes when you choose an item, click elsewhere, press a key or use the mouse wheel. A jack without
cables keeps the usual menu of the browser.

## Hover highlight

Hovering a jack highlights every cable connected to it, incoming and outgoing. On a crowded pedalboard it is the
quickest way to see where a signal comes from and where it goes, and which cables the port menu would act on.
It works on [stereo cables](#stereo-cables) too.

---

# Quick reference

| Action | Result |
|---|---|
| Wheel over the background | Zoom in / out around the pointer |
| Pinch gesture (trackpad) | Zoom in / out |
| Double click on the background | Zoom out |
| `Shift` + drag on the background | Select every plugin the box touches |
| `Shift` + click a plugin | Add it to the selection, or remove it |
| Click the background | Clear the selection |
| Drag a selected plugin | Move the whole selection |
| `Delete` / `Backspace` | Remove the selected plugins |
| Hover a jack | Highlights its cables |
| Right-click a jack with cables | Opens the port menu |
| Hover a jack + `s` | Splits or joins its cables |
| Hover a jack + `v` | Toggles the VU meter |
| Click a teleport label on the output side | Rename the teleport |
