# FAQ and troubleshooting

## Limits to know

- **Browsers share one volume.** All tabs and installed web apps of a browser play through one process, so Sonic Screwdriver cannot set one tab. Options: a browser extension that gives each tab its own volume (separate projects, not included and not tested; check their permissions), or play the game and the music in two different browsers so each has its own entry in the mixer. A [maximum volume](Maximum-volume) applies to the whole browser.
- **Administrator windows.** When an elevated window has focus, Windows does not pass keys to a normal app. Run Sonic Screwdriver elevated too if you need shortcuts there.
- **Media control.** Play/Pause, Next and Previous only reach apps that register with Windows media controls (Spotify, browsers, most players). The same goes for the Now playing line.
- **Undocumented APIs.** Changing the default output and routing an app to an output use undocumented Windows interfaces (the same ones EarTrumpet uses). A new Windows build can break them. Please [open an issue](https://github.com/leroidubid/SonicScrewdriver/issues) with your Windows version.
- **Windows versions.** Built for 64-bit Windows 10 (1809 or later) and 11. Only Windows 10 22H2 has been tried so far.

## A shortcut does nothing

1. Is [competitive mode](Competitive-mode) on? The tray icon is red. Shortcuts are off then.
2. Is the combination exactly the one in Settings? `Ctrl + Shift` does not match a `Ctrl` row.
3. Is the app playing? An app needs an audio session. The overlay says "No sound control" otherwise.
4. Is an administrator window in front?
5. Media keys with no modifier are never intercepted, by design.
6. Free shortcut refused or lost? Another program owns the combination. Pick another. A tray notification appears when registration fails.
7. Play/Pause, Next or Previous say "media control unavailable"? The app is not registered with Windows media controls.
8. Keyboard has no media keys? See [Remap media keys](Remap-media-keys) or [Free shortcuts](Free-shortcuts).
9. Settings not saved? Errors appear in red under the buttons and keep the window open. See [Settings reference](Settings-reference).

## Questions

**Why a keyboard hook?** The shortcuts live on media keys with a modifier, so the app must see those keys. The hook only looks at the six media keys and the keys you remapped. No other key is read or stored. Free shortcuts and the competitive mode shortcut use `RegisterHotKey` instead.

**Is it a cheat? Does it work in full-screen games?** It is not a cheat, and the full-screen case is why it exists. See [Competitive mode](Competitive-mode).

**Does it use the network?** Only for the update check, which you start with the button in Settings > General (or tick to run at startup; off by default, never in competitive mode). It asks GitHub for the latest release. It collects nothing.

**Where is the log?** Unexpected errors go to `%APPDATA%\SonicScrewdriver\log.txt` (about 100 KB at most, never sent anywhere). Attach it to a bug report.

**Why does SmartScreen warn me?** The files are not code-signed. Click More info, then Run anyway. Compare your download with `SHA256SUMS.txt`. You can also check that it was built from the repository with the GitHub CLI: `gh attestation verify SonicScrewdriver-Setup-x.y.z.exe --repo leroidubid/SonicScrewdriver`.

**Antivirus false positives.** A few machine-learning engines on VirusTotal flagged an early build, while Microsoft Defender and the others found nothing. They react to the calls any shortcut tool needs (keyboard hook, key injection, start with Windows). Releases are scanned with Defender and VirusTotal. To check yourself, compare the hash, verify the attestation, or read and build the source.

**Where are the settings?** `%APPDATA%\SonicScrewdriver\settings.json`. A broken file is backed up as `settings.json.bak` and defaults are restored.

**License?** Source-available (MIT + Commons Clause). Free to use at home or at work, modify and share. Not to sell, or to build a paid service on, without written permission.

## Report a problem

Open an [issue](https://github.com/leroidubid/SonicScrewdriver/issues) with: your Windows version, the app version, what you pressed, what you expected, and whether competitive mode was on. For a game, add the game and the anti-cheat message. For a security problem, do not open a public issue: use GitHub private vulnerability reporting (the repository's Security tab, Report a vulnerability).
