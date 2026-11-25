<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Main UI</h1>
</div>

## Overview

The main window is a single custom-drawn dark panel (380x520, acrylic blur, rounded corners). Everything is rendered with GDI+ - no standard controls - with smooth frame-rate-independent animations. The custom title bar includes **Activity Log** (left), the app icon (`About` tooltip + click to open About), **Search** (right), and **Close** (left-click hides to tray, right-click minimizes).

## Pages

Navigation is a 6-tab bar (icons expand on hover):

```mermaid
flowchart TD
    NAV["Tab bar"] --> P0["General"]
    NAV --> P1["Auto+Utils"]
    NAV --> P2["Misc"]
    NAV --> P3["Advanced"]
    NAV --> P4["Statistics"]
    NAV --> P5["Webhook"]
```

### Page 0 - General

Full-width `Switch to Simple Mode` bar at the top (below tabs, above `Interval`) • `Interval` dropdown (+ play button = Test action) • `Action` dropdown (+ gear = delays) • `Multi-Instance bypass` toggle (+ mutex status chip, gear = [Multi-Instance Delay](Multi-Instance)) • `Macros` row (open wizard, clock = Interval Macros toggle) • `Instance Manager` row • `Timings` row (live overlay).
Bottom banners: **Update Available**, **mutex banner** (error/success), **Discord/announcement banner**.
Shared bottom bar: **Wiki** (left), version or live AFK status (center), **Support** (right, hidden while Anti-AFK is running). While Anti-AFK runs, the **Start / Stop** button shows the detected instance count on the left (`1 Instance` / `N Instances` on hover) and next-action countdown on the right (`Next action in MM:SS` on hover).

### Page 1 - Auto+Utils

Toggles with inline buttons: `Auto-start Anti-AFK`, `Auto-Reconnect` (+manual check +interval gear -> sub-window), `Auto Reset (Esc+R+Enter)` (+run now), `Hide/Show Roblox` (+Show +Hide buttons), `Enable Opacity (70%)` (+pencil to set Opacity % +session opacity toggle), `Grid Roblox` (+settings +snap now), `Auto-Mute Roblox` (+session mute toggle +unmute-on-focus), `FPS Capper (CPU Limiter)` (+session FPS capper toggle +gear -> settings panel), `RAM Cleaner` (+clean now +session runtime toggle +gear -> sub-window).
_Note: In Auto+Utils, main row toggles configure automatic engagement upon Anti-AFK start/stop, whereas the compact icon buttons act as independent runtime toggles for the current session without requiring Anti-AFK to be active._

### Page 2 - Misc

`Update/Announcement Checker`, `Close All Roblox`, `Do not sleep`, `I can forget`, `Skip active`, `Fish/Void/Bloxstrap Integration`, `Restore Window` dropdown, `Screen Saver` row (+start/stop +pin), and **Import / Export** settings buttons.

### Page 3 - Advanced

`User Interface` row (gear opens the interface preferences panel: splash, acrylic, animations, notifications, on-top, corners, hide General rows; `mini` toggles Mini Widget) • `Status Bar` (+pin-to-primary-monitor, top/bottom, settings gear) • `Custom Process Search` (+names gear + exclude-builtin) • `User-Safe Mode` dropdown • `Action Delays & Repeats` row • `Hotkeys` row (off by default; opens 4 global hotkeys panel) • `Crash Watchdog` toggle (off by default, Advanced-only) • `Mini Widget` row (toggle + gear -> 9-toggle panel) • `Switch to Simple Mode` row • red **Reset All Settings** button.

The former Advanced dropdowns moved into their own sub-windows: **Multi-Instance Delay** (gear on the General page Multi-Instance row), **RAM Cleaner** and **Reconnect Interval** (gear icons on the Auto+Utils page).

### Page 4 - Statistics

Eight counter rows ([details](Statistics)) + Reset Statistics.

### Page 5 - Webhook

Enable toggle → URL input → `Paste | Clear | Send Test` → scrollable event toggles ([details](Discord-Webhooks)).

## Overlay panels

Panels slide over the content with a crossfade; the Start button morphs into `BACK`.

