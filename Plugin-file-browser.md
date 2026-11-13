# Folders in plugin file selectors

![MOD Duo: available](https://img.shields.io/badge/MOD%20Duo-available-2ea44f) ![MOD Duo X: available](https://img.shields.io/badge/MOD%20Duo%20X-available-2ea44f) ![MOD Dwarf: available](https://img.shields.io/badge/MOD%20Dwarf-available-2ea44f)

Plugins that load files — NAM captures, cabinet and reverb IRs, audio loops, SFZ
instruments — used to show every file in one flat list. Once you own more than a handful
of models that list becomes unusable.

The file selector now understands the folder structure of your user files, so you can
organise models in directories and browse them from the plugin.

---

## What the list shows

The list is ordered so that the things you navigate with come first:

1. **Folders**, sorted by name, each with a folder icon
2. **Your files** in the current folder, each with a user-file icon
3. The plugin's **default value**, if it has one
4. **Special entries**, such as *Browse tones* for
   [TONE3000](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Tone3000-integration)

---

## Navigating

| Action | Result |
|---|---|
| Click a folder | Enters it — the list now shows that folder's contents |
| Click the open folder at the top of the list | Goes back up one level |
| Click a file | Selects it as the parameter value, as before |

The folder you are inside stays visible at the top of the list, marked with an *up* arrow,
so it doubles as the way back out. There is no separate ".." entry to hunt for.

When the plugin settings window is opened, the list opens on the folder containing the
value that is currently loaded, rather than at the root — so a model buried two folders
deep is still one glance away.

---

## Where the folders come from

Any subdirectory you create under the relevant user-files folder shows up here. The most
common way to end up with folders is the
[TONE3000 integration](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Tone3000-integration),
which puts every multi-model tone in a folder of its own, but folders you create yourself
work exactly the same way.
