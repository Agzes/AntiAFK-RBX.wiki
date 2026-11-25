<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Update Checker & Announcements</h1>
</div>

## Overview

The app checks GitHub for newer versions and for one-time announcements, both gated by the **Update/Announcement Checker** toggle (**Misc** page; registry `AutoUpdate`).

## Update check

```mermaid
sequenceDiagram
    participant A as AntiAFK-RBX
    participant G as raw.githubusercontent.com
    A->>G: GET version file (5 s timeout)
    G-->>A: integer version number
    A->>A: server > current ?
    alt update found
        A->>A: tray balloon "Update Available"
        A->>A: tray menu + UI banner item
    else error / no network
        A->>A: orange "Failed to check updates" banner
    end
```

- **Stable builds** check `main` branch `version`; **preview/beta builds** check the `preview` branch `version.preview`. Versions are plain integers compared numerically.
- Clicking the update banner or tray item opens the [GitHub repository](https://github.com/Agzes/AntiAFK-RBX) - there is **no auto-download**, you stay in control.
- The About dialog has a manual **Check for Updates** button with animated status colors (gray → checking, orange → found, teal → up-to-date, red → failed).
- CLI: `--check-updates` prints a result dialog and exits; `--auto-update off` / `--no-update-check` disables startup checks.

## Announcements

At startup the app may fetch a small JSON (`announcement.json`, or `announcement.preview.json` on preview channel):

### Legacy single-object format (`v3.2.1+` / `v4.0.0`)

```json
{
    "enabled": true,
    "notify": false,
    "icon": "\uE76E",
    "iconColor": "#00B4D8",
    "title": "Server maintenance tonight",
    "description": "Short details here"
}
```

### Targeted announcements array (`v4.1.0+`)

Starting in `v4.1.0`, an optional `"announcements"` array is evaluated first (picking the first matching enabled entry; top-level fields still act as a fallback for older builds):

```json
{
    "announcements": [
        {
            "id": "v4.1.0-enjoy",
            "enabled": true,
            "notify": false,
            "notifyOnce": true,
            "minVersion": "4.1.0",
            "channels": ["stable"],
            "icon": "\uEB51",
            "iconColor": "#ff5c8a",
            "title": "Enjoy AntiAFK-RBX!",
            "description": "You can support the project using the Support button below."
        }
    ]
}
```

- When enabled, it replaces the usual _"Join our Discord"_ strip in the main window and appears in the tray menu.
- With `"notify": true` a tray balloon is shown as well; in `v4.1.0+`, `"notifyOnce": true` (default) with `"id"` records `SeenAnnouncementId` in registry so the balloon is shown only once per announcement ID.
- Optional targeting filters (`v4.1.0+`): `minVersion`, `maxVersion`, `exactVersion`, `channels` (`"stable"`, `"beta"`, `"alpha"`, `"rc"`, `"preview"`), and `expiresAt` (`YYYY-MM-DD`).
- Fields are length-capped (id ≤ 64, icon ≤ 2 chars Segoe MDL2 glyph, title ≤ 80, description ≤ 140) - announcements are informational only.
- Clicking always leads to an official Agzes redirect page; the destination cannot be overridden by the JSON.

## Privacy note

Both requests are plain anonymous HTTPS GETs to `raw.githubusercontent.com` using WinInet with your system proxy. No telemetry, no identifiers.

---

Related: [Splash Screen & Onboarding](Splash-Screen-and-Onboarding) • [System Tray](System-Tray)
