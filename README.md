# SoccerBox ⚽

Football one click away — on your laptop and on your TV. Upcoming fixtures, a live board that only shows games you can actually watch, and a distraction-free player.

<p align="center">
  <a href="https://github.com/FitVelocity/soccerbox-downloads/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/FitVelocity/soccerbox-downloads?label=latest&style=flat-square"></a>
  <img alt="macOS" src="https://img.shields.io/badge/macOS-12%2B-lightgrey?style=flat-square">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%2F11-0078D4?style=flat-square">
  <img alt="Android TV" src="https://img.shields.io/badge/Android%20TV-8.0%2B-3DDC84?style=flat-square">
  <img alt="iOS" src="https://img.shields.io/badge/iOS-15%2B%20(sideload)-lightgrey?style=flat-square">
</p>

## Install

**macOS**

```bash
curl -fsSL https://github.com/FitVelocity/soccerbox-downloads/releases/latest/download/install.sh | bash
```

**Windows** (PowerShell)

```powershell
irm https://github.com/FitVelocity/soccerbox-downloads/releases/latest/download/install.ps1 | iex
```

Either one installs the app for the current user and opens it. Re-run the same command to update.

**Android TV / Google TV** — download [`SoccerBox-tv.apk`](https://github.com/FitVelocity/soccerbox-downloads/releases/latest/download/SoccerBox-tv.apk), then either:

- install it with the **Downloader** app on the TV (enter that URL; allow installs from unknown sources), or
- from a computer with `adb`: `adb connect <tv-ip>:5555 && adb install -r SoccerBox-tv.apk`

**iPhone / iPad** — download [`SoccerBox-ios.ipa`](https://github.com/FitVelocity/soccerbox-downloads/releases/latest/download/SoccerBox-ios.ipa) and sideload it with **Sideloadly** or **AltStore** using your own Apple ID (free Apple IDs need re-signing every 7 days; no App Store, no TestFlight).

Prefer a manual install? Grab `SoccerBox-mac-universal.dmg`, `SoccerBox-win-x64.exe`, `SoccerBox-tv.apk` or `SoccerBox-ios.ipa` from **[Releases](https://github.com/FitVelocity/soccerbox-downloads/releases/latest)**.

## First run

A short welcome card asks which clubs you follow — tap a few and you're done. No account, no sign-up, no analytics.

## What you get

- **Live board** — up to five games, numbered #1 → #5, ranked by whether the stream actually loads. Each tile says **WORKS** or **NO LINK**, so you stop clicking dead links.
- **Your teams** — pinned with their next fixture, kickoff time and a countdown. When one is live, the app opens it for you (toggleable).
- **Upcoming schedule** — fixtures with day, time and countdown. Informational only: no "stream starts in 10 minutes" dead ends.
- **Focused player** — the game fills the window, the clutter doesn't. **Esc** stops playback and takes you back.
- **TV mode** — `F10` for a 10-foot layout; `F11` fullscreen; arrow keys and `Enter` work like a remote.
- **Android TV app** — same board in horizontal rows: D-pad left/right to browse, **OK** to watch, **Back** to return. Games open full-screen; no mouse needed.
- **iPhone / iPad app** — live games and upcoming fixtures, search, followed teams with their next game, a first-run tour, and a full-screen player with play/pause, ±10 s and a seek bar.
- **Remembers everything** — teams, TV mode, window size and position.
- **Stays current** — the footer shows the version and checks for newer releases.

## Requirements

- **macOS 12+** (Apple Silicon and Intel share one DMG), **Windows 10/11 (x64)**, **Android TV / Google TV 8.0+**, or **iOS 15+** (sideload)
- An internet connection

## Notes

- SoccerBox doesn't host or redistribute video; it's a viewer.
- Builds aren't notarized/signed by a platform vendor. The one-line installers avoid the usual warnings; a manual install needs one "Open Anyway" (macOS) or "More info → Run anyway" (Windows) the first time. Android TV asks once for permission to install unknown apps.
- To reset the app, quit it and remove its settings folder: `~/Library/Application Support/SoccerBox` on macOS, `%APPDATA%\SoccerBox` on Windows.
