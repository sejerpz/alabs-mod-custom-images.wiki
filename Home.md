# Welcome to the MOD aLabs Custom Firmware Wiki

This wiki collects resources and notes about the **aLabs custom images** (Starless) for the MOD Dwarf, the MOD Duo X and the MOD Duo.  
The goal of this project is to extend the standard firmware with additional features and improvements, while keeping full compatibility with the official release.  

## What’s Inside

These custom images introduce several enhancements, including for example:

- Starless touch UI (experimental): an alternative web interface for desktop, tablet and smartphone, with a grid board, a focus view and a full screen Live view
- TONE3000 integration: browse and download NAM captures, cabinet and reverb IRs straight into the plugin that loads them
- Port groups support in mod-ui settings
- A new **performance view**
- More flexible **snapshot parameter control**  
- An on-device **pedalboard builder**: add, wire, bind, remove effects and change parameters from the Dwarf, the Duo X or the Duo without a PC
- AB Compare 
- Pedalboard global bindings overview 
- Presets assignment selection
- Per effect audio monitor levels
- Folders in plugin file selectors: navigate your models by directory instead of scrolling one flat list
- Cable teleporting: cut a long cable in two and give it a name, instead of drawing it across the whole board
- Plugin CPU monitor: per-plugin CPU usage, and which plugins actually sit on the critical path
- Stereo cables: a matched left/right pair is drawn as one cable for less visual clutter
- Canvas auto-sizing and mouse-wheel zoom: the canvas grows and shrinks with its contents, and the wheel zooms
- Multiple plugin selection: marquee-select a group of plugins, then move or delete them together
- Display widgets: plugins draw on the device display, in the areas you choose
- Port menu: right-click a jack to split, join or disconnect its cables, or toggle its VU meter
- Quick help: click Help, then any element of the constructor to read what it does
- MIDI feedback and NRPN: keep your MIDI controllers in step with the device, and bind parameters to NRPN messages
- Send feedback: a report for the forum, with the system details already filled in
- New pedalboard from the device: start from scratch and build it with the on-device builder
- Footswitch tone browser (MOD Duo): hold a footswitch to change pedalboard, snapshot or bank with your feet

## Device support

The Starless images are built for the **MOD Duo**, the **MOD Duo X** and the **MOD Dwarf**.
At the top of every feature page, a badge for each device tells you where the feature is available:

| Badge | Meaning |
|---|---|
| ![MOD Dwarf: available](https://img.shields.io/badge/MOD%20Dwarf-available-2ea44f) | the feature is in the Starless image of the device |
| ![MOD Duo: in development](https://img.shields.io/badge/MOD%20Duo-in%20development-orange) | the feature is being developed for the device, it is not in the image yet |
| ![MOD Duo: not available](https://img.shields.io/badge/MOD%20Duo-not%20available-lightgrey) | the feature is not available on the device |
| ![MOD Dwarf: in standard firmware](https://img.shields.io/badge/MOD%20Dwarf-in%20standard%20firmware-blueviolet) | the device has the feature in the standard MOD firmware: Starless does not add it (`standard` in the table below) |

The features of the web interface are the same on every device. The features of the device screen
(the on-device builder, the device settings, the crash screen, the Wi-Fi page, the display widgets, the footswitch
browser) need the
Starless controller firmware, included in the images of all three devices since Starless 19. The MOD Duo has the
on-device builder, the display widgets and the footswitch tone browser since Starless 20.

| Feature | MOD Duo | MOD Duo X | MOD Dwarf |
|---|:---:|:---:|:---:|
| [AB Compare](https://github.com/sejerpz/alabs-mod-custom-images/wiki/AB-Compare-for-Pedalboard-Parameter-Tweaking) | ✔ | ✔ | ✔ |
| [Bindings overview](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Bindings-overview) | ✔ | ✔ | ✔ |
| [CRASH Screen](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Dwarf-controller-crash-screen) | ✔ | ✔ | ✔ |
| [Developer mode](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Developer-mode-features) | ✔ | ✔ | ✔ |
| [Diagnostics report](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Diagnostics) | - | - | ✔ |
| [Display widgets](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Display-widgets) | ✔ | ✔ | ✔ |
| [Footswitch tone browser](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Footswitch-tone-browser) | ✔ | standard | standard |
| [MIDI feedback & NRPN](https://github.com/sejerpz/alabs-mod-custom-images/wiki/MIDI-feedback-and-NRPN) | ✔ | ✔ | ✔ |
| [On device edit](https://github.com/sejerpz/alabs-mod-custom-images/wiki/On-device-pedalboard-edit) | ✔ | ✔ | ✔ |
| [Pedalboard editor improvements](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Pedalboard-editor-improvements) | ✔ | ✔ | ✔ |
| [Per effect output level monitor](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Per-Effect-Ouput-Level-Monitor) | ✔ | ✔ | ✔ |
| [Performance view](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Performance-view) | ✔ | ✔ | ✔ |
| [Plugin CPU monitor](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Plugin-CPU-monitor) | ✔ | ✔ | ✔ |
| [Plugin file browser](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Plugin-file-browser) | ✔ | ✔ | ✔ |
| [Port groups](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Plugin-UI-port-grouping) | ✔ | ✔ | ✔ |
| [Presets binding assign](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Presets-bindings-selection) | ✔ | ✔ | ✔ |
| [Quick help](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Quick-help) | ✔ | ✔ | ✔ |
| [Send feedback](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Send-feedback) | ✔ | ✔ | ✔ |
| [Snapshot parameters config](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Snapshots-parameters-configuration) | ✔ | ✔ | ✔ |
| [Starless touch UI (experimental)](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Starless-touch-UI) | ✔ | ✔ | ✔ |
| [System Settings](https://github.com/sejerpz/alabs-mod-custom-images/wiki/System-Settings) | ✔ | ✔ | ✔ |
| [TONE3000 integration](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Tone3000-integration) | ✔ | ✔ | ✔ |
| [Wi-Fi](https://github.com/sejerpz/alabs-mod-custom-images/wiki/WiFi) | ✔ | ✔ | ✔ |
