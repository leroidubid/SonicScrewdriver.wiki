# Free shortcuts

A free shortcut is any key combination (at least one of Ctrl, Alt, Shift or Win, plus a key), for example `Ctrl + Alt + F8`. You choose its action, target and step. It does not need a media key.

Open **Settings, Shortcuts tab, Free shortcuts card**. Each row has five parts:

| Part | Meaning | Default | Allowed |
|---|---|---|---|
| Key box | The combination. Click it, then press the combination. | empty | One or more of Ctrl, Alt, Shift, Win, plus one named key. |
| Action | What it does. | Volume up | Volume up, Volume down, Mute, Play / Pause, Next track, Previous track |
| Target | What it controls. | Foreground app | "Foreground app", "Output device", or an exe name such as `spotify.exe` |
| Step (%) | Volume change per press. | 5 | 1 to 50 |
| Bin button | Removes the row. | | |

Use **+ Add free shortcut** to add a row. Actions and targets work as in [Shortcuts](Shortcuts#what-each-key-does).

## Which keys

Letters, digits, F1 to F24, numpad keys, arrows, Home, End, Page Up/Down, Insert, Delete, Space, Enter, Tab, Escape, Backspace, Print Screen, Pause, Scroll Lock and the punctuation keys. `Tab` and `Escape` without Ctrl, Alt or Win keep their normal job while you record, so you can leave the box.

## How it works

Free shortcuts use the Windows `RegisterHotKey` function. Windows matches the combination itself and tells the app. There is no extra keyboard hook. The keys of a combination are taken from other programs only while it is registered.

## Refusals

The window refuses a combination and explains why when:

- it has no modifier, or the key is not usable;
- another free shortcut, the competitive mode shortcut, or the shortcut of a profile, Mute everything or the microphone already uses it;
- Windows or another program already owns it.

If a saved combination later cannot be registered (a program grabbed it first), a tray notification says so and the rest keeps working.

## Competitive mode

Free shortcuts are unregistered while [competitive mode](Competitive-mode) is on and come back when it ends.

## Example

Record `Ctrl + Alt + F8`, action Mute, target `discord.exe`. Pressing it mutes or unmutes Discord from any window.
