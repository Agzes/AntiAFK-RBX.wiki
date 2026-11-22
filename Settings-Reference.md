<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Settings Reference</h1>
</div>

## Where settings live

```mermaid
flowchart LR
    APP["AntiAFK-RBX"] --> REG["Registry HKCU\Software\Agzes\AntiAFK-RBX (all settings + statistics)"]
    APP --> MAC["%APPDATA%\AntiAFK-RBX\macros.json (macros)"]
    APP --> EXP["Export JSON (manual backups)"]
```

All values below are under **`HKEY_CURRENT_USER\Software\Agzes\AntiAFK-RBX`**. Booleans are `REG_DWORD` 0/1, counters are `REG_QWORD`, the rest are `REG_DWORD` numbers unless marked `REG_SZ`. The same names are used by [settings export/import](Settings-Import-Export) JSON.

Editing by hand: close the app first (it saves on exit), change values, start again.

## Core anti-AFK

| Key                 | Default | Meaning / range                                            |
| ------------------- | ------- | ---------------------------------------------------------- |
| `SelectedTime`      | 540     | interval, seconds (1 - 1200; normalized on load and CLI)   |
| `SelectedAction`    | 5       | 0 Space, 1 W/S, 2 Zoom, 3 Random, 4 Macros Only, 5 <- / -> |
| `UserSafeMode`      | 2       | 0 Off, 1 Legacy (Keys/Clicks), 2 Beta (All Input)          |
| `AutoStartAfk`      | 0       | auto-start when Roblox appears                             |
| `AfkReminder`       | 0       | "I can forget" 18/19-min smart auto-start                  |
| `SkipActive`        | 0       | skip windows with input < 3 s ago                          |
| `ActionPreset`      | 0       | 0 Default, 1 Safe, 2 Custom                                |
| `PreActionDelay`    | 55      | ms before action per window (0 - 10000)                    |
| `KeyPressDelay`     | 25      | ms key hold time (1 - 5000)                                |
| `PostActionDelay`   | 55      | ms after action (0 - 10000)                                |
| `ActionRepeatCount` | 3       | repeats per window (1 - 100)                               |

## Window management

| Key                                         | Default   | Meaning / range                                                   |
| ------------------------------------------- | --------- | ----------------------------------------------------------------- |
| `AutoHideRoblox`                            | 0         | hide Roblox during sessions                                       |
| `AutoOpacity`                               | 0         | auto-enable 70% opacity during sessions                           |
| `WindowOpacity`                             | 0         | persistent 70% opacity toggle (alpha 180)                         |
| `AutoGrid`                                  | 0         | re-snap grid when window set changes                              |
| `RestoreMethod`                             | 1         | focus restore: 0 Off, 1 SetForeground, 2 Alt+Tab, 3 Smart Alt+Tab |
| `GridMode`                                  | 0         | 0 Auto fit, 1 Fixed size, 2 Columns, 3 Rows, 4 Width, 5 Height    |
| `GridForceSmall`                            | 0         | bypass Windows min-size clamp                                     |
| `GridAllMonitors`                           | 0         | distribute across all monitors                                    |
| `GridKeepAspectRatio`                       | 1         | clamp cells to 4:3                                                |
| `GridFixedWinW` / `GridFixedWinH`           | 800 / 600 | fixed cell size (100 - 4000 px)                                   |
| `GridFixedCols` / `GridFixedRows`           | 2 / 2     | fixed counts (1 - 20)                                             |
| `GridSpacingBetween` / `GridSpacingBorders` | 0 / 0     | spacing px (0 - 200)                                              |
| `DoNotSleep`                                | 0         | block system sleep/display off                                    |

## Multi-instance & automation

| Key                      | Default | Meaning / range                                                          |
| ------------------------ | ------- | ------------------------------------------------------------------------ |
| `MultiSupport`           | 0       | ROBLOX_singletonEvent bypass                                             |
| `MultiInstanceInterval`  | 0       | pause between windows in a cycle, ms (0 or 50 - 60000)                   |
| `AutoReconnect`          | 1       | master reconnect toggle                                                  |
| `ReconnectCheckInterval` | 0       | independent checks, sec (0 = main cycle only; presets 30/60/120/300/600) |
| `ReconnectMacroDelaySec` | 60      | delay before reconnect macros (0 - 3600)                                 |
| `AutoReset`              | 0       | Esc+R+Enter after actions                                                |

