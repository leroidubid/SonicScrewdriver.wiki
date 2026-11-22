# Maximum volume

A cap for an app, for example a browser at 40 %. The app can never be set above it.

Open **Settings, Audio tab, Maximum volume per app card**, then **+ Add limit**. Each row has:

| Field | Meaning | Default | Allowed |
|---|---|---|---|
| App | Exe name. Pick a running app or type a name such as `chrome.exe`. | empty | Required, each app once |
| Percent | The cap. | 50 for a new row | 1 to 100 |

## Where the cap applies

- The mixer slider stops at the cap and snaps back.
- Shortcuts, profiles and the `--set` command stop at it.
- If the app raises its own volume above the cap, the app brings it back. This watch reacts to volume and session changes after a short delay (150 ms) and also runs once when you save.

## Competitive mode

The watch that brings an app back stops in [competitive mode](Competitive-mode). The cap itself still applies to the mixer sliders.

## Example

Add `chrome.exe` at 40. A video in the browser jumps to 100: it is set back to 40. `Ctrl + Vol+` on the browser stops at 40.
