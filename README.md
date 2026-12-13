# Phosphene

A music visualiser for Windows. It listens to whatever your PC is playing, follows the music
(the beat, the bars, build-ups and drops) and draws original visuals on your graphics card, in
a window, fullscreen, or across several displays.

| | | |
|---|---|---|
| ![Kaleidos](screenshots/kaleidos.jpg) | ![Wormhole](screenshots/wormhole.jpg) | ![Starling](screenshots/starling.jpg) |
| ![Ember Storm](screenshots/ember-storm.jpg) | ![Skyline](screenshots/skyline.jpg) | ![Turing Garden](screenshots/turing-garden.jpg) |
| ![Deepfold](screenshots/deepfold.jpg) | ![Julia Bloom](screenshots/julia-bloom.jpg) | ![Hall of Mirrors (ray traced)](screenshots/hall-of-mirrors.jpg) |

Made by [fivelayer-dev](https://fivelayer.dev). This repository holds the downloads; the
source code is kept elsewhere.

## Download

Get the newest version from the **[Releases](https://github.com/fivelayer-dev/phosphene-releases/releases)** page. There are two
kinds of download:

- **Installer** (`Phosphene-<version>-setup-x64.exe`). Installs for your user account, with no
  administrator rights needed, and adds a Start menu entry. If Windows lacks Microsoft's
  WebView2 runtime it installs that too (Windows 11 already has it).
- **Portable zip** (`Phosphene-<version>-portable-x64.zip`). Unzip it anywhere and run
  `Phosphene.exe`. Your settings and saved looks stay in a `data` folder beside it, so it
  can live on a USB stick.

`SHA256SUMS.txt` lists a checksum for each file. To check a download, run this in PowerShell
and compare the result with the list:

```powershell
Get-FileHash .\Phosphene-<version>-setup-x64.exe
```

### "Windows protected your PC"

The downloads are not code-signed yet, so Windows SmartScreen may warn you the first time you
run one. Choose **More info**, then **Run anyway**.

## What you need

- Windows 10 (version 21H2 or later) or Windows 11, 64-bit.
- A graphics card with DirectX 12 or Vulkan. The app measures your card on first start and
  picks a quality level to suit it, from built-in laptop graphics to a gaming card.
- The **ray-traced scenes** need a card that can trace rays (for example GeForce RTX, or
  Radeon RX 6000 and later). If they are not offered, open the Control Deck and choose
  **System > Graphics backend > Vulkan**, then start the app again.

## Getting started

Start the app and play music in any app on your PC: the picture follows it. The small
**Control Deck** window (also in the system tray) holds the scenes, looks, audio source,
displays and settings. Press **F11** for fullscreen and **Tab** to bring the Deck back.

Some keys on the picture:

| Key | |
|---|---|
| Right / Left | Next / previous scene |
| Space | Hold this scene |
| N | A new variation of this scene |
| P | Next colour palette |
| L | Save this look |
| F11 or double-click | Fullscreen |
| Shift+F | Span all displays |
| Esc | Back to a window |
| Tab | Show the Control Deck |
| Ctrl+Q | Quit |

The Deck's System tab lists every key.

## Updating

Open the Control Deck's **About** tab and press **Check for updates**. If a newer version is
out, the tab shows what's new and a button that opens its download page. You can also turn on
**Check when the app starts**.

- **Installer:** run the new installer. It replaces the old version and keeps your settings,
  looks and favourites.
- **Portable zip:** unzip the new version, then move the `data` folder from the old folder
  into the new one.

## Photosensitivity warning

Fast, bright, full-screen visuals can trigger seizures in people with photosensitive epilepsy.
**Reduce flashing** is on by default: it smooths out large, fast changes in brightness. This
lowers the risk but cannot remove it, and it is **not a medical or safety certification**.
The first start shows a notice about this.

## Privacy

Audio is analysed in memory only. Nothing is recorded, saved or sent anywhere. The app makes
no network requests except one you choose: checking for updates asks GitHub for the newest
release and sends only the app's name and version. The playing track's title and cover art are
read from Windows and stay on your PC.

## Problems and suggestions

Open an [issue](https://github.com/fivelayer-dev/phosphene-releases/issues) in this repository. Please include the version (shown in the
Control Deck's About tab), your Windows version and graphics card, and what happened. The
Deck's **System > Logs folder** button opens the log files, which help with crashes.

If a scene flashes or strobes in a way that bothers you, please say so: those reports come
first.

## Licences

The third-party licences for the software and fonts the app uses are in
`THIRD_PARTY_LICENSES.html`. It is included in every download, and the About tab's
**Third-party licences** button opens it.