## Performance & audio

| Key                    | Default | Meaning / range                                 |
| ---------------------- | ------- | ----------------------------------------------- |
| `FpsLimit`             | 0       | FPS target cap, 0 = off (0 - 60)                |
| `CpuLimitMode`         | 0       | 0 = FPS target mode, 1 = CPU-% (BES-style) mode |
| `CpuLimitPercent`      | 90      | freeze duty %, CPU mode (1 - 99)                |
| `CpuLimitPeriod`       | 100     | cycle period ms, CPU mode (10 - 200)            |
| `UnlockFpsOnFocus`     | 0       | disable cap while a client is focused           |
| `RamCleanerEnabled`    | 0       | auto-start RAM Cleaner with Anti-AFK            |
| `RamCleanerMode`       | 2       | 0 Time Cycle, 1 Smart Clean, 2 Hybrid           |
| `RamCleanerInterval`   | 300     | Time mode interval, sec (1 - 86400)             |
| `RamCleanerLimit`      | 750     | Smart mode threshold, MB (50 - 16384)           |
| `GlobalOpacityPercent` | 70      | global Roblox opacity %, range 5 - 100          |
| `AutoMute`             | 0       | mute Roblox audio sessions                      |
| `UnmuteOnFocus`        | 0       | unmute only the focused client                  |

## Targeting

| Key                      | Type   | Default   | Meaning                                           |
| ------------------------ | ------ | --------- | ------------------------------------------------- |
| `UseCustomProcessSearch` | DWORD  | 0         | redirect targeting to custom list                 |
| `ExcludeBuiltinNames`    | DWORD  | 0         | stop targeting Roblox itself                      |
| `CustomProcessNames`     | REG_SZ | _(empty)_ | semicolon-separated exe names or title substrings |

## Hotkeys

| Key                   | Default | Meaning                                                     |
| --------------------- | ------- | ----------------------------------------------------------- |
| `HotkeyEnabled`       | 1       | Start/Stop hotkey on                                        |
| `HotkeyModifiers`     | 6       | bitmask: 1 Alt, 2 Ctrl, 4 Shift, 8 Win (default Ctrl+Shift) |
| `HotkeyVk`            | 112     | virtual key (112 = F1)                                      |
| `GridHotkeyEnabled`   | 1       | Grid Snap hotkey on                                         |
| `GridHotkeyModifiers` | 6       | same bitmask                                                |
| `GridHotkeyVk`        | 113     | 113 = F2                                                    |

## Status Bar overlay

| Key                       | Default | Meaning                                     |
| ------------------------- | ------- | ------------------------------------------- |
| `StatusBarEnabled`        | 1       | overlay master switch                       |
| `StatusBarPrimaryMonitor` | 0       | pin to primary monitor                      |
| `StatusBarPositionBottom` | 0       | vertical placement toggle (top/bottom edge) |
| `StatusBarShowIcon`       | 1       | show app icon element                       |
| `StatusBarShowBrand`      | 1       | show program name element                   |
| `StatusBarEventSession`   | 1       | Start && Stop events                        |
| `StatusBarEventAction`    | 1       | action-cycle events                         |
| `StatusBarEventReconnect` | 1       | reconnect events                            |
| `StatusBarEventMacro`     | 1       | macro events                                |
| `StatusBarEventUi`        | 1       | interface feedback events                   |

## Discord webhooks

