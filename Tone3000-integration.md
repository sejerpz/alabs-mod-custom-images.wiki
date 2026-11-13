# TONE3000 integration

![MOD Duo: available](https://img.shields.io/badge/MOD%20Duo-available-2ea44f) ![MOD Duo X: available](https://img.shields.io/badge/MOD%20Duo%20X-available-2ea44f) ![MOD Dwarf: available](https://img.shields.io/badge/MOD%20Dwarf-available-2ea44f)

Starless has partnered with **TONE3000** to give you access to a large library of
Neural Amp Modeler (NAM) captures and impulse responses of real analog gear, created
by a community of musicians.

The integration is built into the plugin settings window: you browse the TONE3000
catalogue, pick a tone, and the models are downloaded straight into your device's user
files and selected in the plugin — no manual download, no file transfer, no reboot.

---

## Which plugins can use it

The TONE3000 button appears on any plugin parameter that takes one of these file types:

| File type | Typical plugin | Where the files are stored |
|---|---|---|
| `nammodel` | Neural Amp Modeler loaders | `/user-files/NAM Models` |
| `aidadspmodel` | Aida DSP model loaders | `/user-files/Aida DSP Models` |
| `cabsim` | Cabinet simulators / cab loaders | `/user-files/Speaker Cabinets IRs` |
| `ir` | Reverb / space IR loaders | `/user-files/Reverb IRs` |

The gear categories offered by the TONE3000 browser follow the parameter: a NAM or Aida
loader searches amps, amp+cab, pedals and outboard, a cabinet loader searches cabinets,
and an IR loader searches spaces.

---

## How to use it

### 1. Open the tone browser

Open the plugin settings window and look at the file parameter you want to load. There
are two equivalent ways in:

* the **TONE3000 logo button** in the toolbar above the file list, or
* the **Browse tones** entry inside the file list itself, marked with the TONE3000 logo.

### 2. Sign in

The first time you use the feature a welcome window explains the partnership and takes
you to the TONE3000 sign-in. Authentication happens on `tone3000.com` in a separate
window — your credentials are never typed into the MOD interface.

The session is remembered for as long as the browser tab is open, so you will not be
asked again while you keep working on the same pedalboard.

### 3. Pick a tone

The TONE3000 window opens on the catalogue, already filtered to the gear that fits the
parameter you started from. Preview is enabled, so you can listen before committing.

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

Alongside each downloaded model a small metadata file is written, recording that the file
came from TONE3000 together with its tone and model id.

Since the files are ordinary user files, they can also be renamed, moved between folders
or deleted from the file manager as usual.

---

## Notes

> **A TONE3000 API key must be configured on the device.** Images shipped with a system
> key work out of the box; if no key is available the welcome window says so and the
> integration stays disabled. A personal key can be set through the `t3k-api-key`
> preference.

* Downloads use the device's network connection — the Dwarf must be online.
* Only the tone's model files are downloaded; the tone stays in your TONE3000 account and
  can be fetched again on another device at any time.
