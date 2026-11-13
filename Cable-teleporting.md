# Cable teleporting

![MOD Duo: available](https://img.shields.io/badge/MOD%20Duo-available-2ea44f) ![MOD Duo X: available](https://img.shields.io/badge/MOD%20Duo%20X-available-2ea44f) ![MOD Dwarf: available](https://img.shields.io/badge/MOD%20Dwarf-available-2ea44f)

On a large pedalboard a few long cables crossing the whole canvas make everything else
harder to read. **Cable teleporting** lets you cut any cable in two: the connection stays
exactly as it was, but instead of one long wire you get a short stub with a label at each
end.

![Cable teleporting](/sejerpz/alabs-mod-custom-images/wiki/images/cable-teleport/cable-teleport.png)
*The reverb's outputs leave through labelled stubs and arrive at the mixer, with no cable drawn across the board.*

---

## How to use it

### Split a cable

Hover the mouse over a jack and press **`s`**.

The cable is replaced by a short stub ending in a label box, and a matching box appears at
the other end. A default name is generated from the plugin and the port it leaves from
(`TAL-Reverb-II Out L`), made unique automatically if that name is already taken.

### Put it back

Hover the same jack and press **`s`** again. The cable is drawn as a normal wire once more,
and the name you gave it is remembered in case you split it again later.

### Rename a teleport

Click the label box **at the starting point** — the output side — and type. Names must be
unique across the pedalboard, since the name is what identifies the teleport. Clearing the
box removes the teleport and restores the cable.

| Action | Result |
|---|---|
| Hover a jack + `s` | Splits that cable into a teleport, or restores it if already split |
| Click the label on the output side | Rename the teleport |
| Clear the label | Removes the teleport, cable comes back |

The same is in the [port menu](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Port-menu): right-click a
jack and choose **Split cable** or **Join cable**.

---

## Things worth knowing

* **Stereo pairs travel together.** If a connection is drawn as a
  [stereo cable](https://github.com/sejerpz/alabs-mod-custom-images/wiki/Stereo-cables),
  pressing `s` teleports both legs, and restoring one restores both — a half-teleported
  pair is never left behind.
* **The key is ignored where it would get in the way**: while you are typing in any text
  field, while a cable is being dragged, and while a modifier key is held. Holding `s` down
  does not repeat.
* **Teleports are saved with the pedalboard**, names included, and come back when it is
  loaded. A pedalboard whose teleport data is unreadable simply loads with normal cables —
  it never fails to load.

---

## Label size

Label boxes are drawn at a fixed size that may be too small on a big screen or too
intrusive on a small one.

**Settings → Advanced → User Interface → Teleport label size** is a slider from `0.6x` to
`2.0x` that scales them.