| Key                                                 | Default     | Meaning                                   |
| --------------------------------------------------- | ----------- | ----------------------------------------- |
| `DiscordWebhookEnabled`                             | 0           | master switch                             |
| `DiscordNotifyStart` / `DiscordNotifyStop`          | 1 / 1       | started/stopped events                    |
| `DiscordNotifyAction`                               | 0           | per-cycle action events                   |
| `DiscordNotifyReconnect`                            | 1           | reconnect events                          |
| `DiscordNotifyErrors`                               | 1           | error events                              |
| `DiscordNotifyReset`                                | 0           | auto-reset events                         |
| `DiscordNotifyMacro`                                | 0           | macro executions                          |
| `DiscordNotifyIntervalMacros`                       | 0           | interval macros start/stop                |
| `DiscordNotifyHeartbeat`                            | 0           | periodic heartbeat                        |
| `DiscordNotifyUtilsRam`                             | 0           | RAM cleaner cleanups                      |
| `DiscordHeartbeatIntervalMin`                       | 60          | heartbeat period (5 - 1440 min)           |
| `DisableEmbed`                                      | 0           | plain-text payloads instead of embeds     |
| `MentionOnErrors`                                   | 0           | prepend mention target on Error/Reconnect |
| `DiscordMentionTarget` (REG_SZ)                     | `@everyone` | mention string                            |
| `DiscordWebhookUrl` (REG_SZ)                        | _(empty)_   | validated webhook URL                     |
| `DiscordUseDefaultName` / `DiscordUseDefaultAvatar` | 0 / 0       | suppress AntiAFK-RBX branding             |
| `DiscordUseTimestamp`                               | 1           | ISO timestamp in embeds                   |

## Statistics (REG_QWORD)

`TotalAfkTime`, `AfkActions`, `AutoReconnects`, `LongestAfkSession`, `DiscordWebhooksSent`, `ProgramLaunches`, `AfkSessionsCompleted` - all default `0`. Flushed to Registry on graceful exit and every minute while Anti-AFK is running (crash-safe).

## UI & misc

| Key                                   | Default | Meaning                                           |
| ------------------------------------- | ------- | ------------------------------------------------- |
| `AutoUpdate`                          | 1       | update/announcement checker                       |
| `UseLegacyUI`                         | 0       | tray-only legacy interface                        |
| `SimpleMode`                          | 1       | simplified UI (enabled by default)                |
| `DisableSplash`                       | 0       | skip splash screen and startup overlay            |
| `DisableAcrylic`                      | 0       | solid dark background instead of acrylic blur     |
| `DisableAnimations`                   | 0       | instant Main UI transitions                       |
| `DisableNotifications`                | 0       | silence tray balloon notifications                |
| `KeepWindowOnTop`                     | 0       | main window always on top                         |
| `DisableWindowCorners`                | 0       | square corners instead of rounded Win11 style     |
| `BloxstrapIntegration`                | 0       | launcher integration flag                         |
| `SsAlwaysShowText`                    | 0       | screen saver always shows bouncing text           |
| `SsAlwaysShowHintUI`                  | 0       | screen saver always shows hint + X close button   |
| `UiHideNextActionText`                | 0       | hide Next Action row on General                   |
| `UiHideInstancesText`                 | 0       | hide Instances row on General                     |
| `UiHideSimpleModeSwitch`              | 0       | hide Switch to Simple Mode row on General         |
| `TutorialShown` / `FirstWelcomeShown` | 0 / 0   | onboarding flags                                  |
| `V4WelcomeShown`                      | 1       | v4 welcome shown flag (0 when upgrading from v3)  |
| `PreviewAlphaNotify`                  | 0       | preview-build info overlay shown for this version |
| `SavedInstanceSettings`               | `""`    | serialized Instance Manager per-client settings   |

The nine `Disable*` / `KeepWindowOnTop` / `UiHide*` toggles are the **Advanced → User Interface** sub-window; acrylic, corners, and row visibility apply immediately, splash on next launch.

## Instance presets format

Presets are stored as numbered strings:

- `InstancePresetCount` (DWORD, max 32)
- `InstancePreset<i>` (REG_SZ): `name|f0,f1,...,f22|afkMacros|reconnectMacros|intervalMacros`

The 23 numeric fields, in order: `overrideAntiAfk, enableAntiAfk, overrideMute, enableMute, overrideOpacity, enableOpacity, opacityValue(180), overrideHide, enableHide, overrideFpsLimit, enableFpsLimit, fpsLimitValue, overrideReconnect, enableReconnect, overrideReset, enableReset, overrideTimer, enableTimer, timerSeconds, overrideMacro, enableMacro, enableReconnectMacro, enableIntervalMacro`. Macro lists are comma-joined names. Live per-window overrides themselves are in-memory and not persisted.

---

Related: [Settings Import/Export](Settings-Import-Export) • [Launch Arguments](Launch-Arguments) • [CLI Examples](CLI-Examples)
