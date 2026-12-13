# GT7 Daytona Auto — PS5 / PS4 Control Center

100% local, zero-LLM **Gran Turismo 7 Daytona Tri-Oval AFK Wall-Ride** & Remote Play Control Center for **PS5 / PS5 Pro** and **PS4 / PS4 Pro** on Windows 10/11.

### [⬇ Download Latest Windows Installer (`GT7-Daytona-Auto-Setup.exe`)](https://github.com/TyTechSci/gt7-daytona-auto/releases/latest/download/GT7-Daytona-Auto-Setup.exe)
*(Or view all release notes & quick-update bundles on the [**Releases Page**](https://github.com/TyTechSci/gt7-daytona-auto/releases/latest))*

---

## Features

- **Single Taskbar Window (Zero Desktop Clutter)**: `chiaki-ng` runs invisibly in the background (`0` extra taskbar icons, `0` focus stealing, `0` audio bleed) while live GT7 video and race telemetry stream directly inside **GT7 Daytona Auto** (`0%` video preview CPU while minimized).
- **Zero OS Controller Takeover**: Uses an isolated in-process SDL2 bridge inside `chiaki.exe`—no ViGEmBus driver required, and Steam, Windows, mouse/keyboard, and physical racing wheels are **never** touched.
- **Start from Anywhere**: Click **`▶ Start Daytona Auto-Grind`** from the **GT7 World Map**, **Garage**, **Daytona Pre-Race Lobby**, **Paused Mid-Race**, **Post-Race Results**, or **PS5 Home**—local ONNX OCR detects your screen and routes automatically:
  1. Picks **`Beat '91`** from Garage Favorites (`PP ▲ Ascending` sort).
  2. Loads your Low-PP entry sheet (`AFK Low PP`), enters **Daytona Custom Race**, and loads your saved Super Formula grid preset (`Cash sf19`).
  3. Swaps to your High-PP race sheet (`AFK High pp`) in the Pre-Race Lobby, sets **Automatic + `TCS=0` + `Countersteer=Off` + `ASM=Off`**, and loops 30-lap Clean Race grinds (~`1.4M+ Cr./hr`).
  4. Restores your personal driving assists (`Manual`, `TCS`, `ASM`, `Countersteer`) automatically when parked or finished.
- **24-Hour Self-Healing**: Prevents Windows idle PC sleep overnight (while allowing monitors/OLEDs to sleep), auto-recovers frozen Remote Play streams & disconnect pause menus (`Continue`), reverse-unsticks barrier stalls, and blocks post-race Replay traps.
- **Built-In Setup Guides & Auto-Updater**: Includes a step-by-step **1-Time Remote Play Pairing Wizard**, the full **Honda Beat '91 (`K20C1` swap) & ~84 km/h Super Formula Grid Build Guide**, **1-click in-app updates**, and **100% uncompiled Python source** (`AGENTS.md` included) so you can customize anything with Google Antigravity, Cursor, Claude Code, or VS Code.

---

## Quick Install & First Run (2 Minutes)

1. Download and double-click **[`GT7-Daytona-Auto-Setup.exe`](https://github.com/TyTechSci/gt7-daytona-auto/releases/latest/download/GT7-Daytona-Auto-Setup.exe)**.
   - *Windows SmartScreen note*: Because this is a free community tool without a commercial code-signing certificate, Windows may show *"Windows protected your PC"* on first run — click **`More info` → `Run anyway`** (no Administrator privileges required; installs cleanly to `%LOCALAPPDATA%\Programs\GT7DaytonaAuto` with Start Menu shortcut & Uninstaller).
2. **Pair Remote Play (Once)**: Open **Tab 2 (`1-Time Remote Play Setup`)** and follow the 3 steps to link your PS5 or PS4 with an 8-digit Remote Play PIN.
3. **Verify Car & Grid Setup (Once)**: Open **Tab 3 (`Beat '91 & SF Grid Build Guide`)** to check your Low-PP / High-PP sheet names, ~`84 km/h` Super Formula preset, and **GT7 Controller Steering Sensitivity = `10`**.
4. **Race**: Leave GT7 on the World Map (or Pre-Race Lobby), click **`▶ Start Daytona Auto-Grind`**, and minimize the window to your taskbar!
