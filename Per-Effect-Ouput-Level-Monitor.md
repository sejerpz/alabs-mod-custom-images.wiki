# Audio Level Monitor

![MOD Duo: available](https://img.shields.io/badge/MOD%20Duo-available-2ea44f) ![MOD Duo X: available](https://img.shields.io/badge/MOD%20Duo%20X-available-2ea44f) ![MOD Dwarf: available](https://img.shields.io/badge/MOD%20Dwarf-available-2ea44f)

The **Audio Level Monitor** feature lets you visualize the signal level of any audio effect in real time, directly from its output jack. This is useful for debugging your signal chain, detecting clipping, and understanding how each effect contributes to the overall mix.

---

## Overview

Each audio effect has an output jack that doubles as a toggle for the level monitor. When activated, a small audio level widget appears inline, giving you an at-a-glance view of the signal passing through that effect. You can also expand any monitor to a larger display for a more detailed reading.

---

## How to Use

### 1. Activate the Monitor

Press **`Shift` + Left Click** on the **output jack** of any audio effect to toggle the level monitor on.

> A small audio level widget will appear next to the jack, showing the real-time signal level.

![Initial state](/sejerpz/alabs-mod-custom-images/wiki/images/audio-level-monitor/initial.png)
*The output jack before the monitor is activated.*

---

### 2. Deactivate the Monitor

Press **`Shift` + Left Click** on the **output jack again** to turn the monitor off.

The widget will disappear and the effect will return to its default appearance.

![First activation](/sejerpz/alabs-mod-custom-images/wiki/images/audio-level-monitor/first-activation.png)
*The monitor after the first click — the level widget is now active.*

---

### 3. Expand to the Large Monitor

Click on any **audio level widget** to mirror its signal on the **large audio level display** on the left side of the screen.

> This is particularly useful when you need a more precise reading — for example, to check for clipping or to compare levels across different effects.

![Audio Monitor](/sejerpz/alabs-mod-custom-images/wiki/images/audio-level-monitor/audio-monitor-example.png)
*The selected widget is mirrored on the large display panel on the left.*

---

## Quick Reference

| Action | Result |
|---|---|
| `Shift` + Left Click on output jack (monitor off) | Activates the level monitor |
| `Shift` + Left Click on output jack (monitor on) | Deactivates the level monitor |
| Left Click on an active level widget | Mirrors it on the large display |

> **Note:** The `Shift` modifier is required to toggle the monitor. A plain click on the output jack performs the standard jack connection behaviour.

On a jack with cables, the monitor can also be toggled by hovering the jack and pressing **`v`**, or from the
[port menu](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Pedalboard-editor-improvements#port-menu) (right-click → **Toggle VU Meter**).

---

## Tips

- You can activate monitors on **multiple effects simultaneously** to compare levels across your signal chain.
- Use the large display to spot **clipping or unexpected signal drops** that might be hard to read on the small inline widget.
- The monitor is **non-destructive** — toggling it on or off has no effect on the audio signal itself.