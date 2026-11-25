<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Splash Screen & Onboarding</h1>
</div>

## Splash screen

On startup the app shows an animated splash: four slowly rotating glowing pentagons (brand colors), the program logo, a live status line, a row of filling progress dots (one per completed setup step) and author/version in the footer. It can be skipped with `--no-splash` or permanently disabled via **Advanced → User Interface → Disable Splash-Screen**.

```mermaid
sequenceDiagram
    participant S as Splash / Startup overlay
    participant W as Worker thread
    Note over S: appears instantly over future window rect
    W-->>S: "Initializing..."
    W->>W: settings, update/announcement check
    W-->>S: "Starting background checks..."
    W-->>S: "Preparing user-safe mode..."
    W-->>S: "Finalizing setup..."
    opt auto-start enabled + Roblox found
        W-->>S: "Auto-starting Anti-AFK..."
    end
    opt FPS capper configured
        W-->>S: "Starting FPS Capper (CPU Limiter)..."
    end
    W-->>S: "Loaded!"
    Note over S: splash closes / overlay fades -> Main UI revealed
```

Safety nets: if the background worker stalls, the splash window closes itself after **12 seconds**, and the in-window startup overlay fades itself out after **15 seconds** - the app can never hang on a splash.

In the modern UI the splash is drawn **inside** the main window as a startup overlay that fades away - one seamless transition instead of two windows. Clicks are blocked while the overlay is visible; it can also be skipped entirely with the **Disable Splash-Screen** toggle (the main window then opens instantly without the overlay).

## First Welcome

Shown once on first launch (`FirstWelcomeShown`), reopenable anytime via tray `Show Welcome Tour`. Single page containing:

- Brand header ("Welcome to **AntiAFK-RBX V4**").
- **How to Use**: 1. Open AntiAFK-RBX → 2. Configure settings → 3. Open Roblox → 4. Press Start.
- Tray icon legend with the three real icons (OFF / ON / MULTI).
- **Need Help?** - explains the `?` help chips with a live demo button; links to Discord and GitHub issues.
- Warnings about unofficial websites + a star-on-GitHub nudge.
- Full-width **Continue** button.

## About dialog

Opened from the tray links submenu or by clicking the app icon in the title bar. Contains the version, description, MIT license note, animated **Check for Updates** line (gray = checking, orange = update found, teal = up to date, red = error), and GitHub / SourceForge buttons.

## Welcome to v4 & Preview build info

When upgrading from **v3.x**, v4.x auto-opens the **Welcome to AntiAFK-RBX v4** changelog overlay once (`V4WelcomeShown` detects existing v3 registry keys like `FishstrapSupport` / `TutorialShown`), and it can be reopened anytime from `Tray -> AntiAFK-RBX by Agzes -> What's New in v4` or by clicking `v.4.1.0 • Stable` in the footer. Pre-release builds also show a `PREVIEW` badge in the title bar and auto-open an _About this build_ overlay once per version (`PreviewAlphaNotify` flag).

---

Related: [Main UI](Main-UI) • [Update Checker](Update-Checker-and-Announcements)
