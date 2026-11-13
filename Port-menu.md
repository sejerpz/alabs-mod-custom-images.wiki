# Port menu

![MOD Duo: available](https://img.shields.io/badge/MOD%20Duo-available-2ea44f) ![MOD Duo X: available](https://img.shields.io/badge/MOD%20Duo%20X-available-2ea44f) ![MOD Dwarf: available](https://img.shields.io/badge/MOD%20Dwarf-available-2ea44f)

The jacks of the plugins have a few hidden actions: keyboard shortcuts and modifier clicks are fast, but hard to
discover. The **port menu** collects them in one place.

---

## Opening it

**Right-click a jack that has cables.** A small menu opens next to the pointer:

| Item | Shortcut | What it does |
|---|---|---|
| **Split cable** / **Join cable** | `s` | Turns the cable into a [teleport](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Cable-teleporting), or back into a normal cable |
| **Toggle VU Meter** | `v` | Shows or hides the [level monitor](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Per-Effect-Ouput-Level-Monitor) of the signal on that cable |
| **Disconnect** | | Removes the cable |

![Port menu on a jack with two cables](/sejerpz/alabs-mod-custom-images/wiki/images/port-menu/port-menu.png)

When the jack has more cables, the items act on all of them and say so: **Split cables**, **Toggle VU Meters**,
**Disconnect all**.

The shortcut is written next to each item: hover the jack and press the key to do the same without opening the
menu.

The menu closes when you choose an item, click elsewhere, press a key or use the mouse wheel. A jack without
cables keeps the usual menu of the browser.

---

## Hover highlight

Hovering a jack highlights every cable connected to it, incoming and outgoing. On a crowded pedalboard it is the
quickest way to see where a signal comes from and where it goes, and which cables the port menu would act on.
It works on [stereo cables](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Stereo-cables) too.

---

## Quick reference

| Action | Result |
|---|---|
| Hover a jack | Highlights its cables |
| Right-click a jack with cables | Opens the port menu |
| Hover a jack + `s` | Splits or joins its cables |
| Hover a jack + `v` | Toggles the VU meter |
