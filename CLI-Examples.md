<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • CLI Examples</h1>
</div>

Copy-paste recipes for [Launch Arguments](Launch-Arguments). All examples assume `AntiAFK-RBX.exe` is in `PATH` or run from its folder.

## Flag types in 30 seconds

```mermaid
flowchart LR
    ARG["Any argument"] --> T{"Type?"}
    T -- "persisted (--set-interval, --auto-grid...)" --> A["saved to Registry, applies every launch"]
    T -- "session-only (--utils-fps, --tray, --no-splash)" --> B["this launch only"]
    T -- "utility (one-shot) (--ram-clean-now...)" --> C["runs the action, then exits"]
    T -- "[on|off] suffix" --> D["optional: bare flag = on"]
```

## Minimal background start

```bat
:: start protection immediately, no window, no splash
AntiAFK-RBX.exe --start-afk --tray --no-splash
```

## Full farm setup (all persisted)

Run once - settings are saved and reused by normal launches afterwards:

```bat
AntiAFK-RBX.exe ^
  --set-interval 540 ^
  --set-action ws ^
  --user-safe beta ^
  --action-preset safe ^
  --auto-start on ^
  --i-can-forget on ^
  --auto-reconnect on ^
  --reconnect-interval 60 ^
  --multi-instance on ^
  --auto-grid on ^
  --auto-hide on ^
  --set-fps-limit 5 ^
  --unlock-fps-on-focus off ^
  --ram-cleaner-mode smart ^
  --ram-cleaner-limit 400 ^
  --do-not-sleep on
```

Same thing with Discord notifications:

```bat
AntiAFK-RBX.exe ^
  --discord-webhook on ^
  --discord-webhook-url https://discord.com/api/webhooks/123456/AbCdEf ^
  --discord-notify-reconnect on ^
  --discord-notify-errors on ^
  --discord-mention-on-errors on ^
  --discord-mention-target @everyone
```

## Bloxstrap / Fishstrap auto-launch

```bat
:: one-time: register integration into the launcher's CustomIntegrations
AntiAFK-RBX.exe --bloxstrap-integration on

:: from now on Roblox launches bring AntiAFK-RBX up automatically:
:: tray-only, silent, protection starts instantly
```

## Bind a hotkey

```bat
:: sets the combo AND enables it
AntiAFK-RBX.exe --hotkey-bind "Ctrl+Alt+F9"
AntiAFK-RBX.exe --hotkey on
```

## Target another game

```bat
AntiAFK-RBX.exe ^
  --custom-process-search on ^
  --custom-process-names "mygame.exe;Some Launcher" ^
  --custom-process-exclude-builtin
```

## One-shot utilities (run and exit)

```bat
AntiAFK-RBX.exe --utils-grid-snap        & :: arrange Roblox windows now
AntiAFK-RBX.exe --utils-test-action      & :: fire one test action pass
AntiAFK-RBX.exe --utils-reset-all        & :: Esc+R+Enter to every client
AntiAFK-RBX.exe --utils-close-all        & :: close all Roblox clients
AntiAFK-RBX.exe --ram-clean-now          & :: trim working sets once
AntiAFK-RBX.exe --reconnect-manual-check & :: sweep for kick dialogs once
AntiAFK-RBX.exe --check-updates          & :: print update status dialog
```

## Session overrides (no saved changes)

```bat
:: force FPS cap / mute / opacity for this session only,
:: ignoring what Anti-AFK would normally auto-enable
AntiAFK-RBX.exe --utils-fps on
AntiAFK-RBX.exe --utils-mute on
AntiAFK-RBX.exe --utils-window-opacity on

:: bouncing screen saver for the farm PC
AntiAFK-RBX.exe --screen-saver on
```

## Maintenance

```bat
AntiAFK-RBX.exe --reset-settings     & :: confirm dialog, then factory reset
AntiAFK-RBX.exe --force              & :: kill a stuck instance and take over
AntiAFK-RBX.exe --help               & :: full flag list from the app itself
```

## Tips

- Order of flags does not matter; later duplicates override earlier ones.
- `[on|off]` suffixes are optional - a bare flag means `on`.
- Utility commands imply `--no-splash --tray`, so they never flash UI.
- Values are validated at parse time; out-of-range numbers fall back to defaults (ranges: [Settings Reference](Settings-Reference)).

---

Related: [Launch Arguments](Launch-Arguments) • [Settings Reference](Settings-Reference) • [Bloxstrap Integration](Bloxstrap-Fishstrap-Integration)
