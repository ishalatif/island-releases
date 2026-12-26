# Island for Windows

Minimalist floating Notch / Dynamic Island utility for Windows — Media & Synced Lyrics, Apps Launcher, Voice Changer, Caffeine, Clipboard History, File Shelf, Offline File Converter & Merge PDF, Screen OCR, Phone QR Transfer, Focus & Ambient, and Interactive Pet Companion.

## Download

Download the latest Windows installer (`.exe`) from the **[Releases](https://github.com/ishalatif/island-releases/releases/latest)** page:

1. Download **`Island_<version>_x64-setup.exe`**
2. Run the installer once.
3. Future updates install automatically inside Island (**Settings → Size → Check Update**).


# Island

A minimalist, **Dynamic Island** utility overlay for Windows built with **Tauri 2.0 + Rust** on the native backend and **React + TypeScript + Vite + Tailwind CSS v4** on the frontend.

[![Latest Release](https://img.shields.io/github/v/release/ishalatif/island-releases?label=Download%20Latest&color=2563eb)](https://github.com/ishalatif/island-releases/releases/latest)
[![Platform: Windows](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6)](https://github.com/ishalatif/island-releases/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

<p align="center">
  <img src="docs/screenshots/01-compact-split-pill.png" alt="Island Split Pill — Focus Timer with Circular Progress Ring and Detached Media Bubble" width="620" />
</p>

## What is `island-releases`?

Island uses a two-repository setup so users can download installers and receive automatic updates cleanly without cloning the source code:

| Repository | Purpose |
| --- | --- |
| **`ishalatif/POPUP`** *(this repo)* | Full source code (Tauri 2.0 + Rust + React/TypeScript), unit tests, CI, and release workflow. |
| **[`ishalatif/island-releases`](https://github.com/ishalatif/island-releases)** | Public distribution repository hosting signed Windows NSIS installers (`Island_*_x64-setup.exe`) and the auto-updater manifest (`latest.json`). |

Whenever a new version tag (e.g. `v0.3.0`) is pushed to `POPUP`, GitHub Actions automatically verifies all tests, compiles & signs the Windows installer, and publishes it to [`ishalatif/island-releases`](https://github.com/ishalatif/island-releases/releases/latest).

## Download & Installation Guide (Windows)

### 1. Download the Installer
1. Open the official public releases page: **[Download Island Latest Release (`ishalatif/island-releases`)](https://github.com/ishalatif/island-releases/releases/latest)**.
2. Scroll down to the **Assets** section and download the Windows installer file:
   - **`Island_0.3.0_x64-setup.exe`** *(or the newest `Island_*_x64-setup.exe` listed)*.

### 2. Install on Windows 10 / 11
1. Double-click the downloaded `Island_*_x64-setup.exe` file.
2. If **Windows Defender SmartScreen** shows *"Windows protected your PC"*, click **More info** → **Run anyway** *(this appears on unsigned/indie Windows apps without a paid EV code-signing certificate; all builds are compiled directly via GitHub Actions from this repository)*.
3. Complete the setup wizard — **Island** will appear at the top center of your screen and stay accessible from the **Windows System Tray**.
4. Use these essential shortcuts right away:
   - **`Alt + Space`** — Toggle / expand Island
   - **`Ctrl + K`** — Open Command Palette (App search, Smart Converter, Generators)
   - **`Alt + M`** — Hardware Global Mic Mute / Unmute
   - **`Alt + P`** — Screen-Share Privacy Shield
   - **`Alt + T`** — Pin / Unpin active window Always-on-Top

### 3. Auto-Update Inside the App
Once installed, you never need to download future versions manually:
1. Click the Island pill (or press **`Alt + Space`**) to expand it.
2. Open **Settings** (sliders icon) → switch to the **System** sub-tab.
3. Click **Check Update** — Island checks `latest.json` on [`ishalatif/island-releases`](https://github.com/ishalatif/island-releases/releases/latest), verifies the cryptographic signature, and installs the newest version automatically.

<p align="center">
  <img src="docs/screenshots/05-settings-update.png" alt="Island Settings System Tab — Global Shortcuts, Check Update, and 1-File Backup" width="560" />
</p>

## Screenshots

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/02-media-expanded.png" alt="Island Media Controls and 3-Zone Navigation Bar" />
      <br />
      <sub><strong>Now Playing & 3-Zone NavBar</strong> — Windows SMTC media controls, lyrics & quick module switcher</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/03-pet-color-studio.png" alt="Island Pet & Custom Color Studio" />
      <br />
      <sub><strong>15 Colorful Pets & Color Studio</strong> — Signature palettes, pastel swatches, custom hex & rosy blush</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/04-command-palette.png" alt="Island Command Palette and Smart Converter" />
      <br />
      <sub><strong>Command Palette (<code>Ctrl+K</code>)</strong> — Instant percentage/unit/timezone converter, generators & quick actions</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/05-settings-update.png" alt="Island Settings Auto-Update and 1-File JSON Backup" />
      <br />
      <sub><strong>Auto-Update & 1-File Backup</strong> — Check for updates from <code>island-releases</code> or export/restore settings</sub>
    </td>
  </tr>
</table>

## Highlights

- **Native Windows SMTC Media & Synced Lyrics**: Controls Spotify, Chrome, Edge, Firefox, Apple Music, and VLC with live album art, dynamic album-art accent glow, scrubbing, multi-session switching, and synced LRCLIB lyrics.
- **iOS-Style Split Pill, Live Privacy Dots & Idle Weather**: Dual Live Activities split into a primary pill + detached secondary bubble, inline Play/Pause/Next & Timer progress ring on the collapsed pill, live Camera (🟢) & Mic (🟠) active-app indicators with call duration & inline Mute, plus optional Weather (`☀️ 29°`) in the Idle Pill.
- **DPI-Aware Notch / Floating Pill Overlay**: Click-through transparent overlay that docks to the top edge (`notch`) or floats freely (`pill`), supports 4 themes (`Matte`, `Glass`, `Midnight`, `Light`), auto-hides in fullscreen apps, and toggles with `Alt + Space`.
- **Command Palette (`Ctrl + K`)**: Instant search across pinned/installed apps, inline math & smart unit/tax/timezone converter (`15% of 450000`, `14:00 utc to wib`, `caffeine 45m`), instant generators (`pw 16`, `uuid`, `qr https://...`), saved snippets, clipboard history, tabs, and quick OS actions.
- **Hardware Mic Guard, Privacy Shield & Pin Any Window**: 1-click Windows Core Audio hardware mic mute (`Alt+M`), 1-click Screen-Share Privacy Shield (`Alt+P`) that hides desktop icons and masks Notes/Clipboard, and Always-on-Top **Pin Any Window** (`Alt+T`).
- **Live Device & Schedule Pills**: Animated live pill notifications for battery charging/low/full states, Bluetooth/audio output changes, and upcoming `.ics` class/meeting countdowns with 1-click Join links.
- **Modular Utility Suite** (enable or hide any module from **Settings → Features**):
  - **Apps Launcher & 1-Click Work Modes**: Pin installed Windows Start apps (with native icon extraction) or web URLs, and trigger customizable 1-click workspaces (**Cafe WFA**, **Deep Work**, **Client Call**) that combine apps with Shield, Ambient, Caffeine, Focus, and Shift Clock-In.
  - **Real-Time Voice Changer & Soundboard**: Web Audio pitch shifting & presets (Deep, Chipmunk, Robot, Radio, Cave, Demon), VB-Cable routing, WAV recording, up to 8 custom soundboard pads, and pet lip-sync.
  - **Caffeine (Keep Awake)**: Timed presets, **Custom Timer (1–720 min)**, indefinite, or automatic keep-awake while downloads or archive extractions (WinRAR, 7-Zip, Bandizip, etc.) are running.
  - **Clipboard 2.0 & Snippets**: Persistent text, link, and image (`CF_DIB`) history with pinning, thumbnail previews, and reusable saved text snippets.
  - **Magic Drop Zone, File Shelf, Offline PDF Pro & Phone QR AirDrop**: Drag-and-drop directly onto the Notch for instant Compress PDF / Convert / Merge / QR actions, plus offline conversion (Images, PDF, DOCX, CSV, JSON, Markdown, HTML, ZIP) and LAN QR transfer between phone and PC.
  - **Quick Notes & Daily Tasks**: Auto-saved scratchpad, daily checklist with due badges, and **1-click Copy Daily Standup**.
  - **Quick Tools**: Safe math calculator, Windows WinRT screen OCR, eyedropper color picker, quick screenshot, and offline **Text Cleaner** (PDF line-break fix, JSON pretty-print, URL/Email extractor, word counter).
  - **Pet & Mini-Game** *(dedicated tab)*: 15 colorful desktop companions (`Cat`, `Dog`, `Bunny`, `Fox`, `Frog`, `Owl`, `Penguin`, `Robot`, `Blob`, `Panda`, `Shiba`, `Duck`, `Bear`, `Ghost`, `Dragon`) with a **Custom Color Studio** (signature colors, swatches, custom hex picker & rosy blush), XP/leveling, unlockable accessories, cursor gaze tracking, and Pet Jump mini-game.
  - **Wellness & Breaks** *(dedicated tab)*: Hydration tracker & streak, 20-20-20 eye-break coach, 1-min Box Breathing orb, and Spin-the-Wheel office decision maker (+Pet XP).
  - **Privacy & Guard** *(dedicated tab)*: Hardware Mic Guard (`Alt+M`), Always-on-Top Pin Window (`Alt+T`), and Screen-Share Privacy Shield (`Alt+P`) with configurable rules (Hide Desktop Icons, Mask Notes/Clipboard, Auto-Pause Media).
  - **System HUD** *(Overview & Network)*: Live CPU, RAM, Battery (with ETA & Saver status), real-time Wi-Fi/Ethernet ↓/↑ speed, Offline/Online pill toasts, Wi-Fi SSID & Local IP, Quick Ping test, Disk `C:` space, Uptime, Task Manager shortcut, Speaker Volume, and Laptop Brightness slider.
  - **Focus, Shift, World Clocks & Schedule**: Pomodoro focus timer (custom duration), ambient soundscapes, **Flexible Shift Tracker** (Clock-In/Break/Clock-Out + finish ETA + `+30 Pet XP`), live **World Clocks** with day/night & working-hours badges, and `.ics` schedule countdowns.
- **Built-In Auto-Updater & 1-File Backup**: Signed NSIS Windows releases with in-app update checks plus 1-click JSON export/import backup in **Settings → System**.

