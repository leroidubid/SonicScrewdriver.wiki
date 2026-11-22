# Command line

A second launch of `SonicScrewdriver.exe` with a command hands it to the running copy and exits with a code. The app must already be running. A command never starts it.

## Commands

| Command | Does |
|---|---|
| `--set <app> <0-100>` | Sets the app's volume (a trailing `%` is accepted). The app's [maximum volume](Maximum-volume) still applies. Unmutes the app when the value is above 0. |
| `--mute <app>` | Mutes the app. |
| `--unmute <app>` | Unmutes the app. |
| `--toggle-mute <app>` | Mutes or unmutes. |
| `--profile "<name>"` | Applies a [volume profile](Volume-profiles). The name is not case sensitive. Unquoted words are joined. |
| `--mute-all` | [Mutes everything](Mute-everything), or restores. |
| `--mic-mute` | Mutes or unmutes the default [microphone](Microphone). |
| `--toggle-competitive` | Switches [competitive mode](Competitive-mode). |

`<app>` is the exe name with or without `.exe`, not case sensitive: `spotify` and `Spotify.exe` are the same. An app is found only while it has an audio session. Commands starting with `--` are commands; any other launch is a normal start.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Done |
| 1 | Unknown command or bad arguments |
| 2 | Sonic Screwdriver is not running |
| 3 | The app, profile or microphone was not found (or nothing was playing, for `--mute-all`) |
| 4 | Refused: competitive mode is on |
| 5 | No answer (the app did not reply within 5 seconds; the command is then not run later) |

A short message goes to the console that started the command. Nothing is shown when started from a shortcut or a launcher.

## Competitive mode

In competitive mode every command is refused with code 4, except `--toggle-competitive`.

## Examples

```
SonicScrewdriver.exe --set spotify.exe 30
SonicScrewdriver.exe --mute discord
SonicScrewdriver.exe --profile "Game night"
SonicScrewdriver.exe --toggle-competitive
```

**Stream Deck.** Use an action that runs a program (for example System, Open, or a plugin that runs a command line) with the full command, such as `"C:\Path\SonicScrewdriver.exe" --profile "Game night"`.

**Touch Portal.** Use its action that runs an application, with the same path and arguments.

**AutoHotkey.**

```
Run '"C:\Path\SonicScrewdriver.exe" --set spotify.exe 30'
exitCode := RunWait('"C:\Path\SonicScrewdriver.exe" --mute discord')
```

`RunWait` returns the exit code.
