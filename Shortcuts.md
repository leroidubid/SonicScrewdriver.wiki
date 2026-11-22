# Shortcuts

A shortcut is a **modifier combination** bound to a **target**. The same combination works with all six media keys: Vol+, Vol−, Mute, Play/Pause, Next, Previous.

![Settings, Shortcuts tab](https://raw.githubusercontent.com/leroidubid/SonicScrewdriver/main/docs/settings-shortcuts.png)

Open **Settings, Shortcuts tab, Shortcuts card**. Each row has:

| Field | Meaning | Default | Allowed |
|---|---|---|---|
| Ctrl, Shift, Alt, Win chips | The modifiers to hold. | none | At least one. Each combination can be used once. |
| Target | What the shortcut controls. | Foreground app | "Foreground app", "Output device", or an exe name such as `spotify.exe`. The box lists running apps as "Name (exe)". |
| Step (%) | Volume change per key press. | 5 | 1 to 50 |

Use **+ Add shortcut** to add a row and the bin button to remove one. A new install has one row: `Ctrl` on the foreground app, step 5.

Matching is exact. A shortcut bound to `Ctrl` does not fire for `Ctrl + Shift`.

## Pass-through

A media key pressed with no modifier, or with a combination you did not bind, behaves normally in Windows. Sonic Screwdriver only acts on bound combinations.

## Targets

**A specific app.** The exe name is not case sensitive, and `.exe` is added if you leave it out. The app needs an audio session, which it gets once it plays sound.

**The foreground app.** The app that owns the window in front when you press the key. For Store apps hosted by `ApplicationFrameHost`, the real app behind the window is used. If no app can be found, or it has no audio session, the display says "No sound control".

**Output devices.** See below.

## What each key does

| Key | On an app or the foreground app | On output devices |
|---|---|---|
| Vol+ / Vol− | Changes the app volume by the step (held keys repeat). A muted app is unmuted. The [maximum volume](Maximum-volume) applies. | Switches the default output to the next or previous device of the cycle. |
| Mute | Toggles the app's mute. | Toggles the mute of the default output device. |
| Play/Pause, Next, Previous | Sent to the app through Windows media controls. | Only shows the current default output. |

Play/Pause, Next and Previous only reach apps that register with Windows media controls (Spotify, browsers, most players). Otherwise the display says "media control unavailable". If a browser has several media sessions, the one that is playing is used.

### The output device cycle

**Settings, Shortcuts tab, Output devices in the cycle** lists your active output devices with a tick each. All ticked (the default) means every device, including ones plugged in later. Untick a device to leave it out. At least one must stay ticked. The cycle wraps around.

## Details

- Alt and Win are masked, so the shortcut does not open a menu bar or the Start menu.
- One press is one decision: releasing a modifier while the key is held does not split it.
- Shortcuts are off in [competitive mode](Competitive-mode).
- When an administrator window has focus, Windows does not pass keys to a normal app. See [FAQ and troubleshooting](FAQ-and-troubleshooting).

## Three examples

**1. Default: `Ctrl + Vol+` on the foreground app, step 5.** You watch a video in a browser at 40 %. Press `Ctrl + Vol+` twice. The browser goes to 50 %. The overlay shows the browser name and "50 %". Other apps and the master volume do not change.

**2. Spotify on `Shift`, step 10.** Add a row: Shift, target `spotify.exe`, step 10. While a game is full screen, press `Shift + Vol−`. Spotify goes from 60 to 50. The game keeps its volume. `Shift + Play/Pause` pauses Spotify.

**3. Headset to speakers on `Alt`.** Add a row: Alt, target "Output device". `Alt + Vol+` makes the next device of the cycle the default output. `Alt + Mute` mutes or unmutes the current default output.

See also [Free shortcuts](Free-shortcuts) and [Remap media keys](Remap-media-keys).
