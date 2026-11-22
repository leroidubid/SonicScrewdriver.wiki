# Automatic ducking

While a voice app speaks, other apps go down, then come back to exactly what they were. Off by default.

Open **Settings, Audio tab, Automatic ducking card**.

| Field | Meaning | Default | Allowed |
|---|---|---|---|
| Lower other apps while a voice app speaks | The switch. | off | |
| Lower to | Level the lowered apps go to, as a percent of their level. | 30 | 0 to 100 |
| Speaking threshold | Peak level of the voice app that counts as speaking. | 4 % | 1 to 50 |
| Reaction delay | Speech must last this long before lowering. | 100 ms | 0 to 2000 |
| Release delay | Silence must last this long before raising again. | 1500 ms | 200 to 10000 |
| App list | One row per app: exe name, **Voice** tick, **Lowered** tick. **+ Add app** adds a row. | new row: Voice off, Lowered on | |

Rules for the list: each app once, each row needs Voice or Lowered ticked, and with the switch on you need at least one Voice app and one Lowered app. The window shows errors in red under the buttons.

## When it runs

A check of the voice apps' sound level runs ten times a second, only while the switch is on, competitive mode is off and a voice app has an audio session. Otherwise nothing runs and lowered apps are restored.

## What happens

1. The voice app's peak level stays at or above the threshold for the reaction delay.
2. Every Lowered app that is playing goes to "Lower to" % of its current level. Apps that start playing meanwhile are lowered too. A Voice app is never lowered.
3. The level stays below the threshold for the release delay.
4. Each app returns to the exact level it had.

If you move a slider while an app is lowered, your level is kept and the app is let go. If an app has no session at release time, it is restored when it comes back (for up to 5 minutes). On quit, everything is restored. Ducking and [streamer mode](Streamer-mode) share one record of levels, so an app lowered by both goes to the lowest request, not both, and comes back to the original.

## Competitive mode

Off in [competitive mode](Competitive-mode); the card is greyed out.

## Example

Voice: `discord.exe`. Lowered: `spotify.exe` and your game. Lower to 30. Spotify is at 60. When a friend talks, Spotify goes to 18. A moment after they stop, it returns to 60.
