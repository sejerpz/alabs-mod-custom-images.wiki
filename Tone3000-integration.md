# TONE3000 integration

![MOD Duo: available](https://img.shields.io/badge/MOD%20Duo-available-2ea44f) ![MOD Duo X: available](https://img.shields.io/badge/MOD%20Duo%20X-available-2ea44f) ![MOD Dwarf: available](https://img.shields.io/badge/MOD%20Dwarf-available-2ea44f)

MOD Audio brings **TONE3000** to your device, an integration made possible by Starless:
a large library of Neural Amp Modeler (NAM) captures and impulse responses of real analog
gear, created by a community of musicians.

The integration is built into the plugin settings window: you browse the TONE3000
catalogue, pick a tone, and the models are downloaded straight into your device's user
files and selected in the plugin — no manual download, no file transfer, no reboot.

---

## Which plugins can use it

The TONE3000 button appears on any plugin parameter that takes one of these file types:

| File type | Typical plugin | Where the files are stored |
|---|---|---|
| `nammodel` | Neural Amp Modeler loaders | `/user-files/NAM Models` |
| `cabsim` | Cabinet simulators / cab loaders | `/user-files/Speaker Cabinets IRs` |
| `ir` | Reverb / space IR loaders | `/user-files/Reverb IRs` |

AIDA-X loaders get no TONE3000 button: TONE3000 has no models they can load.

The TONE3000 browser shows only the files the parameter can load: NAM captures for a NAM
loader, IRs for a cabinet or IR loader. The gear filters stay free, so you can narrow the
list yourself, for example to amp heads or pedals only.

---

## How to use it

### 1. Open the tone browser

Open the plugin settings window and look at the file parameter you want to load. There
are two equivalent ways in:

* the **TONE3000 logo button** in the toolbar above the file list, or
* the **Browse tones** entry inside the file list itself, marked with the TONE3000 logo.

### 2. Sign in

The first time you use the feature a welcome window introduces TONE3000 and takes you to
the TONE3000 sign-in.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/t3k/welcome.png" width="500">

Authentication happens on `tone3000.com` in a separate
window — your credentials are never typed into the MOD interface.

The session is remembered for as long as the browser tab is open, so you will not be
asked again while you keep working on the same pedalboard.

### 3. Pick a tone

The TONE3000 window opens on the catalogue, already filtered to the files the parameter
you started from can load. Preview is enabled, so you can listen before committing.

Select a tone and the window switches to a download page showing the tone title, its
author and the artwork, with a progress indicator while the models are fetched.

### 4. The models land in the plugin

When the download finishes the window closes on its own, the plugin's file list is
refreshed and the new model is selected — ready to play.

---

## Where the files end up

* A tone with a **single model** is saved directly in the file type's folder, named after
  the tone.
* A tone with **several models** gets its own subfolder, named after the tone, with one
  file per model inside it. Those subfolders are what the
  [file selector folder navigation](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Plugin-file-browser)
  is for.

Nothing is ever overwritten: if a folder or a file with the same name already exists, a
numeric suffix is added (`VOX AC 30 01`, `VOX AC 30 02`, …).

Alongside the download a small metadata file is written (`<file>.t3k` next to a single
file, `metadata.t3k` inside the folder of a tone): it records the tone the files come from,
its author, gear type, format and license, and the models. The file lists never show it.

Since the files are ordinary user files, they can also be renamed, moved between folders
or deleted from the file manager as usual.

---

## Downloaded tones in the file lists

![MOD Duo: available](https://img.shields.io/badge/MOD%20Duo-available-2ea44f) ![MOD Duo X: available](https://img.shields.io/badge/MOD%20Duo%20X-available-2ea44f) ![MOD Dwarf: available](https://img.shields.io/badge/MOD%20Dwarf-available-2ea44f) ![Since Starless 20](https://img.shields.io/badge/since-Starless%2020-007ec6)

The files downloaded from TONE3000 are easy to tell apart from your own:

* in place of the file icon, the **gear type** of the tone:

  | Icon | Gear type |
  |:---:|---|
  | <img src="/sejerpz/alabs-mod-custom-images/wiki/images/t3k/gear/amp.png" height="20"> | amp |
  | <img src="/sejerpz/alabs-mod-custom-images/wiki/images/t3k/gear/amp-cab.png" height="20"> | amp + cab |
  | <img src="/sejerpz/alabs-mod-custom-images/wiki/images/t3k/gear/pedal.png" height="20"> | pedal |
  | <img src="/sejerpz/alabs-mod-custom-images/wiki/images/t3k/gear/cab.png" height="20"> | cab (IR) |
  | <img src="/sejerpz/alabs-mod-custom-images/wiki/images/t3k/gear/outboard.png" height="20"> | outboard |
  | <img src="/sejerpz/alabs-mod-custom-images/wiki/images/t3k/gear/space.png" height="20"> | space |
  | <img src="/sejerpz/alabs-mod-custom-images/wiki/images/t3k/gear/experimental.png" height="20"> | experimental |

* on the right, the **T3K mark**;
* the tooltip says it too: `Cab · IR · T3K: Starless 1x12 Greenback.wav`.

> [!IMPORTANT]
> **Tones downloaded with Starless 18 or earlier have no metadata**: they show neither the
> gear icon nor the T3K mark, and have no tone details. Download them again from TONE3000
> to get them.

A tone with several models keeps the folder icon, since that is what you open, and has the
T3K mark too.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/t3k/file-list.png" width="500">

Inside the folder of a tone, every model has its gear icon and the T3K mark:

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/t3k/tone-folder.png" width="500">

### Tone details

Click the **T3K mark** to see the tone the file comes from: its picture, title, gear type
and format, its author, the description and the license, and the **models** of the tone,
with the current one highlighted. Click a model to load it in the plugin.
**Open on TONE3000** opens the page of the tone.

<img src="/sejerpz/alabs-mod-custom-images/wiki/images/t3k/tone-details.png" width="480">

The details come from the metadata saved with the download, so the window opens without
a network connection. Tones downloaded with Starless 18 or earlier have no metadata, and
show neither the gear icon nor the T3K mark: download them again.

---

## Notes

> **A TONE3000 API key must be configured on the device.** Images shipped with a system
> key work out of the box; if no key is available the welcome window says so and the
> integration stays disabled. A personal key can be set through the `t3k-api-key`
> preference.

* Downloads use the device's network connection: the device must be online.
* Only the tone's model files are downloaded; the tone stays in your TONE3000 account and
  can be fetched again on another device at any time.
