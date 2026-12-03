![MOD Duo: available](https://img.shields.io/badge/MOD%20Duo-available-2ea44f)

[← On-device pedalboard edit](https://github.com/sejerpz/alabs-mod-custom-images/wiki/On-device-pedalboard-edit)

Since **Starless 20** the MOD Duo has the builder too. It works like the one of the Duo X: the left display shows
the pedalboard, the right display what you are working on. The Duo has no buttons under the displays, so the
**two footswitches** take their place.

# Entering

Hold the **left knob** to open the settings menu, go to **CURRENT PEDALBOARD** and click **EDIT PEDALBOARD**.
**NEW PEDALBOARD**, in the same menu, replaces the current pedalboard with an empty one and opens the builder on it.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duo-builder-enter.png" width="800">

# The footswitches

At the bottom of the left display there are three labels, as on the Dwarf and the Duo X. On the Duo they are
pressed with the footswitches:

| Label | Footswitch |
|---|---|
| first (**BACK**) | press **footswitch 1** |
| second (**ADD**, **SELECT**, **BIND**) | press **footswitch 2** |
| third (**DEL**, or the signal filter **ALL** / **AUDIO** / **MIDI** / **CV**) | hold **footswitch 2** |

Where a label is missing, the footswitch does nothing on that page.

Outside the builder, holding a footswitch opens the
[footswitch tone browser](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Footswitch-tone-browser) instead.

# Controls

The left knob is **knob 1**, the right knob **knob 2**. A **click** is a short press of the knob, a **hold** a long one.

| Page | Knob 1 | Knob 2 | Footswitch 1 | Footswitch 2 | Footswitch 2 held |
|---|---|---|---|---|---|
| **Pedalboard** | turn: select a block<br>click: connections<br>hold: graph / list | turn: select a parameter, or change its value while editing<br>click: edit the value, toggle a switch, fire a trigger<br>hold: bindings | leave the builder | add an effect | remove the effect (press twice) |
| **Add effect** | turn: categories | turn: effects<br>hold and turn: jump by initial letter<br>click: info | back | add the effect | filter ALL → AUDIO → MIDI → CV |
| **Effect info** | — | turn: scroll the description<br>click: close | close | — | — |
| **Connections** | turn: cables of the selected row | turn: connections (back past the first row closes)<br>click (either knob): arm the connection for removal | back | ADD a connection, DEL the armed one, SELECT in the steps of a new one | filter AUDIO → MIDI → CV |
| **Bindings** | turn: parameters<br>click: previous page | turn: slots<br>click: next page | back | bind the parameter to the slot | clear the slot (press twice) |

# Pedalboard

The graph on the left, the parameters of the selected effect on the right. Turning knob 1 moves the selection; the
parameters on the right follow it once the knob stops. When the selection is on an input, an output or nothing, the
right display shows what it is instead.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duo-builder-graph.png" width="800">

**Hold knob 1** to see the effects as an alphabetical list instead of the graph, and hold it again to go back. The
selection stays on the same effect.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duo-builder-list.png" width="800">

## Editing a parameter

Turn **knob 2** to move the cursor on the parameter, then **click knob 2**: the value is drawn in reverse and knob 2
now changes it. Click again to go back to moving the cursor. A switch (like `ENABLED`) is toggled by the click itself,
and a trigger fires.

The parameters come seven at a time: keep turning past the last row and the next ones are loaded.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duo-builder-edit.png" width="800">

# Add effect

Press **footswitch 2** (ADD): the categories on the left, the effects of the selected one on the right. Choose with
the two knobs and press **footswitch 2** again to add the effect. As on the Dwarf, it is inserted after the selected
block when the wiring leaves no doubt (see [Automatic insertion](https://github.com/sejerpz/alabs-mod-custom-images/wiki/On-device-pedalboard-edit-MOD-Dwarf#automatic-insertion)).

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duo-builder-plugin-add.png" width="800">

**Click knob 2** to read what the selected effect does before adding it: name, inputs and outputs (`A2/2` is two
audio in and two audio out), brand, category and description. Click again, or press footswitch 1, to close it.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duo-builder-info.png" width="800">

# Connections

Select a block and **click knob 1**. The right display lists the connections in and out of the block (`GXTUBESCREAMER >`
comes in from GxTubeScreamer, `> TUBEWARMTH` goes out to TubeWarmth); the strip at the bottom shows the ports of the
cable under the cursor, the feeding end first. When a row stands for more cables, a stereo pair for example, knob 1
steps through them.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duo-builder-connections.png" width="800">

To **remove** a connection: move on it, click a knob (the row flashes and footswitch 2 becomes DEL) and press
**footswitch 2**.

To **add** one, press **footswitch 2** (ADD) with nothing armed:

1. choose the port of the block to start from and press **footswitch 2** (SELECT);

   <img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duo-builder-connection-ports.png" width="800">

2. choose the destination: the map on the left and the list on the right move together, and only the blocks you
   can actually reach are offered. Press **footswitch 2** (SELECT);

   <img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duo-builder-connection-pick.png" width="800">

3. choose the port of the destination and press **footswitch 2** (SELECT). The cable is made.

**Footswitch 1** goes back one step at a time.

# Bindings

Select an effect and **hold knob 2**. The parameters of the effect on the left, the places to bind them on the
right: `KNOB 1`, `KNOB 2`, `FOOTSWITCH 1`, `FOOTSWITCH 2` and the two footswitches together. An asterisk marks a slot
already taken on that page. There are eight pages: **click knob 1** or **knob 2** to go to the previous or the next
one.

Choose the parameter with knob 1, the slot with knob 2 and press **footswitch 2** (BIND). To clear a slot, hold
**footswitch 2** (DEL) twice.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duo-builder-bindings.png" width="800">

# New pedalboard

**CURRENT PEDALBOARD > NEW PEDALBOARD** asks for confirmation, because the current pedalboard is replaced and its
unsaved changes are lost. Choose **YES** with the right knob and click it: the empty pedalboard is loaded and the
builder opens on it.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duo-builder-new-pedalboard.png" width="800">
