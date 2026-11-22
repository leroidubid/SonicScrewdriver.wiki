# The mixer

Left-click the tray icon to open the mixer. It opens next to the icon, on the monitor where the icon is. It closes when you click elsewhere or press `Esc`. Clicking the icon again also closes it.

![The mixer](https://raw.githubusercontent.com/leroidubid/SonicScrewdriver/main/docs/mixer.png)

## What you see

Each active output device is a block. The default output comes first, the others follow by name.

- **Device header:** the device name, a mute button, a slider and the level (0 to 100). A check mark shows the default device. Other devices have a **Set as default** button.
- **App rows under the device:** icon, name, a mute button, a slider and the level. Hover a row to see the exe name. Apps are sorted by name, pinned apps first.
- **Microphone row** (optional): see [Microphone](Microphone).
- If nothing plays, the mixer says "No application is playing sound."

An app appears when Windows gives it an audio session on that device, and disappears when it closes. The list updates live.

## Sliders and mute

- Moving an app slider sets that app's volume on that device.
- Clicking the mute button mutes or unmutes that app only.
- Raising the slider of a muted app unmutes it.
- If the app has a [maximum volume](Maximum-volume), the slider cannot go above it.

## Mouse wheel

Scroll over a slider row to change it by 2 per notch. Scroll over the tray icon to change the master volume of the default output by 2 per notch. The tray wheel is off in [competitive mode](Competitive-mode).

## Right-click an app

- **Pin to top** or **Unpin from the top.** Pinned apps stay first in each device list, in the order you pinned them.
- **Hide from the mixer.** The app is no longer listed. [Mute everything](Mute-everything) leaves it alone. Shortcuts that name the app still work. To show it again, use **Settings, General, Hidden apps, Show again**.
- **Play (app) on:** choose **Default device** or one of the output devices. This sends the app to that output (a per-app Windows setting). The current choice is checked.

## Now playing

With the [option](Settings-reference#audio-tab) on, each row shows "Artist — Title" with Previous, Play/Pause and Next buttons. It reads only the apps that registered with Windows media controls, and only while the mixer is open. It is off in competitive mode.

## Tray icon

- **Tooltip:** the current output device and your shortcuts. In competitive mode: "Competitive mode: shortcuts off".
- **Icon colors:** red in competitive mode; grey while the microphone is muted.
- **Right-click menu:** drawn in the same style as the mixer. It shows the output device, your shortcuts, your [volume profiles](Volume-profiles) (click one to apply it), then **Settings**, **Competitive mode** (with its shortcut if you set one) and **Quit**. Arrow keys move, `Enter` or `Space` runs, `Esc` closes.

## On-screen display

After a shortcut, the wheel on the tray icon, a profile, Mute everything, the microphone shortcut or a priority-list switch, a small overlay appears at the bottom center of the screen for 1.5 seconds. It shows the app icon, the name and the new level (with a bar for percentages). It does not take focus and clicks pass through it. It is off in competitive mode.

Texts you may see: "Muted", "Unmuted", "No sound control" (the app has no audio session), "media control unavailable" (the app is not registered with Windows media controls).
