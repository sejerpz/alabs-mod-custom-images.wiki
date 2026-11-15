# Starless touch UI (experimental)

![MOD Duo: available](https://img.shields.io/badge/MOD%20Duo-available-2ea44f) ![MOD Duo X: available](https://img.shields.io/badge/MOD%20Duo%20X-available-2ea44f) ![MOD Dwarf: available](https://img.shields.io/badge/MOD%20Dwarf-available-2ea44f)

Starless touch UI is an alternative web interface for your MOD. It adapts to the screen it runs on: a desktop browser, a tablet, or a smartphone in portrait or landscape. It was written with the help of AI.

It is **experimental**: use it, play with it, and report what breaks. You can switch back to the standard interface at any time.

Starless touch UI has the same features as **Starless 19**: everything in that image is also in the touch UI, with a different look.

![Desktop, free layout](/sejerpz/alabs-mod-custom-images/wiki/images/starless-touch/desktop-free.jpg)

# Design principles

* **A clean UI.** The space belongs to the pedalboard. Commands live in a small dock at the bottom and in the title at the top right. There are no fixed toolbars.
* **A pedalboard organized on a grid.** Plugins sit in grid cells and cables run along the rows. You can read the board, and touch it, even on a small screen.
* **The grid is optional on desktop.** With a mouse you can keep the classic free layout. On touch screens the grid is always on.
* **A focus view on tablet and smartphone.** Tap a plugin to work on it alone, in a simplified editor.
* **A full screen mode for the performance view**, for playing live.

# Installing it

You need **Starless 19** or newer.

1. Download the interface as a zip from GitHub: [feature/starless-touch.zip](https://github.com/sejerpz/mod-ui/archive/refs/heads/feature/starless-touch.zip). Do not unpack it.
2. In the MOD web interface, open **Settings › Developer**. Scroll down to **User interfaces (EXPERIMENTAL)**.
3. Type a name, for example `starless-touch`. Choose the zip, or drop it on the section, and press **Install**.
4. Select **starless-touch** in the list and confirm. The web interface restarts: reload the page.

![User interfaces in Settings](/sejerpz/alabs-mod-custom-images/wiki/images/starless-touch/settings-user-interfaces.png)

To go back to the standard interface, open **Menu › Settings › Developer** and select **Default**.

To update the touch UI, download the zip again and install it under the same name. The new version replaces the old one.

> An installed interface is a full copy of the web interface. A future MOD OS or Starless update can break it. If that happens, select **Default** and install an updated zip.

# The board

## Desktop

On desktop the dock sits at the bottom of the board. The title at the top right holds the pedalboard name, Share, and the **grid switch**.

With the grid switch off, you keep the free layout of the standard interface. With the grid switch on, plugins snap to the grid and cables follow its rows. Switch it off again and the plugins go back to where they were:

![Desktop, switching between the free and the grid layout](/sejerpz/alabs-mod-custom-images/wiki/images/starless-touch/desktop-grid-switch.gif)

## Tablet and smartphone

On a touch screen the board is always on the grid. Drag with one finger to move around the board, and pinch to zoom. The dock shows the commands that fit the screen. The rest are in **Menu**.

![Tablet, edit](/sejerpz/alabs-mod-custom-images/wiki/images/starless-touch/tablet-edit.jpg)

![Smartphone in landscape, edit](/sejerpz/alabs-mod-custom-images/wiki/images/starless-touch/phone-landscape-edit.jpg)

**Add Plugin** opens the plugin library. Tap a plugin to add it, or long press it for its information. Then choose a free cell of the grid. New plugins are wired automatically when possible.

![Adding a plugin on a tablet](/sejerpz/alabs-mod-custom-images/wiki/images/starless-touch/add-plugin.gif)

# Focus view

On the grid, tap a plugin to open its **focus view**. The plugin fills the screen and you can use its controls at a comfortable size.

* **From** (left) lists the plugins and inputs cabled into the plugin. **To** (right) lists the plugins and outputs it is cabled to. Tap one to move the focus view to it.
* **Disconnect** unplugs a whole side. Long press it to choose the cables to unplug one by one. In this list the cables are grouped by the plugin at the other end.
* Double tap the plugin to open its settings.
* The dock shows the plugin's own actions: **Board** (back to the whole board), **Info**, **A/B**, **Bindings**, **Settings** and **Remove**.

![Editing parameters in the focus view](/sejerpz/alabs-mod-custom-images/wiki/images/starless-touch/focus-view-edit.gif)

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/starless-touch/phone-focus.png" width="300" alt="Focus view on a smartphone">

![Focus view on a tablet](/sejerpz/alabs-mod-custom-images/wiki/images/starless-touch/tablet-focus.png)

# Performance view (Live)

The [performance view](Performance-view) is the **Live** side of the Edit | Live switch in the dock. The carousel at the bottom lists Snapshots and the plugins of the board. Swipe it, or tap an item, to bring it up. Tap or double tap the plugin to flip between its own face and its controls.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/starless-touch/phone-live.png" width="300" alt="Live on a smartphone">

![Live on a tablet](/sejerpz/alabs-mod-custom-images/wiki/images/starless-touch/tablet-live.png)

## Full screen

The button next to the pedalboard name switches Live to **full screen**. The dock and the carousel go away and the plugin takes the whole screen.

* At the top left a small strip shows the current plugin: its thumbnail, its name, and its position (for example 4/6).
* To change plugin, tap the arrows, or swipe horizontally on the strip or on the title. In landscape you can swipe anywhere on the band at the top.
* Double tap the strip to flip the plugin.
* The first time, a hint shows where to swipe.
* To leave full screen, press the button again. On desktop you can also press **Esc**.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/starless-touch/live-flip.gif" width="300" alt="Full screen: swiping the strip, flipping to the controls and scrolling them">

![Full screen on a smartphone in landscape](/sejerpz/alabs-mod-custom-images/wiki/images/starless-touch/phone-landscape-fullscreen.png)

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/starless-touch/phone-fullscreen.png" width="300" alt="Full screen on a smartphone">

![Full screen on a tablet](/sejerpz/alabs-mod-custom-images/wiki/images/starless-touch/tablet-fullscreen.png)

# Feedback

Starless touch UI is experimental. Please report problems and ideas on the forum thread, and name your device and browser. Screenshots help.

The source is the [`feature/starless-touch`](https://github.com/sejerpz/mod-ui/tree/feature/starless-touch) branch of [sejerpz/mod-ui](https://github.com/sejerpz/mod-ui).
