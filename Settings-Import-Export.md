<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Settings Import / Export & Storage</h1>
</div>

## Overview

Your whole configuration - plus [statistics](Statistics) and instance presets - can be backed up to a human-readable JSON file and restored on any machine. Buttons live on the **Misc** page; tray equivalents in `Settings`.

## Export

```mermaid
flowchart TD
    A["Export clicked"] --> B["Save dialog: AntiAFK-RBX-settings.json"]
    B --> C["Write pretty UTF-8 JSON (CRLF, 2-space indent)"]
    C --> D{"Also export macros?"}
    D -- "yes" --> E["second dialog -> copy AntiAFK-RBX-macros.json"]
    D -- "no" --> F["done"]
    E --> F
```

- The Discord **webhook URL is always redacted** as `[REDACTED]` in exports - backups are safe to share.
- Includes ~120 values: every toggle, delay, grid setting, hotkey, webhook options, stats counters and all [instance presets](Multi-Instance).

## Import

1. Pick a JSON file.
2. Recognized keys overwrite current settings; missing keys keep current values (partial configs are fine).
3. If the file contains a valid, different webhook URL you are asked whether to keep it (`[REDACTED]` or invalid URLs never touch your current URL).
4. Running features re-apply on the spot: FPS capper restarts with the imported limit, opacity refreshes, the activity monitor starts/stops, acrylic/on-top/corners re-apply. Both global hotkeys re-register, the UI refreshes, and macros can optionally be imported from a second JSON (the file is validated as a real `macros.json` before it can overwrite yours).

## Factory reset

- Main UI: **Advanced → Reset All Settings** • Tray: `Settings → Reset Settings` • CLI: `--reset-settings` (with confirmation).
- Restores every default (interval 9 min, `<- / ->`, User-Safe Beta, Simple Mode on, webhooks off... - including the Advanced -> User Interface toggles), zeroes statistics, stops the reconnect monitor, disables interval macros, resets hotkeys to defaults (`Ctrl+Shift+F1` / `Ctrl+Shift+F2`, enabled), and clears the webhook URL.

## Where settings actually live

| Data         | Location                                                |
| ------------ | ------------------------------------------------------- |
| All settings | Registry `HKEY_CURRENT_USER\Software\Agzes\AntiAFK-RBX` |
| Macros       | `%APPDATA%\AntiAFK-RBX\macros.json`                     |
| Exports      | anywhere you choose (JSON)                              |

### Key groups reference

| Group          | Example value names                                                                                                                                                                                                                                                                                                                                                                                                           |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Core           | `SelectedTime`, `SelectedAction`, `UserSafeMode`, `AutoStartAfk`, `AfkReminder`, `SkipActive`, `ActionPreset`, `PreActionDelay`, `KeyPressDelay`, `PostActionDelay`, `ActionRepeatCount`                                                                                                                                                                                                                                      |
| Windows        | `AutoHideRoblox`, `AutoOpacity`, `WindowOpacity`, `AutoGrid`, `GridMode`, `GridFixedWinW/H`, `GridSpacingBetween/Borders`, `RestoreMethod`, `DoNotSleep`                                                                                                                                                                                                                                                                      |
| Multi-instance | `MultiSupport`, `MultiInstanceInterval`, `InstancePresetCount`, `InstancePreset<i>`                                                                                                                                                                                                                                                                                                                                           |
| Automation     | `AutoReconnect`, `ReconnectCheckInterval`, `ReconnectMacroDelaySec`, `AutoReset`                                                                                                                                                                                                                                                                                                                                              |
| Performance    | `FpsLimit`, `CpuLimitMode/Percent/Period`, `UnlockFpsOnFocus`, `RamCleanerEnabled/Mode/Interval/Limit`                                                                                                                                                                                                                                                                                                                        |
| Audio          | `AutoMute`, `UnmuteOnFocus`                                                                                                                                                                                                                                                                                                                                                                                                   |
| Hotkeys        | `HotkeyEnabled/Modifiers/Vk`, `GridHotkeyEnabled/Modifiers/Vk`                                                                                                                                                                                                                                                                                                                                                                |
| Status bar     | `StatusBarEnabled`, `StatusBarPrimaryMonitor`, `StatusBarPositionBottom`, `StatusBarShowIcon/Brand`, `StatusBarEvent*`                                                                                                                                                                                                                                                                                                        |
| Webhooks       | `DiscordWebhookEnabled`, `DiscordNotify*`, `DiscordWebhookUrl`, `DiscordMentionTarget`, `DiscordHeartbeatIntervalMin`, ...                                                                                                                                                                                                                                                                                                    |
| Statistics     | `TotalAfkTime`, `AfkActions`, `AutoReconnects`, `LongestAfkSession`, `DiscordWebhooksSent`, `ProgramLaunches`, `AfkSessionsCompleted`                                                                                                                                                                                                                                                                                         |
| Targeting      | `UseCustomProcessSearch`, `CustomProcessNames`, `ExcludeBuiltinNames`                                                                                                                                                                                                                                                                                                                                                         |
| UI/misc        | `UseLegacyUI`, `SimpleMode`, `FirstWelcomeShown`, `V4WelcomeShown`, `PreviewAlphaNotify`, `SavedInstanceSettings`, `AutoUpdate`, `BloxstrapIntegration`, `GlobalOpacityPercent`, `SsAlwaysShowText`, `SsAlwaysShowHintUI`, `DisableSplash`, `DisableAcrylic`, `DisableAnimations`, `DisableNotifications`, `KeepWindowOnTop`, `DisableWindowCorners`, `UiHideNextActionText`, `UiHideInstancesText`, `UiHideSimpleModeSwitch` |

---

Related: [Statistics](Statistics) • [Launch Arguments](Launch-Arguments)
