![MOD Duo X: available](https://img.shields.io/badge/MOD%20Duo%20X-available-2ea44f)

[← On-device pedalboard edit](https://github.com/sejerpz/alabs-mod-custom-images/wiki/On-device-pedalboard-edit)

The builder of the MOD Duo X uses both displays: the left one shows the pedalboard, the right one what you are working
on. It is driven by the two big knobs and by the **three small buttons between them**.

# Entering

Hold the **left knob** to open the settings menu, go to **CURRENT PEDALBOARD** and click **EDIT PEDALBOARD**.
**NEW PEDALBOARD**, in the same menu, replaces the current pedalboard with an empty one and opens the builder on it.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duox-builder-enter.png" width="800">

# The buttons

At the bottom of the left display there are three labels, one for each of the small buttons between the knobs:

| Label | Button |
|---|---|
| first (**BACK**) | **left** button |
| second (**ADD**, **SELECT**, **BIND**) | **middle** button |
| third (**DEL**, or the signal filter **ALL** / **AUDIO** / **MIDI** / **CV**) | **right** button |

Where a label is missing, the button does nothing on that page. The footswitches do nothing while the builder is
open.

# Controls

The left knob is **knob 1**, the right knob **knob 2**. A **click** is a short press of the knob, a **hold** a long one.

| Page | Knob 1 | Knob 2 | Left button | Middle button | Right button |
|---|---|---|---|---|---|
| **Pedalboard** | turn: select a block<br>click: connections<br>hold: graph / list | turn: select a parameter, or change its value while editing<br>click: edit the value, toggle a switch, fire a trigger<br>hold: bindings | leave the builder | add an effect | remove the effect (press twice) |
| **Add effect** | turn: categories | turn: effects<br>hold and turn: jump by initial letter<br>click: info | back | add the effect | filter ALL → AUDIO → MIDI → CV |
| **Effect info** | — | turn: scroll the description<br>click: close | close | — | — |
| **Connections** | turn: cables of the selected row | turn: connections (back past the first row closes)<br>click (either knob): arm the connection for removal | back | ADD a connection, DEL the armed one, SELECT in the steps of a new one | filter AUDIO → MIDI → CV |
| **Bindings** | turn: parameters<br>click: previous page | turn: slots<br>click: next page | back | bind the parameter to the slot | clear the slot (press twice) |

# Pedalboard

The graph on the left, the parameters of the selected effect on the right. Turning knob 1 moves the selection; the
parameters on the right follow it once the knob stops. A bypassed effect is drawn dashed. When the selection is on an
input, an output or nothing, the right display shows what it is instead.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duox-builder-graph.png" width="800">

**Hold knob 1** to see the effects as an alphabetical list instead of the graph, and hold it again to go back. The
selection stays on the same effect.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duox-builder-list.png" width="800">

## Editing a parameter

Turn **knob 2** to move the cursor on the parameter, then **click knob 2**: the value is drawn in reverse and knob 2
now changes it. Click again to go back to moving the cursor. A switch (like `ENABLED`) is toggled by the click itself,
and a trigger fires.

The parameters come seven at a time: keep turning past the last row and the next ones are loaded.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duox-builder-edit.png" width="800">

# Add effect

Press the **middle button** (ADD): the categories on the left, the effects of the selected one on the right. Choose
with the two knobs and press the **middle button** again to add the effect. As on the Dwarf, it is inserted after the
selected block when the wiring leaves no doubt (see [Automatic insertion](https://github.com/sejerpz/alabs-mod-custom-images/wiki/On-device-pedalboard-edit-MOD-Dwarf#automatic-insertion)).

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duox-builder-plugin-add.png" width="800">

**Click knob 2** to read what the selected effect does before adding it: name, inputs and outputs (`A2/2` is two
audio in and two audio out), brand, category and description. Click again, or press the left button, to close it.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duox-builder-info.png" width="800">

# Connections

Select a block and **click knob 1**. The right display lists the connections in and out of the block
(`FAIR MODERN ROCK >` comes in from Fair Modern Rock, `> PLATEX2` goes out to PlateX2); the strip at the bottom shows
the ports of the cable under the cursor, the feeding end first. When a row stands for more cables, a stereo pair for
example, knob 1 steps through them.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duox-builder-connections.png" width="800">

To **remove** a connection: move on it, click a knob (the row flashes and the middle button becomes DEL) and press the
**middle button**.

To **add** one, press the **middle button** (ADD) with nothing armed:

1. choose the port of the block to start from and press the **middle button** (SELECT);

   <img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duox-builder-connection-ports.png" width="800">

2. choose the destination: the map on the left and the list on the right move together, and only the blocks you
   can actually reach are offered. Press the **middle button** (SELECT);

   <img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duox-builder-connection-pick.png" width="800">

3. choose the port of the destination and press the **middle button** (SELECT). The cable is made.

The **left button** goes back one step at a time.

# Bindings

Select an effect and **hold knob 2**. The parameters of the effect on the left, the places to bind them on the right:
the potentiometers and the buttons of the panel. An asterisk next to a slot means it is already taken on that page;
next to a parameter, that the parameter is already bound. There are eight pages: **click knob 1** or **knob 2** to go
to the previous or the next one.

Choose the parameter with knob 1, the slot with knob 2 and press the **middle button** (BIND). To clear a slot, press
the **right button** (DEL) twice.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duox-builder-bindings.png" width="800">

# New pedalboard

**CURRENT PEDALBOARD > NEW PEDALBOARD** asks for confirmation, because the current pedalboard is replaced and its
unsaved changes are lost. Choose **YES** with the right knob and click it: the empty pedalboard is loaded and the
builder opens on it.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duox-builder-new-pedalboard.png" width="800">
