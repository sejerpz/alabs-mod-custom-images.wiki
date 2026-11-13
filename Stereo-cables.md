# Stereo cables

![MOD Duo: available](https://img.shields.io/badge/MOD%20Duo-available-2ea44f) ![MOD Duo X: available](https://img.shields.io/badge/MOD%20Duo%20X-available-2ea44f) ![MOD Dwarf: available](https://img.shields.io/badge/MOD%20Dwarf-available-2ea44f)

A stereo connection between two plugins is really two cables, left and right, following
almost the same path. Drawing both doubles the clutter without telling you anything you
did not already know.

Stereo pairs are now drawn as a **single cable** that splits into its two legs only at the
ends, where it has to.

![Stereo cables](/sejerpz/alabs-mod-custom-images/wiki/images/stereo-cables/stereo-cables.png)
*The merged trunk is drawn with a stripe pattern; the short legs at each end stay plain.*

---

## When a pair is merged

Two connections are merged when they run between the same two plugins and their ports form
a matching left/right pair — port names ending in `l`/`r` or `left`/`right`, in any
combination of upper and lower case, so plugins that name their ports `InputL`/`InputR` and
plugins that use `inputl`/`inputr` are both recognised.

A **swapped** pair — left going to right and right going to left — is deliberately *not*
merged. That is a deliberate wiring choice, and it stays visible as two crossing cables.

---

## Turning it off

The feature is **on by default**. To go back to one cable per channel:

**Settings → Advanced → User Interface → Merge stereo cables**

---

## Related

* Hovering a port highlights every cable touching it, which works on merged cables too.
* A merged pair is teleported as a unit — see
  [Cable teleporting](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Cable-teleporting).
