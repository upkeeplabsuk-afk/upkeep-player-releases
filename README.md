<p align="center">
  <img src="assets/banner.png" alt="Upkeep Player" width="100%">
</p>

# Upkeep Player downloads

**Television, your way.** Upkeep Player is an IPTV player for macOS, Windows, Linux and Android TV. Add your own M3U playlist or Xtream login to watch live channels, browse the TV guide, resume movies and series, and search everything in one place.

## Features

- **Live TV:** groups, quick channel changes, rename, renumber or hide channels, backup streams when a channel fails, and an "All playlists" view.
- **TV guide:** a full programme grid, reminders, and catch-up from your provider's archive (Xtream playlists).
- **Movies and series:** resume, next episode, one poster per title in your language, filters, A–Z jump and a poster menu.
- **Search:** one search across channels, movies, series and the TV guide.
- **Watching extras:** picture shape per channel, sleep timer, picture-in-picture, stream info, speed and subtitle controls.
- **Settings:** languages, light and dark theme, text size, parental control and backup.
- **Everywhere:** macOS, Windows, Linux (Arm64 too) and Android TV, Google TV and Fire TV.

## Download

Untested so far: Windows, Linux, Fire TV Sticks and Intel Macs.

Go to the [latest release](../../releases/latest) and pick the file for your system:

| System | File |
|---|---|
| macOS 12+ | `.dmg` |
| Windows 10/11 x64 | `-setup.exe` or `-portable.zip` |
| Linux | `.deb`, `.rpm`, `.AppImage` or `.flatpak` (see "Which Linux file do I need?" below) |
| Android TV, Google TV, Fire TV | `-android-universal.apk` (not sure? use this one) |

The apps are unsigned for now, so macOS and Windows will show a one-time warning. macOS: System Settings → Privacy & Security → **Open Anyway**. Windows: **More info → Run anyway**.

## Which Linux file do I need?

First find out two things:

- **Your processor.** Open a terminal and type `uname -m`. `x86_64` means an ordinary
  Intel or AMD PC: use the files with `x86_64` or `amd64` in the name. `aarch64` means a
  64-bit ARM machine (Raspberry Pi 5 with 64-bit Raspberry Pi OS, ARM laptops, Asahi
  Linux on a Mac): use the files with `aarch64` or `arm64`.
- **Your system.** Most people know it from the name they installed (Ubuntu, Linux Mint,
  Fedora…).

| Your system | Download | How to install |
|---|---|---|
| Ubuntu 22.04 or newer, Linux Mint 21+, Pop!_OS, Zorin, elementary OS, Debian 12+, Raspberry Pi OS (64-bit), ChromeOS Linux | `upkeep-player_<version>_amd64.deb` (or `_arm64.deb`) | Double-click it, or run `sudo apt install ./upkeep-player_<version>_amd64.deb` |
| Fedora | `upkeep-player-<version>-1.x86_64.rpm` (or `.aarch64.rpm`) | `sudo dnf install ./upkeep-player-…rpm` |
| Anything else (Arch, Manjaro, EndeavourOS…), or not sure | `Upkeep-Player-<version>-x86_64.AppImage` (or `-aarch64.AppImage`) | Make it runnable (right-click → Properties → "Allow executing", or `chmod +x Upkeep-Player-…AppImage`), then double-click it |
| You prefer Flatpak | `Upkeep-Player-<version>-x86_64.flatpak` (or `-aarch64.flatpak`) | See the Flatpak instructions (`flatpak install --user ./Upkeep-Player-…flatpak`) |

All of these work on systems from about 2022 onwards (they need glibc 2.35 or newer).
Older systems (Ubuntu 20.04, Debian 11 and earlier) are not supported.

- **Updating:** install the new file the same way; your playlists and settings stay.
- **No password store?** On a few setups (KDE without KDE Wallet, very minimal desktops) the
  app can't save passwords. It still works, but asks for them each time it starts.
- **Black or stuttering video?** Settings → Player → Hardware decoding: try **Off**, or the
  choice for your graphics card (VA-API for Intel/AMD, NVDEC for NVIDIA). The app also tries
  again without hardware decoding by itself when a channel won't start.
- **Where your data is:** `~/.local/share/upkeep-player` (it used to be in your Documents
  folder and is moved there automatically; the old file is kept as `zapper.sqlite.moved`).

## Getting started

1. Download the file for your system.
2. Open Upkeep Player and choose **Add playlist**.
3. Paste your M3U link, or enter your Xtream login details.

## Your content, your provider

Upkeep Player is a player only. It doesn't include or supply any channels, playlists or other content. You need your own playlist or login from a provider you have the right to use. Your playlists and passwords stay on your device.

## Feedback and support

Found a problem? [Open an issue](../../issues/new) and tell us your system, the app version, and what happened.

Version 1.0.0 was published under the earlier name, Zapper.
