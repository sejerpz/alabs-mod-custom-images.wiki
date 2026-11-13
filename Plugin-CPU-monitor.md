# Plugin CPU monitor

![MOD Duo: available](https://img.shields.io/badge/MOD%20Duo-available-2ea44f) ![MOD Duo X: available](https://img.shields.io/badge/MOD%20Duo%20X-available-2ea44f) ![MOD Dwarf: available](https://img.shields.io/badge/MOD%20Dwarf-available-2ea44f)

The CPU bar in the status area tells you how loaded the device is, but not *what* is
loading it. The **Plugin CPU monitor** breaks that number down per plugin, so you can see
which effects are expensive and — more usefully — which ones are actually worth removing.

![Plugin CPU usage](/sejerpz/alabs-mod-custom-images/wiki/images/cpu-monitor/cpu-monitor.png)

---

## Opening it

Click the **CPU bar** in the status area. Click **Close**, or anywhere outside the panel,
to close it.

Measurement is only active while the panel is open: nothing is polled or measured in the
background, so leaving the feature alone costs nothing.

---

## Reading the two columns

### CPU

The plugin's **worst single audio cycle** seen so far, as a share of the cycle.

This is a peak, not an average, and that is deliberate: a plugin that normally costs 5%
and occasionally spikes to 60% is the one that drops audio, and an average would hide
exactly that.

Peaks only ever climb. **Reset peaks** clears them and re-ranks the list — use it after
changing something, or when you want a fresh reading on a passage you are about to play.

### Effect on the audio cycle

A different question: *what would removing this plugin actually buy?*

Plugins run on parallel threads, and a plugin cannot start until its input arrives. So the
length of the audio cycle is set by the longest chain of plugins waiting on each other —
the **critical path**.

* **critical path** — this plugin is on that chain. Whatever you save here comes straight
  off the audio cycle.
* **N% spare** — this plugin runs alongside something slower and finishes early. It could
  use that much more before it became the longest chain itself; making it cheaper buys
  nothing.

This is why the most expensive plugin in the list is frequently *not* the one to remove.

### The summary line

The line above the list reads, for example:

> 21 plugins using 137% of one core between them. The longest chain fills 54% of each
> audio cycle — that is the number that has to stay under 100%.

The two percentages are measuring different things and are not meant to match. The first
adds up work spread across several cores; the second is the one that determines whether
you get xruns.

---

## Caveats

* The chain total adds up peaks that rarely all happen in the same cycle, so it is a worst
  case rather than a prediction, and reads higher than the CPU meter.
* Work a plugin hands off to a background thread is not counted here.
* The panel is fed by the audio host, so it requires a matching `mod-host`: the one included
  in the Starless image.

> The **(i)** button next to the title shows this explanation inside the interface itself.
