# Mute everything

One shortcut mutes every app. The next press puts each app back exactly as it was.

Open **Settings, Audio tab, Mute everything card**.

| Field | Meaning | Default | Allowed |
|---|---|---|---|
| Shortcut | Key combination. **Clear** empties it. | none | Modifier(s) plus a key, not used by another shortcut. |

## What happens

- First press: every app that is not muted yet is muted, on each device where it has a session. The overlay says "All apps muted".
- Second press: each app returns to the mute state it had. An app that was already muted stays muted. Apps that started meanwhile are left alone. The overlay says "Restored".
- Each app is muted on its own. The Windows master volume and the app levels are not touched.
- [Hidden apps](The-mixer#right-click-an-app) are left out.
- If nothing is playing, nothing happens (the command line then returns exit code 3).
- Quitting the app restores everything.

The same action is available as `--mute-all` ([Command line](Command-line)).

## Competitive mode

The shortcut and the command are off in [competitive mode](Competitive-mode). Switching the mode on first restores any app muted this way.

## Example

Set `Ctrl+Alt+0`. Press it when the doorbell rings: everything goes silent. Press it again: Spotify and the game come back, and Discord, which you had muted before, stays muted.
