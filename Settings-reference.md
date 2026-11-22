# Settings reference

Right-click the tray icon, then **Settings**. Three tabs: Shortcuts, Audio, General. `Ctrl+Tab` or the arrow keys switch tabs. Each tab is a list of cards. Hints in the window use these same names.

![Shortcuts tab](https://raw.githubusercontent.com/leroidubid/SonicScrewdriver/main/docs/settings-shortcuts.png)
![Audio tab](https://raw.githubusercontent.com/leroidubid/SonicScrewdriver/main/docs/settings-audio.png)
![General tab](https://raw.githubusercontent.com/leroidubid/SonicScrewdriver/main/docs/settings-general.png)

## Save and Save & exit

- **Save** checks every field, applies the settings and writes the file. The window stays open, "Saved" shows for a moment, and **Cancel** becomes **Close**.
- **Save & exit** (`Enter`) does the same and closes the window.
- If a field is invalid, nothing is applied or written. Messages appear in red above the buttons.
- **Cancel** or **Close** (`Esc`) closes without saving. Any edit turns Close into Cancel.
- "Start with Windows" is written to the registry; if that fails, the settings file is still saved and both problems are reported.
- While competitive mode is on, options it switches off are greyed out, and their cards and tabs carry a red "Competitive mode" label.

## Shortcuts tab

| Option | What it does | Default | Range | Page |
|---|---|---|---|---|
| Shortcuts: modifier chips | Ctrl, Shift, Alt, Win to hold | one row: Ctrl | at least one; combination unique | [Shortcuts](Shortcuts) |
| Shortcuts: target | App, "Foreground app" or "Output device" | Foreground app | exe name or the two labels | [Shortcuts](Shortcuts) |
| Shortcuts: step | Volume change per press | 5 % | 1 to 50 | [Shortcuts](Shortcuts) |
| Free shortcuts: key box | Any key combination | empty | modifier(s) plus a key, unique | [Free shortcuts](Free-shortcuts) |
| Free shortcuts: action | Vol+, Vol-, Mute, Play/Pause, Next, Previous | Volume up | six actions | [Free shortcuts](Free-shortcuts) |
| Free shortcuts: target | As above | Foreground app | as above | [Free shortcuts](Free-shortcuts) |
| Free shortcuts: step | Volume change per press | 5 % | 1 to 50 | [Free shortcuts](Free-shortcuts) |
| Output devices in the cycle | Tick the devices Vol+/Vol- cycle through | all ticked | at least one | [Shortcuts](Shortcuts#the-output-device-cycle) |
| Media keys: six rows | Key acting as Vol+, Vol-, Mute, Play/Pause, Next, Previous | none | F1-F24, Pause, Scroll Lock, Insert, Home, End, Page Up/Down, numpad | [Remap media keys](Remap-media-keys) |

## Audio tab

| Option | What it does | Default | Range | Page |
|---|---|---|---|---|
| Volume profiles: name | Profile name | empty | 1 to 40 characters, unique | [Volume profiles](Volume-profiles) |
| Volume profiles: shortcut | Applies the profile | none | key combination | [Volume profiles](Volume-profiles) |
| Volume profiles: apply when this program starts | Trigger program | none | exe name | [Volume profiles](Volume-profiles) |
| Volume profiles: master volume | Sets the default output volume | off, 50 | 0 to 100 | [Volume profiles](Volume-profiles) |
| Volume profiles: apps | App and volume | 50 per new row | 0 to 100 | [Volume profiles](Volume-profiles) |
| Mute everything: shortcut | Mutes or restores all apps | none | key combination | [Mute everything](Mute-everything) |
| Microphone: shortcut | Mutes the default microphone | none | key combination | [Microphone](Microphone) |
| Show the microphone in the mixer | Mixer row for the microphone | off | on/off | [Microphone](Microphone) |
| Automatic ducking: switch | Lower apps while a voice app speaks | off | on/off | [Automatic ducking](Automatic-ducking) |
| Ducking: Lower to | Share of their level | 30 % | 0 to 100 | [Automatic ducking](Automatic-ducking) |
| Ducking: Speaking threshold | Peak level that counts as speech | 4 % | 1 to 50 | [Automatic ducking](Automatic-ducking) |
| Ducking: Reaction delay | Speech duration before lowering | 100 ms | 0 to 2000 | [Automatic ducking](Automatic-ducking) |
| Ducking: Release delay | Silence duration before raising | 1500 ms | 200 to 10000 | [Automatic ducking](Automatic-ducking) |
| Ducking: app list | Exe, Voice tick, Lowered tick | new row: Lowered | each app once | [Automatic ducking](Automatic-ducking) |
| Streamer mode: switch | Lower apps while you speak | off | on/off | [Streamer mode](Streamer-mode) |
| Streamer: Lower to | Share of their level | 30 % | 0 to 100 | [Streamer mode](Streamer-mode) |
| Streamer: Speaking threshold | Microphone peak level | 5 % | 1 to 50 | [Streamer mode](Streamer-mode) |
| Streamer: Reaction delay | Before lowering | 150 ms | 0 to 2000 | [Streamer mode](Streamer-mode) |
| Streamer: Release delay | Before raising | 1200 ms | 200 to 10000 | [Streamer mode](Streamer-mode) |
| Streamer: app list | Exe and Lowered tick | new row: ticked | each app once | [Streamer mode](Streamer-mode) |
| Maximum volume per app | App and cap | 50 per new row | 1 to 100 | [Maximum volume](Maximum-volume) |
| Remembered routing | App and output device | none | each app once | [Remembered routing](Remembered-routing) |
| Output device priority: switch | Default output follows the list | off | needs one device | [Output device priority](Output-device-priority) |
| Output device priority: list | Ordered devices | empty | each device once | [Output device priority](Output-device-priority) |
| Now playing: Show what is playing in the mixer | Title, artist, transport buttons | off | on/off | [The mixer](The-mixer#now-playing) |

## General tab

| Option | What it does | Default | Range | Page |
|---|---|---|---|---|
| Competitive mode: Anti-cheat friendly | The switch | off | on/off | [Competitive mode](Competitive-mode) |
| Shortcut to switch it on or off | Combination that toggles the mode | none | key combination | [Competitive mode](Competitive-mode) |
| Switch on automatically | Programs that turn the mode on while they run | empty list | exe names, each once; tick per row | [Competitive mode](Competitive-mode#automatic-mode-per-game) |
| General: Start with Windows | Runs the app at logon (per user) | off | on/off | [Getting started](Getting-started) |
| Updates: Check at startup | One request to GitHub 30 s after the start; a notification when a release is newer. Never in competitive mode | off | on/off | this page |
| Hidden apps | Apps hidden from the mixer, with **Show again** | none | | [The mixer](The-mixer#right-click-an-app) |

Pinning and hiding are done from the mixer's right-click menu. The settings window does not change the pin list.

## Shortcut validation

Every shortcut combination (free shortcuts, competitive, profiles, Mute everything, Microphone) must be unique across the window and free in Windows. Clear a box to remove its shortcut.

## The settings file

`%APPDATA%\SonicScrewdriver\settings.json` is indented JSON. Top-level keys are the property names used by the program: `Bindings`, `StartWithWindows`, `CompetitiveMode`, `CompetitiveHotkey`, `AutoPrograms`, `KeyRemaps`, `FreeHotkeys`, `PinnedApps`, `HiddenApps`, `CycleDeviceIds`, `MuteAllHotkey`, `MaxVolumes`, `Profiles`, `NowPlayingInMixer`, `RoutingRules`, `DevicePriorityEnabled`, `DevicePriority`, `MicMuteHotkey`, `MicrophoneInMixer`, `Ducking`, `Streamer`. Enums are written as text.

The project does not declare these names stable, so treat them as informational and prefer the settings window. On load, values are sanitized (names normalized, numbers clamped, duplicates dropped, first one wins). A file that cannot be parsed is copied to `settings.json.bak` and defaults are restored.

### Updates card

"Check for updates" asks GitHub for the latest stable release (pre-releases are ignored). "Install" downloads the installer, checks its SHA256 against the `SHA256SUMS.txt` of the same release, closes the app, installs silently and starts it again; unsaved changes in the window are lost (the window asks first). Both buttons are off in competitive mode. GitHub sees your IP address and the fixed name `SonicScrewdriver`, nothing else. If the app was installed with winget or Chocolatey, the package manager still works but sees the newer version it did not install.
