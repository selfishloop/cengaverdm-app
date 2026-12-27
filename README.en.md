<p align="center">
  <img src="docs/images/kapak-en.png" alt="Cengaver DM: files, torrents and video in one window">
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Version 0.6.0 beta 5" src="https://img.shields.io/badge/version-0.6.0%20beta%205-257de0?style=for-the-badge"></a>
  <img alt="Windows 10 and 11, 64-bit" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a4a7a?style=for-the-badge">
  <img alt="Interface in English and Turkish" src="https://img.shields.io/badge/interface-English%20%7C%20T%C3%BCrk%C3%A7e-7a4dff?style=for-the-badge">
  <a href="https://microsoftedge.microsoft.com/addons/detail/cengaverdm-link-catcher/nhbgnjbdlamjbigifbcmodjfndcanbkc"><img alt="On Edge Add-ons" src="https://img.shields.io/badge/Edge-add--on-0078d4?style=for-the-badge&logo=microsoftedge&logoColor=white"></a>
</p>

<p align="center">
  <b><a href="../../releases/latest">Download</a></b> ·
  <a href="#what-it-does">What it does</a> ·
  <a href="#speed">Speed</a> ·
  <a href="#install">Install</a> ·
  <a href="README.md">Türkçe</a>
</p>

Cengaver DM is a Windows app that downloads files, torrents and online video in one list.
Paste a link and it does the rest.

## What it does

| | |
|---|---|
| **Files** | Splits a file into parts and downloads them together. Sets the number of connections by the speed it gets. Unfinished downloads continue where they stopped. |
| **Torrents** | Magnet links and `.torrent` files. Peers, trackers, file selection, share ratio and optional seeding. |
| **Video and audio** | YouTube and the other sites `yt-dlp` supports. Choose the quality, or MP3 only. |
| **Browser** | The Edge and Chrome extension sends downloads and links to the app. |
| **Speed limits** | For everything or for one download. Torrents have separate download and upload limits. |
| **Queue** | You choose how many files and torrents download at once. |

<p align="center">
  <img src="docs/images/main-en.png" width="860" alt="Download list in the dark theme"><br>
  <sub>Dark theme. There is a light theme too.</sub>
</p>

## Speed

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/hiz-en-dark.svg">
    <img src="docs/images/hiz-en-light.svg" width="760" alt="Median speed of the old and new engine, MiB/s. 512 MiB: 604 and 922. 1 GiB: 372 and 445. 2 GiB: 582 and 931. 4 GiB: 551 and 649.">
  </picture>
</p>

This test measures the engine, not an internet connection. In a real 10 GB internet download the difference was 8.6%.
With a 16 GiB file the two engines were equal, because the disk sets the limit there.

## Install

1. Download the file ending in `win-Setup.exe` from the [latest release](../../releases/latest).
2. Run it; the app is installed and opens. Nothing else needs to be installed; `yt-dlp` and `ffmpeg` are included.
3. For the browser extension: **Settings > Browser > Add extension**.

Windows 10 (1809) or later, 64-bit. The app is not signed, so Windows may show a warning at the first start.

The app tells you about a new version and updates itself if you want it to. To use it without installing, extract
`win-x64.zip` to a folder and start `CengaverDM.App.exe`; that copy does not update itself.

> [!NOTE]
> Settings and the download list are kept in `%LocalAppData%\CengaverDM`. Data from versions before beta 5
> is copied there on the first start.

## Browser extension

In Edge, install the extension from the [Edge Add-ons store](https://microsoftedge.microsoft.com/addons/detail/cengaverdm-link-catcher/nhbgnjbdlamjbigifbcmodjfndcanbkc). The extension also comes with the app and works in Chrome too.

## Privacy

Performance records stay on your computer. Full addresses, credentials and file paths are not recorded. The browser extension has its own [privacy policy](PRIVACY.md).

The installed app asks GitHub for a new version at start and once a day. You can turn this off in **Settings > About**.

[Report a problem](../../issues) · [Extension privacy policy](PRIVACY.md) · [Third-party licences](THIRD_PARTY_NOTICES.md)

This repository holds the releases and the introduction of the app, not its source code.

<sub>Video that needs a login, has DRM or is limited to a region may not download. Only download content you have the right to.</sub>
