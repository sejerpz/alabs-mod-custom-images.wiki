![MOD Duo: available](https://img.shields.io/badge/MOD%20Duo-available-2ea44f) ![MOD Duo X: available](https://img.shields.io/badge/MOD%20Duo%20X-available-2ea44f) ![MOD Dwarf: available](https://img.shields.io/badge/MOD%20Dwarf-available-2ea44f)

# Use

The firmware includes a builder that lets you assemble a pedalboard from the device itself:
add effects, wire them together, assign their parameters to the knobs and footswitches, and
remove them. Everything you do here shows up in the web UI as you do it, and the other way
round.

To access press the **Menu Button** on the Dwarf:

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/builder-enter.png" width="600">

**Edit**: to enter the builder

**New pedalboard**: to start a new pedalboard and build it from the device

**On the MOD Duo X** the builder is in **CURRENT PEDALBOARD > EDIT PEDALBOARD** and uses both displays: the left
one shows the pedalboard (hold ENC1 to switch between the graph and the list of plugins), the right one the plugins
and the parameters of the selected plugin.

**On the MOD Duo** (since Starless 20) the builder is in the same place and works like on the Duo X, with the two
footswitches in place of the buttons: see [On the MOD Duo](#on-the-mod-duo) for its controls and its screens.

The pictures in the sections below are taken on the Dwarf.

## New pedalboard

You don't need the web UI to start from scratch either.

1. Press the **Menu Button** and choose **New pedalboard**.
2. The device asks to confirm, because the current pedalboard is replaced: press **confirm** (button 1), or **cancel** (button 3) to
   keep it.
3. The new pedalboard is loaded and the builder opens on it, ready to add the first effect.

The new pedalboard is the default pedalboard of the device, with the inputs and the outputs already connected,
and it has no name: save it to keep it, and it is saved as a new pedalboard. As in the web UI, unsaved changes to
the pedalboard you replace are lost.

## Conventions

The device has three encoders and three buttons under the screen. Throughout this page they
are numbered left to right as you see them: **Encoder 1, 2, 3** and **Button 1, 2, 3**. Each
button's function is always written above it, at the bottom of the screen; where a button
has no label, it does nothing on that page.

Encoders can be turned and pressed. A press is called a **click**.

## Graph

The pedalboard drawn as a chain of blocks: inputs on the left, outputs on the right, effects
in between, and the cables joining them. The selected block is the one drawn in reverse, and
its full name is in the title bar.

Every other page is reached from here, and almost all of them work on the **selected block**,
so the first move is nearly always to move the selection.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/builder-graph.png" width="600">

**Encoder 1**: to move the selection from block to block

**Click encoder 1 or 2**: to open the edit page for the selected block

**Encoder 2 clockwise**: to open the connections page

**Encoder 3 clockwise**: to open the bindings page

**Exit**: to leave the builder

**Add**: to open the plugin browser

**Del**: to remove the selected block

`IN1`, `IN2`, `OUT1` and `OUT2` are the audio inputs and outputs of the device. They are part
of the picture but not part of the pedalboard: they cannot be edited or removed, only wired.

A pedalboard can be wider than the screen. Keep turning encoder 1 and the view scrolls on its
own to follow the selection.

### Graph and list views

Footswitches **B** and **C** are not a single toggle: each one *names* a view, and the lit
switch tells you which one is on screen without pressing anything.

**Footswitch B**: the pedalboard as a graph, with its cables. Best for seeing how it is built.

**Footswitch C**: the same blocks as an alphabetical list, one per row. Best on large
pedalboards, where finding an effect by name beats hunting for it in the drawing.

The selection is shared: switching views leaves you on the same block.

### Removing an effect

1. Select the block with encoder 1.
2. Press **Del**. The block and the button start flashing together.
3. Press **Del** again to confirm.

Anything else you do between the two presses — turning an encoder, opening another page,
leaving the builder — cancels it and the flashing stops. This is so an effect cannot be lost
to one mistaken press.

**Del** does not appear when the selection is on `IN1`, `IN2`, `OUT1` or `OUT2`.

**If the effect sat in the middle of a chain, the chain closes back over it**: whatever fed
it is joined to whatever it fed. This happens only where the wiring leaves no room for doubt
— one effect before, one effect after, matching channels. If the effect fanned out to two
destinations, or was fed by several sources, its neighbours are left unconnected for you to
rewire: there is no right answer to guess at in those cases.

## Plugin browser

Two columns: categories on the left, the effects of the chosen category on the right. The
first two categories are `FAVORITES` (the favourites you set in the web UI) and `ALL`.

The first time it is opened the device reads the full list of installed plugins, which can
take a few seconds: a **READING PLUGIN LIST / FIRST TIME ONLY** notice is shown. It is
instant from then on.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/builder-plugin-add.png" width="600">

**Encoder 1**: to scroll the categories

**Encoder 2**: to scroll the effects

**Encoder 2 held down and turned**: to jump by initial letter

**Click encoder 2**: to open the info page for the selected effect

**Back**: to return to the graph without adding anything

**Add**: to add the selected effect

**Button 3**: to filter by signal type, `ALL` → `AUDIO` → `MIDI` → `CV`

### Adding an effect

1. Choose the category with encoder 1.
2. Scroll to the effect with encoder 2.
3. Press **Add**.

The effect is created and you are returned to the graph, with the new block already selected
and ready to wire.

### Jumping by letter

The larger categories hold hundreds of effects. Rather than scrolling through them: **hold
encoder 2 down and turn it**. Initial letters scroll in place of the rows, shown large in the
middle of the screen; release on the letter you want and the list jumps there.

Holding without turning leaves the press a normal click, and opens the info page.

### Automatic insertion

If an effect was selected on the graph when you pressed **Add**, the device **tries to insert
the new effect right after it**, taking over its cable. Adding a tremolo with a gain selected
puts the tremolo between the gain and whatever the gain was feeding, with nothing to wire by
hand.

This only happens where the situation is unambiguous: the selected block must feed exactly
one other block, that block must be fed by nothing else, the connection must be audio, and
the channels must line up. In particular:

- mono into mono, or stereo into stereo, is spliced port for port;
- a **stereo** effect between two mono ends is spliced by splitting into its inputs and
  summing its outputs again, so what reaches the far end is unchanged;
- a **mono** effect is **not** spliced into a stereo run: folding two channels into one would
  throw the difference away, and that is your decision to make.

Where the conditions are not met the effect is still added, simply unconnected.

## Plugin info

What an effect does, before you commit to it. In the header, in reverse: the name with the
shape of its inputs and outputs on the right (`A2/2` is two audio in and two audio out,
`M1/0` one MIDI in), and below it the brand and the category. The rest of the page is the
description written by the effect's author.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/builder-info.png" width="600">

**Encoder 2**: to scroll the description

**Click encoder 2**: to close and return to the list

**Back**: to close and return to the list

The `^` and `v` arrows on the right edge appear when there is more text above or below.

While the info page is open the two lists behind it are frozen: the other controls do nothing
until you close it.

## Connections

The cables in and out of the selected block, one per row. The direction is in the arrow:
`CHORUS >` is a cable coming **in** from Chorus, `> CABINET` is a cable going **out** to
Cabinet. Incoming first, then outgoing, alphabetically within each.

A row is a connection between two blocks, not a single cable: a stereo pair is one row. Which
ports are actually joined is shown in the black strip at the bottom.

The filter on button 3 decides which signal type you are looking at. You work on one type at
a time.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/builder-connections.png" width="600">

**Encoder 2**: to scroll the connections

**Encoder 2 back past the first row**: to close and return to the graph

**Encoder 3**: to scroll the cables of the selected row, shown in the bottom strip

**Click encoder 1 or 2**: to arm the connection for removal

**Back**: to step back one stage, or to close

**Add** / **Del** / **Select**: to start a connection, to remove the armed one, or to take
what is under the cursor

**Button 3**: to filter by signal type, `AUDIO` → `MIDI` → `CV`

### The bottom strip

`< OUT_L + IN_L >` names the two ports of one cable, **the feeding end first**, whichever
side of the connection you are on. When a row stands for several cables — a stereo pair, for
instance — the arrows at either end say so: turn **encoder 3** to step through them.

### Removing a connection

1. Scroll to the row with encoder 2.
2. **Click the encoder** (1 or 2). The row and the **Del** button start flashing.
3. Press **Del** to confirm.

If the row stood for several cables they are all removed together: it was one connection.

Moving the selection cancels it.

### Creating a connection

With no row armed, button 2 reads **Add**. It takes four steps, and at each one **Back**
returns to the previous one.

1. **Press Add.** The ports of the block you are starting from are listed, inputs first, then
   outputs. Move with encoder 2 and press **Select**.
2. **Choose the destination on the map.** The graph comes back, but only blocks you can
   actually reach are selectable: anything of the wrong type or already full is skipped. Move
   with encoder 2 and press **Select**.
3. **Choose the destination port** from the list with encoder 2 and press **Select**.
4. The cable is made and you are returned to the connection list, updated.

The second button reads **Select** at every one of these steps: one gesture walks the whole
of building a connection, and the encoder is only ever for moving.

The signal type and the direction are settled by the port you chose in step 1: start from an
output and you are offered only inputs, and the other way round. There is no way to build an
impossible connection.

During step 2 the destination can be chosen on the drawing or on an alphabetical list,
whichever suits: **footswitches B and C** switch between them exactly as they do over the
board itself, and the lit switch says which one is on screen.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/builder-connection-pick.png" width="600">

## Bindings

Ties a parameter of the selected effect to a knob or a footswitch, so it can be played
without going through the menus.

Two columns: the parameters of the effect on the left — the first is always `ENABLED`, the
bypass — and the places to put them on the right. Above the right column, in reverse, the
page.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/builder-bindings.png" width="600">

**Encoder 1**: to scroll the parameters

**Encoder 2**: to scroll the slots

**Encoder 3**: to change page, 1 to 8

**Back**: to return to the graph

**Add**: to bind the parameter to the selected slot

**Del**: to clear the selected slot

### Pages and slots

The device has **eight pages** of bindings: the same knob can control different things on
different pages. The three knobs also turn over in **three sub-pages**, so there are nine
knob slots — `KNOB 1 I`, `KNOB 1 II`, `KNOB 1 III` and so on — plus the two footswitches and
the pair of them together:

```
KNOB 1 I     KNOB 2 I     KNOB 3 I
KNOB 1 II    KNOB 2 II    KNOB 3 II
KNOB 1 III   KNOB 2 III   KNOB 3 III
FOOTSWITCH B     FOOTSWITCH C     FOOTSWITCH B&C
```

An **asterisk** to the right of a row means that slot, on that page, is already taken.
Changing page changes the asterisks with it.

### Binding a parameter

1. Choose the parameter with encoder 1.
2. Choose the page with encoder 3.
3. Choose the slot with encoder 2.
4. Press **Add**. The slot is marked with an asterisk.

**A parameter can hold one binding only.** Binding it elsewhere moves it: the asterisk
disappears from where it was and appears where you put it. In the same way, binding to a slot
that is already taken replaces what was there.

### Clearing a binding

1. Move the selection to the slot with the asterisk.
2. Press **Del**. The row and the button start flashing.
3. Press **Del** again to confirm.

**Del** does not appear on empty slots. Moving the selection cancels it.

## Edit plugin parameters

The controls of the selected effect, three to a page, one under each encoder.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/builder-edit.png" width="600">

**Encoder 1, 2, 3**: to change the value of the control above each

**Click encoder**: to toggle the control, where it is a switch

**Plugins**: to go back to the graph

**<** and **>**: to navigate the parameter pages

The arrows appear only when there is a page in that direction: an effect with three controls
or fewer fits one page and shows neither.

## Notes

**The builder and the web UI are the same pedalboard.** Adding an effect, pulling a cable or
binding a parameter from the device shows in the browser straight away, with no reload. The
same is true in reverse.

**Loading a pedalboard closes the builder.** If you load another pedalboard from the browser
while the device is in the builder, the device leaves it and returns to normal mode: the
board it was showing no longer exists.

**The builder does not save on its own.** As in the web UI, changes stay in the pedalboard in
memory until you save it.

# On the MOD Duo

Since **Starless 20** the MOD Duo has the builder too. It works like the one of the Duo X: the left display shows
the pedalboard, the right display what you are working on. The Duo has no buttons under the displays, so the
**two footswitches** take their place.

## Entering

Hold the **left knob** to open the settings menu, go to **CURRENT PEDALBOARD** and click **EDIT PEDALBOARD**.
**NEW PEDALBOARD**, in the same menu, replaces the current pedalboard with an empty one and opens the builder on it.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duo-builder-enter.png" width="800">

## The footswitches

At the bottom of the left display there are three labels, as on the Dwarf and the Duo X. On the Duo they are
pressed with the footswitches:

| Label | Footswitch |
|---|---|
| first (**BACK**) | press **footswitch 1** |
| second (**ADD**, **SELECT**, **BIND**) | press **footswitch 2** |
| third (**DEL**, or the signal filter **ALL** / **AUDIO** / **MIDI** / **CV**) | hold **footswitch 2** |

Where a label is missing, the footswitch does nothing on that page.

## Controls

The left knob is **knob 1**, the right knob **knob 2**. A **click** is a short press of the knob, a **hold** a long one.

| Page | Knob 1 | Knob 2 | Footswitch 1 | Footswitch 2 | Footswitch 2 held |
|---|---|---|---|---|---|
| **Pedalboard** | turn: select a block<br>click: connections<br>hold: graph / list | turn: select a parameter, or change its value while editing<br>click: edit the value, toggle a switch, fire a trigger<br>hold: bindings | leave the builder | add an effect | remove the effect (press twice) |
| **Add effect** | turn: categories | turn: effects<br>hold and turn: jump by initial letter<br>click: info | back | add the effect | filter ALL → AUDIO → MIDI → CV |
| **Effect info** | — | turn: scroll the description<br>click: close | close | — | — |
| **Connections** | turn: cables of the selected row | turn: connections (back past the first row closes)<br>click (either knob): arm the connection for removal | back | ADD a connection, DEL the armed one, SELECT in the steps of a new one | filter AUDIO → MIDI → CV |
| **Bindings** | turn: parameters<br>click: previous page | turn: slots<br>click: next page | back | bind the parameter to the slot | clear the slot (press twice) |

## Pedalboard

The graph on the left, the parameters of the selected effect on the right. Turning knob 1 moves the selection; the
parameters on the right follow it once the knob stops. When the selection is on an input, an output or nothing, the
right display shows what it is instead.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duo-builder-graph.png" width="800">

**Hold knob 1** to see the effects as an alphabetical list instead of the graph, and hold it again to go back. The
selection stays on the same effect.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duo-builder-list.png" width="800">

### Editing a parameter

Turn **knob 2** to move the cursor on the parameter, then **click knob 2**: the value is drawn in reverse and knob 2
now changes it. Click again to go back to moving the cursor. A switch (like `ENABLED`) is toggled by the click itself,
and a trigger fires.

The parameters come seven at a time: keep turning past the last row and the next ones are loaded.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duo-builder-edit.png" width="800">

## Add effect

Press **footswitch 2** (ADD): the categories on the left, the effects of the selected one on the right. Choose with
the two knobs and press **footswitch 2** again to add the effect. As on the Dwarf, it is inserted after the selected
block when the wiring leaves no doubt (see [Automatic insertion](#automatic-insertion)).

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duo-builder-plugin-add.png" width="800">

**Click knob 2** to read what the selected effect does before adding it: name, inputs and outputs (`A2/2` is two
audio in and two audio out), brand, category and description. Click again, or press footswitch 1, to close it.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duo-builder-info.png" width="800">

## Connections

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

## Bindings

Select an effect and **hold knob 2**. The parameters of the effect on the left, the places to bind them on the
right: `KNOB 1`, `KNOB 2`, `FOOTSWITCH 1`, `FOOTSWITCH 2` and the two footswitches together. An asterisk marks a slot
already taken on that page. There are eight pages: **click knob 1** or **knob 2** to go to the previous or the next
one.

Choose the parameter with knob 1, the slot with knob 2 and press **footswitch 2** (BIND). To clear a slot, hold
**footswitch 2** (DEL) twice.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duo-builder-bindings.png" width="800">

## New pedalboard

**CURRENT PEDALBOARD > NEW PEDALBOARD** asks for confirmation, because the current pedalboard is replaced and its
unsaved changes are lost. Choose **YES** with the right knob and click it: the empty pedalboard is loaded and the
builder opens on it.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/hmi/duo-builder-new-pedalboard.png" width="800">
