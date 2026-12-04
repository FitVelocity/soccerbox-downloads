# SoccerBox ⚽

Football on your desktop, one click away. Upcoming fixtures, a live board that only shows games you can actually watch, and a distraction-free player.

<p align="center">
  <a href="https://github.com/FitVelocity/soccerbox-downloads/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/FitVelocity/soccerbox-downloads?label=latest&style=flat-square"></a>
  <img alt="macOS" src="https://img.shields.io/badge/macOS-12%2B-lightgrey?style=flat-square">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%2F11-0078D4?style=flat-square">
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

Prefer a manual install? Grab `SoccerBox-mac-universal.dmg` or `SoccerBox-win-x64.exe` from **[Releases](https://github.com/FitVelocity/soccerbox-downloads/releases/latest)**.

## First run

A short welcome card asks which clubs you follow — tap a few and you're done. No account, no sign-up, no analytics.

## What you get

- **Live board** — up to five games, numbered #1 → #5, ranked by whether the stream actually loads. Each tile says **WORKS** or **NO LINK**, so you stop clicking dead links.
- **Your teams** — pinned with their next fixture, kickoff time and a countdown. When one is live, the app opens it for you (toggleable).
- **Upcoming schedule** — fixtures with day, time and countdown. Informational only: no "stream starts in 10 minutes" dead ends.
- **Focused player** — the game fills the window, the clutter doesn't. **Esc** stops playback and takes you back.
- **TV mode** — `F10` for a 10-foot layout; `F11` fullscreen; arrow keys and `Enter` work like a remote.
- **Remembers everything** — teams, TV mode, window size and position.
- **Stays current** — the footer shows the version and checks for newer releases.

## Requirements

- **macOS 12+** (Apple Silicon and Intel share one DMG) or **Windows 10/11 (x64)**
- An internet connection

## Notes

- SoccerBox doesn't host or redistribute video; it's a viewer.
- Builds aren't notarized/signed by a platform vendor. The one-line installers avoid the usual warnings; a manual install needs one "Open Anyway" (macOS) or "More info → Run anyway" (Windows) the first time.
- To reset the app, quit it and remove its settings folder: `~/Library/Application Support/SoccerBox` on macOS, `%APPDATA%\SoccerBox` on Windows.
