# Getting started

## Requirements

- Windows 10 version 1809 or later, 64-bit. Only Windows 10 22H2 has been tried by the author so far. Windows 11 is not tested yet.
- The [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0). The installer checks for it and offers the download page.

## Install

Open the [latest release](https://github.com/leroidubid/SonicScrewdriver/releases/latest) and download one file:

- **`SonicScrewdriver-Setup-x.y.z.exe`** is the installer. It installs for your user only, needs no administrator rights, adds a Start menu shortcut and has an optional "Start with Windows" task (unticked by default). The installer speaks English, French, German, Spanish, Italian and Brazilian Portuguese, following the Windows display language.
- **`SonicScrewdriver.exe`** is the portable version. Run it from any folder. Nothing is installed.

### SmartScreen

The files are not code-signed. Windows SmartScreen may warn on first run. Click **More info**, then **Run anyway**. You can check the download against `SHA256SUMS.txt` from the same release. See [FAQ and troubleshooting](FAQ-and-troubleshooting) for antivirus notes.

## First run

1. Start the app. An icon appears in the notification area. If you do not see it, open the hidden icons with the arrow next to the clock.
2. **Left-click** the icon to open [the mixer](The-mixer).
3. **Right-click** the icon for the menu: Settings, Competitive mode, Quit.
4. Launching the program a second time does not start a second copy. It opens the mixer of the running one.

The default shortcut is `Ctrl` + the media keys, acting on the foreground app. Try `Ctrl + Vol−` while a video plays. A small [on-screen display](The-mixer#on-screen-display) shows the new level.

To add more shortcuts, open **Settings** (right-click the icon) and see [Shortcuts](Shortcuts).

## Where your settings are

`%APPDATA%\SonicScrewdriver\settings.json`

- It is a plain JSON file. The settings window writes it when you save.
- If the file cannot be read, the app starts with defaults, keeps a copy as `settings.json.bak` and shows a notification.
- Removing the folder resets everything.

The window is described in the [Settings reference](Settings-reference).

## Uninstall

- **Installer version:** use Windows Settings, Apps, or the uninstaller in the Start menu folder. It removes the program and its "Start with Windows" entry. Your settings in `%APPDATA%\SonicScrewdriver` are kept until you delete that folder.
- **Portable version:** choose **Quit** in the tray menu, then delete the file. If you ticked "Start with Windows", untick it first in Settings, General, because it points at that file.
