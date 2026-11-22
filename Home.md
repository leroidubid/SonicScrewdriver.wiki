# Sonic Screwdriver

Sonic Screwdriver is a light per-app volume mixer for Windows 10 and 11. It lives in the notification area (the system tray). Its shortcuts sit on your **media keys** and act on one app instead of the whole system.

Press `Shift + Vol−` to turn Spotify down while the game keeps its volume. `Ctrl + Mute` silences the window in front. `Alt + Vol+` switches your headset to the speakers.

![The tray mixer](https://raw.githubusercontent.com/leroidubid/SonicScrewdriver/main/docs/mixer.png)
![The on-screen display](https://raw.githubusercontent.com/leroidubid/SonicScrewdriver/main/docs/osd.png)

- **Download:** [latest release](https://github.com/leroidubid/SonicScrewdriver/releases/latest)
- **Website:** <https://leroidubid.github.io/SonicScrewdriver/>
- **License:** source-available (MIT + Commons Clause). Free to use, modify and share. Not to sell.

New here? Start with [Getting started](Getting-started).

## What it does

**[The mixer](The-mixer).** Click the tray icon. You see every output device and the apps playing on it. Each app has a slider and a mute button. You can set the default output, send an app to another output, pin or hide apps, and scroll the mouse wheel to change volumes.

**[Shortcuts](Shortcuts).** Bind a modifier combination (Ctrl, Alt, Shift, Win or a mix) to an app, to the foreground app, or to your output devices. The same combination then drives Vol+, Vol−, Mute, Play/Pause, Next and Previous.

**[Free shortcuts](Free-shortcuts).** Not limited to media keys. Record any combination, such as `Ctrl + Alt + F8`, and choose its action and target.

**[Remap media keys](Remap-media-keys).** No media keys on your keyboard? Choose which key acts as each one (for example F10, F11, F12).

**[Competitive mode](Competitive-mode).** One switch turns off everything an anti-cheat could flag. It can turn on by itself when a game runs.

**[Volume profiles](Volume-profiles).** A named set of app volumes, such as "Game night". Apply it from the tray menu, a shortcut, the command line, or when a program starts.

**[Automatic ducking](Automatic-ducking).** While a voice app (Discord, Teams) speaks, other apps go down, then come back to what they were.

**[Streamer mode](Streamer-mode).** The reverse: while you speak into your microphone, the apps you pick go down.

**[Microphone](Microphone).** A shortcut mutes the default microphone. The mixer can show its volume and mute.

**[Mute everything](Mute-everything).** One shortcut mutes every app. The next press restores each app exactly.

**[Maximum volume](Maximum-volume).** A cap per app, for example a browser at 40 %.

**[Remembered routing](Remembered-routing).** "Discord always on the headset, Spotify on the speakers."

**[Output device priority](Output-device-priority).** An ordered list of devices. The default output follows the first one that is plugged in.

**[Command line](Command-line).** `SonicScrewdriver.exe --set spotify.exe 30` for Stream Deck, Touch Portal or AutoHotkey.

## Reference and help

- [Settings reference](Settings-reference): every option of the settings window.
- [FAQ and troubleshooting](FAQ-and-troubleshooting)

The app makes no network request unless you start an update check, and collects nothing. It is not affiliated with or endorsed by the BBC.
