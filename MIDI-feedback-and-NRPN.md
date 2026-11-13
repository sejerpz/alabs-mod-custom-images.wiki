# MIDI feedback and NRPN

![MOD Duo: available](https://img.shields.io/badge/MOD%20Duo-available-2ea44f) ![MOD Duo X: available](https://img.shields.io/badge/MOD%20Duo%20X-available-2ea44f) ![MOD Dwarf: available](https://img.shields.io/badge/MOD%20Dwarf-available-2ea44f)

Three options for people who play the device with a MIDI controller:

- **MIDI feedback**: when a parameter bound to MIDI changes on the device, the device sends the new value back
  to the controller, so its knobs, faders and LEDs stay in step
- **MIDI feedback sync**: keeps several MIDI controllers in sync with each other
- **NRPN**: bind parameters to NRPN messages, with 14 bit parameter numbers, in addition to the usual CC

Contributed by Andrew Capon.

---

## Where to find them

Open the web interface, click the settings icon in the bottom bar (**Go to settings screen**), or open
`http://<device address>/settings`, then select the **Advanced** tab. The options are in the
**Midi Controllers** section.

They are all **off by default**. A change applies immediately, and is remembered after a reboot.

![Midi Controllers settings](/sejerpz/alabs-mod-custom-images/wiki/images/midi/midi-controllers.png)

---

## Enable Midi feedback

When a parameter has a MIDI binding and you change it on the device, for example with a knob, a footswitch, a
snapshot or the web interface, the device sends the new value out on MIDI. A controller with motorised faders,
LED rings or a display shows the real value, instead of the last one it sent.

## Enable Midi feedback sync

Can be checked only when **Midi feedback** is on.

With it, the MIDI messages that the device receives for a bound parameter are also sent out again. It is a
rare option, only used to keep more MIDI controllers in sync with each other.

> **Only enable it if you are sure there is no MIDI loop**: a controller that sends back what it receives would
> make the messages go round forever. If in doubt, leave it off.

Turning **Midi feedback** off also turns **Midi feedback sync** off.

## Enable Midi NRPN support

NRPN (Non-Registered Parameter Number) messages address a parameter with a 14 bit number, made of two CCs: many
synthesizers and some controllers use them for a finer resolution or for more than 128 parameters.

With the option on, MIDI learn also recognises NRPN messages. An NRPN binding is shown with its number and
its two bytes, for example `NRPN #1234(9/82)` (MSB 9, LSB 82).

> With NRPN enabled, **CC 6, 38, 98 and 99 cannot be used as ordinary CCs**: they are the messages NRPN is made of.

---

## Quick reference

| Option | Default | What it does |
|---|---|---|
| Enable Midi feedback | off | Sends the value of MIDI bound parameters when they change on the device |
| Enable Midi feedback sync | off | Also sends out the bound MIDI messages received, to keep several controllers in sync |
| Enable Midi NRPN support | off | Lets parameters be bound to NRPN messages; CC 6, 38, 98, 99 are reserved |
