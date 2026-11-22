# Competitive mode

Competitive mode turns off everything an anti-cheat could flag, for online games.

![Settings with Competitive mode on](https://raw.githubusercontent.com/leroidubid/SonicScrewdriver/main/docs/settings-competitive.png)

## An honest statement

Sonic Screwdriver is not a cheat. It installs no driver, injects nothing into other programs and never reads their memory. Even so, anti-cheat systems are opaque, and a global keyboard hook can look suspicious to some of them, so compatibility cannot be guaranteed. Competitive mode lowers the risk but does not remove it. Quitting the app is the safest choice.

## What it switches off

| Switched off | What you lose |
|---|---|
| The keyboard hook | All modifier + media key shortcuts, remapped media keys, output device cycling |
| Free shortcuts | Their registrations are removed |
| The on-screen display | The overlay |
| Mouse wheel on the tray icon | Master volume with the wheel |
| Lookups of other programs | App icons and friendly names (exe name and generic icon shown instead) |
| Observers and extra shortcuts | [Automatic ducking](Automatic-ducking), [streamer mode](Streamer-mode), [microphone](Microphone) shortcut and mixer row, [remembered routing](Remembered-routing), [output priority](Output-device-priority), now playing, the [maximum-volume](Maximum-volume) watch, program-start profiles, the [mute everything](Mute-everything) and profile shortcuts, and the [command line](Command-line) (except `--toggle-competitive`) |

The mixer, the sliders, switching the default output and the physical media keys keep working.

Switching it on also gives things back: apps muted by Mute everything are restored, lowered apps are restored, and a microphone that the app muted is unmuted (it is not muted again afterwards).

## Turning it on and off

- **Tray menu** or **Settings, General tab, Competitive mode** ("Anti-cheat friendly" switch).
- **Shortcut** (optional, empty by default): in Settings, General, click the box and press a combination, for example `Ctrl+Alt+F9`. It shows a short notification each time. It does not use the hook: Windows matches it through `RegisterHotKey`, so no other key is seen. It is the one registration that stays active in competitive mode. Leave it empty if you want nothing at all.
- **Command line:** `--toggle-competitive`.

Your choice is saved in the settings file.

## Automatic mode per game

Off by default. In **Settings, General, Switch on automatically**, add programs (exe names such as `valorant.exe`, listed with running apps to pick from). Each row has a tick and a bin button.

- While a ticked program runs, competitive mode turns on. When it exits, it turns off.
- The program is spotted by its exe name in the process list, read from one snapshot every 5 seconds. The process is never opened.
- Nothing runs while no program is ticked.
- If you switch the mode yourself, the automation steps aside: a mode you turned on stays on, and one you turned off stays off until the program has exited.
- An automatic "on" is not saved as your preference.
- A notification says when it turns on or off.

## What the tray shows

The icon turns red. The tooltip reads "Competitive mode: shortcuts off". The menu item is checked. In Settings, greyed options carry a red "Competitive mode" label, as do their cards and tabs.

## Tested games

What the author tried so far. "Needs Competitive mode" says whether the game works only with the mode on. A result says nothing about a future anti-cheat update. A game that is not listed is untested.

| Game | Anti-cheat | Tested | Needs Competitive mode |
|---|---|---|---|
| Rocket League | EasyAntiCheat | Yes | No |
| Valorant | Vanguard (kernel driver) | Not yet | Not known yet |
| Counter-Strike 2 through FACEIT | FACEIT Anti-Cheat (kernel driver) | Not yet | Not known yet |
| Call of Duty: Warzone | Ricochet (kernel driver) | Not yet | Not known yet |
| Fortnite | EasyAntiCheat and BattlEye | Not yet | Not known yet |
| Apex Legends | EasyAntiCheat | Not yet | Not known yet |
| Rainbow Six Siege | BattlEye | Not yet | Not known yet |
| PUBG | BattlEye | Not yet | Not known yet |
| Destiny 2 | BattlEye | Not yet | Not known yet |
| Rust | EasyAntiCheat | Not yet | Not known yet |

Tried another game? Please [open an issue](https://github.com/leroidubid/SonicScrewdriver/issues) with the game, the anti-cheat message and whether competitive mode was on.