| Panel                   | Opens from                    | Contains                                                                                                                                                     |
| ----------------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Grid Settings           | Page 1 gear / tray            | mode dropdown (Auto fit / fixed size / columns / rows / width / height), spacing, force-small, all-monitors, 4:3 ratio, grid [hotkey](Global-Hotkeys)        |
| Multi-Instance Delay    | General gear / tray           | presets 0-10 s or custom ms pause between windows                                                                                                            |
| RAM Cleaner             | Page 1 gear / tray            | mode dropdown, cycle time, RAM limit                                                                                                                         |
| Reconnect Interval      | Page 1 gear / tray            | Off (main cycle) / 30 s - 10 min / custom seconds                                                                                                            |
| User Interface          | Page 3 gear                   | 9 toggles: Disable Splash-Screen / Acrylic Blur / UI Animations / Tray Notifications, Keep Window On Top, Disable Rounded Corners, Hide General texts/switch |
| Hotkeys                 | Page 3 row                    | 4 global hotkeys (Start/Stop, Grid Snap, Cycle Focus, Show/Hide) with enable toggles and key capture                                                         |
| Mini Widget             | Page 3 gear                   | 9 toggles for visible elements, position saving, and startup open; compact floating strip                                                                    |
| Activity Log            | Title bar (left)              | live session/action/reconnect/watchdog log                                                                                                                   |
| Search                  | Title bar (right)             | quick settings search with jump & highlight                                                                                                                  |
| Status Bar Settings     | Page 3 gear                   | icon/brand + 5 event toggles                                                                                                                                 |
| Action Delays & Repeats | General gear / Advanced       | preset + 4 numeric dropdowns                                                                                                                                 |
| FPS Capper              | Page 1 gear                   | mode, FPS preset, CPU %, period, unlock-on-focus                                                                                                             |
| Timings                 | General row                   | live countdowns & counters                                                                                                                                   |
| Welcome / Preview info  | auto once on v4 / pre-release | v4.1.0 changelog / build notes, known issues, links                                                                                                          |
| Macros wizard           | General -> Macros             | record flow ([Macros](Macros))                                                                                                                               |

## Simple Mode

Simple Mode is enabled **by default** on fresh installs (`SimpleMode = 1`) and replaces the 6-tab layout with a compact, 2-column bento tile UI:

- **Header**: `Simple Mode` title and an **Advanced Mode** button to switch to the full 6-tab interface.
- **Top row**: **Interval** and **Action** dropdown cards (excluding `Macros Only`).
- **Grid tiles**: **Multi-Instance Bypass** (with clickable mutex status badge), **Auto-Reconnect**, **FPS Capper** (gear opens quick settings popup), **RAM Cleaner** (gear opens quick settings popup), **Skip Active**, and **User-Safe** (`Off` / `Legacy` / `Beta` dropdown).
- **Bottom area**: **Update Available** (when present), **Announcement / Join our Discord** banner, and the shared bottom bar (`Wiki`, version / live status, `Support`, `Start`/`Stop`).
- **Advanced feature pause**: Switching into Simple Mode pauses active Advanced-only features (`Auto-start`, `Auto Reset`, `Hide/Show`, `Opacity`, `Grid`, `Auto-Mute`, `Do Not Sleep`, `Discord Webhook`, `Interval Macros`, `Macros Only`, `I Can Forget`, `Crash Watchdog`) without erasing their saved settings, and prompts with a confirmation list if any of them are enabled.

## Legacy UI mode

`Use Legacy UI (Tray)` (tray menu) disables the main window entirely; the full [tray menu](System-Tray) becomes the configuration UI. Switching back reopens the window immediately.

## Design internals

- **Dark theme everywhere:** immersive dark title bars via `DwmSetWindowAttribute`, dark native menus (`SetPreferredAppMode`), custom-drawn dropdown popups (`ShowCustomComboPopup`) across all selectors, custom-drawn message boxes, acrylic backdrop.
- **Animations:** exponential smoothing scaled by measured frame time - identical feel on 30/60/144 Hz displays, including animated crossfades between Simple Mode and Advanced Mode.
- **DPI:** process uses `GDI-Scaled` DPI awareness (`SetProcessDpiAwarenessContext((HANDLE)-5)`); main UI fonts and layout scale from system DPI (`GetDpiForSystem`), while the Status Bar scales per monitor (`GetDpiForMonitor`).
- **Help:** every row/tile has a `?` chip opening an explanation dialog - the docs live inside the app too.

---

Related: [Splash Screen & Onboarding](Splash-Screen-and-Onboarding) • [System Tray](System-Tray)
