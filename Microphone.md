# Microphone

A shortcut mutes and unmutes the default microphone. The mixer can also show the microphone.

Open **Settings, Audio tab, Microphone card**.

| Field | Meaning | Default | Allowed |
|---|---|---|---|
| Shortcut | Key combination that mutes or unmutes the default microphone. **Clear** empties it. | none | Modifier(s) plus a key, not used by another shortcut. |
| Show the microphone in the mixer | Adds a row at the bottom of the mixer: "Microphone: (name)", a mute button, a slider and the level. | off | |

"Default microphone" is the default capture device of Windows.

## What happens

- The shortcut toggles the mute and shows "Microphone muted" or "Microphone unmuted" on the overlay.
- The tray icon turns grey while the microphone is muted.
- The mixer row follows the microphone and lets you change its volume and mute. It appears only if a microphone is plugged in.
- The command `--mic-mute` does the same as the shortcut. See [Command line](Command-line).

## When it runs

The app follows the microphone through Windows notifications, with no polling, only while a shortcut is set or the mixer row is on. Otherwise nothing is opened.

## Competitive mode

All of it is off in [competitive mode](Competitive-mode): the shortcut, the grey icon and the mixer row. If the app had muted the microphone, it unmutes it when the mode starts, so you are not left muted with no way back. A microphone muted by Windows or a headset button is never touched.

## Example

Set `Ctrl+Alt+M`, tick the mixer option. Press `Ctrl+Alt+M` to mute: the icon goes grey. Press again to unmute.
