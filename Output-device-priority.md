# Output device priority

An ordered list of devices (headset, then speakers, then monitor). When devices come and go, the default output becomes the first device of the list that is plugged in.

Open **Settings, Audio tab, Output device priority card**.

| Field | Meaning | Default | Allowed |
|---|---|---|---|
| Choose the default output from this list | The switch. | off | With the switch on, the list needs at least one device. |
| List | Devices from most to least wanted, numbered. Buttons: move up, move down, remove. An unplugged device shows "(not plugged in)". | empty | Each device once |
| Device box + **+ Add device** | Adds a plugged-in device that is not yet in the list. | | |

This list is separate from the [output device cycle](Shortcuts#the-output-device-cycle).

## When it runs

The list is evaluated when devices are plugged in or removed (after a 500 ms delay) and once when the observer starts (each time you save, or when competitive mode ends). It acts only when the first plugged-in device of the list changes:

- An output you pick by hand is kept until that first device changes.
- A change of the default made by something else is not fought.
- When it switches, the overlay shows the device name and "Default output (priority list)".

Saving the settings with the switch on counts as a first evaluation: the default can switch to the top plugged-in device right away.

## Competitive mode

Off in [competitive mode](Competitive-mode); the card is greyed out.

## Example

List: 1. Headset, 2. Speakers. You unplug the headset: the default becomes Speakers. You plug the headset in: the default becomes the Headset again.
