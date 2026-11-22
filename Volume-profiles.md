# Volume profiles

A profile is a named set of app volumes, for example "Game night": Discord 80, music 30, browser 10. It can also set the master volume.

Open **Settings, Audio tab, Volume profiles card**, then **+ Add profile**. Each profile has:

| Field | Meaning | Default | Allowed |
|---|---|---|---|
| Name | Profile name. | empty | Required, at most 40 characters, unique (not case sensitive). |
| Shortcut | A key combination that applies the profile. **Clear** empties it. | none | Modifier(s) plus a key. Must not clash with another shortcut. |
| Apply when this program starts | An exe name; the profile is applied when it starts. | none | An exe name such as `game.exe`. |
| Master volume (tick + %) | Also set the default output device's volume. | off, 50 when ticked | 0 to 100 |
| Apps (exe + %) | Volume of each app. | 50 for a new row | 0 to 100, each app once |
| + Add app | Adds an empty row. | | |
| + Add running apps | Adds every app playing sound now, at its current volume (apps already listed are skipped). | | |
| Remove profile | Deletes the profile. | | |

## Applying a profile

- **Tray menu:** right-click the icon and click the profile name.
- **Shortcut:** the one you set.
- **Command line:** `SonicScrewdriver.exe --profile "Game night"`. See [Command line](Command-line).
- **Program start:** see below.

Apps that are not playing (no audio session) are skipped. A volume above 0 unmutes the app. The [maximum volume](Maximum-volume) still applies. The overlay says how many apps were set.

## Program start

Every 5 seconds the app takes one snapshot of process names (no process is opened). A program that appears between two snapshots triggers its profile. A program already running when watching begins is not a start. Because an app often opens its audio session a few seconds late, the profile is applied again 10 seconds later. The timer runs only if some profile has a program.

## Competitive mode

The shortcut and the program-start trigger are greyed out and off in [competitive mode](Competitive-mode). The command line is refused. The tray menu entries have no such check in the code, and the overlay is off.

## Example

Profile "Game night": master volume ticked at 70, `discord.exe` 80, `spotify.exe` 30, `chrome.exe` 10, program `game.exe`. When `game.exe` starts, the levels are set at once and again 10 seconds later.
