# Streamer mode

The reverse of [automatic ducking](Automatic-ducking). While you speak into the default microphone, the apps you tick go down, then come back to exactly what they were. Off by default.

Open **Settings, Audio tab, Streamer mode card**.

| Field | Meaning | Default | Allowed |
|---|---|---|---|
| Lower other apps while I speak | The switch. | off | |
| Lower to | Level the apps go to, as a percent of their level. | 30 | 0 to 100 |
| Speaking threshold | Peak level of the microphone that counts as speaking. Raise it if room noise triggers it. | 5 % | 1 to 50 |
| Reaction delay | Speech must last this long before lowering. | 150 ms | 0 to 2000 |
| Release delay | Silence must last this long before raising again. | 1200 ms | 200 to 10000 |
| App list | One row per app: exe name and a **Lowered** tick. | new row: Lowered on | each app once |
| + Add app | Adds an empty row. | | |
| + Add running apps | Adds every app playing sound now, ticked (apps already listed are skipped). | | |

With the switch on, tick at least one app. The window shows an error otherwise.

## When it runs

The microphone level (the default capture device) is read ten times a second, only while the switch is on, at least one app is ticked and competitive mode is off. Otherwise there is no meter and no timer, and lowered apps are restored.

## What happens

Same engine as ducking: threshold, reaction delay, lowering to the chosen share, release delay, exact restore. A slider you move while an app is lowered is respected. The record of levels is shared with ducking, so nothing is lowered twice.

## Competitive mode

Off in [competitive mode](Competitive-mode); the card is greyed out.

## Example

Tick your game and `spotify.exe`, Lower to 30, threshold 5. When you talk, both drop to 30 % of their level. About 1.2 seconds after you stop, they are back.
