# Footswitch tone browser

![MOD Duo: available](https://img.shields.io/badge/MOD%20Duo-available-2ea44f) ![MOD Duo X: in standard firmware](https://img.shields.io/badge/MOD%20Duo%20X-in%20standard%20firmware-blueviolet) ![MOD Dwarf: in standard firmware](https://img.shields.io/badge/MOD%20Dwarf-in%20standard%20firmware-blueviolet) ![Since Starless 20](https://img.shields.io/badge/since-Starless%2020-007ec6)

On stage the knobs of the MOD Duo are out of reach, and the menu is slow to go through with a foot. The
**footswitch tone browser** lets you change pedalboard, snapshot or bank with the two footswitches only.

---

## Opening it

On the control screen, **hold a footswitch**:

| Hold | Opens |
|---|---|
| **FS1** (left) | the pedalboards of the current bank |
| **FS2** (right) | the snapshots of the current pedalboard |

The list is on the left display, and the right display tells what the footswitches and the knobs do there.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duo-browser-pedalboards.png" width="800">

A footswitch acts on its control as soon as it is pressed: when the press turns out to be a hold, what it did is
put back before the browser opens. A toggle bound to FS1, for example, is not left switched.

---

## Inside the browser

| Action | Pedalboards and snapshots | Banks |
|---|---|---|
| **Click FS1 / FS2** | load the previous / next one | move the cursor up / down |
| **Hold FS2** | go up a level | open the bank under the cursor |
| **Hold FS1** | close the browser | close the browser |
| **Turn knob 1** | move the cursor, without loading | move the cursor |
| **Click knob 1** | load the one under the cursor | open the bank under the cursor |
| **Click knob 2** | as a hold of FS2 | as a hold of FS2 |

A click of a footswitch loads straight away and the browser **stays open**, so you can step through a bank one
pedalboard after the other. While a pedalboard loads, the right display shows its name and the footswitch LEDs
blink.

Going up a level takes you from the snapshots to the pedalboards, and from the pedalboards to the banks:

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duo-browser-banks.png" width="800">

Hold FS2 (or click a knob) on a bank to open it: you are back in the pedalboards list, on the pedalboards of that
bank.

The snapshots of the current pedalboard:

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duo-browser-snapshots.png" width="800">

---

## The snapshot name

The title of the right display shows the name of the current snapshot, so you always know where you are after
a footswitch click:

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duo-control-snapshot-name.png" width="800">

---

## Notes

**Close the web interface to browse banks and pedalboards.** While a browser has the web interface open, the
device does not get the list of the banks: the browser says `CLOSE THE WEB INTERFACE TO BROWSE THE BANKS AND THE
PEDALBOARDS`. The snapshots can always be browsed. The browser closes by itself when the web interface connects
or leaves.

**Footswitches with a bank function act on the click.** A footswitch set to go to the previous or the next
pedalboard of the bank now does it when released, not when pressed, so that holding it can open the browser.

**The menu and the tuner** do not open over the browser: close it first.
