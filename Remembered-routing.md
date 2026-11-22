# Remembered routing

"Discord always on the headset, Spotify on the speakers." A rule sends an app to an output device whenever its sound starts.

Open **Settings, Audio tab, Remembered routing card**, then **+ Add rule**. Each row has:

| Field | Meaning | Default | Allowed |
|---|---|---|---|
| App | Exe name (pick a running app or type one, for example `discord.exe`). | empty | Required, each app once |
| Output device | The device it plays on. | none | One of your active output devices. A saved device that is unplugged stays listed as "(not plugged in)". |

## When it runs

The rule is checked when audio sessions or devices change (after a short 400 ms delay), and once at start or when you save. It runs only while at least one rule exists and competitive mode is off.

- Each running process is handled once. If you then route it by hand (right-click in the [mixer](The-mixer)), your choice stays until the app restarts.
- If the device is not plugged in, the rule is skipped and tried again at the next change.
- It uses the same per-app Windows output setting as the mixer's right-click menu, through undocumented Windows interfaces.

## Competitive mode

Off in [competitive mode](Competitive-mode); the card is greyed out.

## Example

Rule 1: `discord.exe` on "Headset". Rule 2: `spotify.exe` on "Speakers". When you start Discord, it plays on the headset even though Speakers is the default output.
