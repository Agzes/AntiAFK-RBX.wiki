<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Main UI</h1>
</div>

## Overview

The main window is a single custom-drawn dark panel (380x520, acrylic blur, rounded corners). Everything is rendered with GDI+ - no standard controls - with smooth frame-rate-independent animations. Closing the window hides it to the tray; it never exits.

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

`Interval` dropdown (+ play button = Test action) • `Action` dropdown (+ gear = delays) • `Multi-Instance bypass` toggle (+ mutex status chip, gear = [Multi-Instance Delay](Multi-Instance)) • `Macros` row (open wizard, clock = Interval Macros toggle) • `Instance Manager` row • `Timings` row (live overlay) • `Simple Mode` toggle.
Bottom banners: **Update Available**, **mutex banner** (error/success), **Discord/announcement banner**.

### Page 1 - Auto+Utils

Toggles with inline buttons: `Auto-start Anti-AFK`, `Auto-Reconnect` (+manual check +interval gear → sub-window), `Reset in all (Esc+R+Enter)` (+run now), `Hide/Show Roblox` (+Show +Hide buttons), `Enable Opacity (70%)` (+session opacity toggle), `Grid Roblox*` (+settings +snap now), `Mute Roblox` (+session mute toggle +unmute-on-focus), `Auto FPS Capper (CPU Limiter)` (+session FPS capper toggle +gear → settings panel), `Auto RAM Cleaner` (+clean now +session runtime toggle +gear → sub-window).
_Note: In Auto+Utils, main row toggles configure automatic engagement upon Anti-AFK start/stop, whereas the compact icon buttons act as independent runtime toggles for the current session without requiring Anti-AFK to be active._

### Page 2 - Misc

`Update/Announcement Checker`, `Close All Roblox`, `Do not sleep`, `I can forget`, `Skip active`, `Fish/Void/Bloxstrap Integration`, `Restore Window` dropdown, `Screen Saver` row (+start/stop +pin), and **Import / Export** settings buttons.

### Page 3 - Advanced

`User Interface` row (gear opens the interface preferences panel: splash, acrylic, animations, notifications, on-top, corners) • `Status Bar*` (+pin-to-primary-monitor, top/bottom, settings gear) • `Custom Process Search` (+names gear + exclude-builtin) • `User-Safe Mode` dropdown • `Action Delays & Repeats` row • `Hotkey` row (combo + pencil + enable switch) • red **Reset All Settings** button.

The former Advanced dropdowns moved into their own sub-windows: **Multi-Instance Delay** (gear on the General page Multi-Instance row), **RAM Cleaner** and **Reconnect Interval** (gear icons on the Auto+Utils page).

### Page 4 - Statistics

Eight counter rows ([details](Statistics)) + Reset Statistics.

### Page 5 - Webhook

Enable toggle → URL input → `Paste | Clear | Send Test` → scrollable event toggles ([details](Discord-Webhooks)).

## Overlay panels

Panels slide over the content with a crossfade; the Start button morphs into `BACK`.

| Panel                   | Opens from                      | Contains                                                                                                                                              |
| ----------------------- | ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Grid Settings           | Page 1 gear / tray              | mode dropdown (Auto fit / fixed size / columns / rows / width / height), spacing, force-small, all-monitors, 4:3 ratio, grid [hotkey](Global-Hotkeys) |
| Multi-Instance Delay    | General gear / tray             | presets 0-10 s or custom ms pause between windows                                                                                                     |
| RAM Cleaner             | Page 1 gear / tray              | mode dropdown, cycle time, RAM limit                                                                                                                  |
| Reconnect Interval      | Page 1 gear / tray              | Off (main cycle) / 30 s - 10 min / custom seconds                                                                                                     |
| User Interface          | Page 3 gear                     | 6 toggles: Disable Splash-Screen / Acrylic Blur / UI Animations / Tray Notifications, Keep Window On Top, Disable Rounded Corners                     |
| Status Bar Settings     | Page 3 gear                     | icon/brand + 5 event toggles                                                                                                                          |
| Action Delays & Repeats | General gear / Advanced         | preset + 4 numeric dropdowns                                                                                                                          |
| FPS Capper              | Page 1 gear                     | mode, FPS preset, CPU %, period, unlock-on-focus                                                                                                      |
| Timings                 | General row                     | live countdowns & counters                                                                                                                            |
| About / Preview info    | auto once per pre-release build | build notes, known issues, links                                                                                                                      |
| Macros wizard           | General → Macros                | record flow ([Macros](Macros))                                                                                                                        |

## Simple Mode

A one-toggle decluttering layer: advanced rows are dimmed and clicking them jumps to the Simple Mode switch instead. Hidden: Hide/Show, Opacity, Grid, Mute, Auto Reset, Restore Window, I can forget, Skip active, Bloxstrap integration, Instance Manager, Custom Process Search, Multi-Instance delay, Action Delays, Hotkey. Kept visible: interval/action, User-Safe, auto-start/reconnect, multi-instance bypass, Do Not Sleep, FPS capper, RAM cleaner, Status Bar rows, basic webhook.

## Legacy UI mode

`Use Legacy UI (Tray)` (tray menu) disables the main window entirely; the full [tray menu](System-Tray) becomes the configuration UI. Switching back reopens the window immediately.

## Design internals

- **Dark theme everywhere:** immersive dark title bars via `DwmSetWindowAttribute`, dark native menus (`SetPreferredAppMode`), custom-drawn message boxes, acrylic backdrop.
- **Animations:** exponential smoothing scaled by measured frame time - identical feel on 30/60/144 Hz displays.
- **DPI:** process is Per-Monitor-V2 aware; fonts and metrics are computed per monitor at window creation.
- **Help:** every row has a `?` chip opening an explanation dialog - the docs live inside the app too.

---

Related: [Splash Screen & Onboarding](Splash-Screen-and-Onboarding) • [System Tray](System-Tray)
