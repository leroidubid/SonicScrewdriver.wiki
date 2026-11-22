# Remap media keys

No media keys on your keyboard (compact keyboards, laptops where they sit behind `Fn`)? Choose which physical key acts as each media key.

Open **Settings, Shortcuts tab, Media keys card**. There is one row per action. Click the box, then press the key. **Clear** empties it.

| Row | Default |
|---|---|
| Volume up | none |
| Volume down | none |
| Mute | none |
| Play / Pause | none |
| Next track | none |
| Previous track | none |

## Allowed keys

F1 to F24, Pause, Scroll Lock, Insert, Home, End, Page Up, Page Down and the numpad keys. Typing keys (letters, digits, Space, arrows, Enter) are refused so you can still write text. A key can serve one action only, and an action has one key.

## How a remapped key behaves

It works exactly like the real media key.

- With a modifier you bound in [Shortcuts](Shortcuts), it runs that shortcut. `Shift + F11` turns down the app bound to Shift.
- With no modifier, or an unbound combination, the app sends the real media key to Windows. A bare `F11` set as Vol− lowers the master volume.
- Volume keys repeat while held. Mute, Play/Pause, Next and Previous act once per press.

## Costs

- A remapped key loses its usual job while the app runs. For example F12 no longer opens the browser developer tools.
- Remapping uses the keyboard hook. It is off in [competitive mode](Competitive-mode), where the key goes back to its normal job.
- The hook only looks at the six media keys and the keys you remapped.

The tray tooltip and menu list your remaps ("Keys: F10 Mute, F11 Vol−").

## Example

Set F10 to Mute, F11 to Volume down, F12 to Volume up. `Ctrl + F12` raises the foreground app by the step of the Ctrl row. `F12` alone raises the master volume.
