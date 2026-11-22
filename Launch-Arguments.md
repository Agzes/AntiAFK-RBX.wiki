<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Launch Arguments (CLI)</h1>
</div>

## Overview

Every setting can be scripted. Arguments marked **[persist]** are saved to the Registry like UI changes; utility commands run once and exit. `--help` / `-?` prints this list from the app itself.

```mermaid
flowchart TD
    A["AntiAFK-RBX.exe --args"] --> B{"--help?"}
    B -- "yes" --> H["print help, exit"]
    B -- "no" --> C{"utility command? (--utils-*, --ram-clean-now, --reconnect-manual-check)"}
    C -- "yes" --> U["apply + run action (no splash, tray only), exit"]
    C -- "no" --> D["apply persistent flags"]
    D --> E{"already running?"}
    E -- "yes, with --force" --> G["kill old instance, take over"]
    E -- "yes, bloxstrap mode" --> I["silent exit"]
    E -- "yes, otherwise" --> J["'already running' dialog"]
    E -- "no" --> K["normal startup (+ --start-afk)"]
```

## Startup & UI

| Argument                                                 | Effect                                  |
| -------------------------------------------------------- | --------------------------------------- |
| `--no-splash`                                            | skip splash animation                   |
| `--tray`, `--no-ui`                                      | start minimized to tray                 |
| `--legacy-ui [on\|off]` [persist]                        | force Legacy (tray) UI mode             |
| `--status-bar [on\|off]` [persist]                       | status bar overlay                      |
| `--no-notifications`                                     | disable non-critical balloons           |
| `--auto-update [on\|off]`, `--no-update-check` [persist] | update checker                          |
| `--simple-mode [on\|off]` [persist]                      | Simple Mode                             |
| `--reset-settings`                                       | confirm → factory reset, exit           |
| `--check-updates`                                        | silent update check → MessageBox result |
| `--help`, `-?`                                           | show help                               |
| `--force`                                                | kill running instance and restart       |

## Anti-AFK core

| Argument                                                                                                                | Values                                                   |
| ----------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| `--start-afk`                                                                                                           | start protection immediately                             |
| `--set-interval <sec>`                                                                                                  | seconds (`1-1200`)                                       |
| `--set-action <a>`                                                                                                      | `space` / `ws` / `zoom` / `arrows` / `random` / `macros` |
| `--user-safe <m>`                                                                                                       | `off` / `legacy` / `beta`                                |
| `--action-preset <p>`                                                                                                   | `default` / `safe` / `custom`                            |
| `--action-delay-pre <ms>` (0-10000), `--action-delay-key <ms>` (1-5000), `--action-delay-post <ms>` (0-10000) [persist] | sets preset to custom                                    |
| `--action-repeat <n>` (1-100) [persist]                                                                                 | repeats per window                                       |

## Automation & windows

| Argument                                                  | Values                                    |
| --------------------------------------------------------- | ----------------------------------------- |
| `--auto-start [on\|off]`                                  | auto-start on Roblox launch               |
| `--i-can-forget [on\|off]`                                | 18/19-min smart auto-start                |
| `--skip-active [on\|off]`                                 | skip recently active windows              |
| `--auto-reconnect [on\|off]`                              | reconnect toggle                          |
| `--reconnect-interval <sec>`                              | independent checks (negative = 0/off)     |
| `--reconnect-manual-check`                                | run one manual sweep, exit                |
| `--auto-reset [on\|off]`                                  | Esc+R+Enter after actions                 |
| `--auto-hide [on\|off]`                                   | hide Roblox during sessions               |
| `--window-opacity [on\|off]` / `--auto-opacity [on\|off]` | 70% opacity modes                         |
| `--auto-grid [on\|off]`                                   | automatic grid layout                     |
| `--restore-window <m>`                                    | `off` / `foreground` / `alttab` / `smart` |
| `--do-not-sleep [on\|off]`                                | block system sleep                        |
| `--multi-instance [on\|off]`                              | mutex bypass                              |
| `--multi-instance-interval <ms>`                          | presets 1/3/5/10 = sec; else 50-60000 ms  |
| `--bloxstrap-integration [on\|off]`                       | launcher integration mode                 |

## Performance & audio

| Argument                                                   | Values                                   |
| ---------------------------------------------------------- | ---------------------------------------- |
| `--set-fps-limit <fps>`                                    | 0-60, 0 = off                            |
| `--fps-cap-mode <mode>`                                    | `fps` / `cpu`                            |
| `--fps-cap-cpu-percent <p>`                                | 1-99                                     |
| `--fps-cap-cpu-period <ms>`                                | 10-200                                   |
| `--unlock-fps-on-focus [on\|off]`                          | full speed while focused                 |
| `--auto-mute [on\|off]` / `--unmute-on-focus [on\|off]`    | audio                                    |
| `--ram-cleaner [on\|off]`                                  | auto-start RAM cleaner                   |
| `--ram-cleaner-mode <m>`                                   | `time` / `smart` / `hybrid` / `disabled` |
| `--ram-cleaner-interval <sec>`, `--ram-cleaner-limit <mb>` | thresholds                               |
| `--ram-clean-now`                                          | clean once, exit                         |

## Targeting & hotkeys

| Argument                                     | Values                                   |
| -------------------------------------------- | ---------------------------------------- |
| `--custom-process-search [on\|off]`          | redirect targeting                       |
| `--custom-process-names "<n1;n2>"`           | semicolon- or comma-separated list       |
| `--custom-process-exclude-builtin [on\|off]` | stop targeting built-in Roblox names     |
| `--hotkey [on\|off]`                         | master hotkey switch                     |
| `--hotkey-bind "<combo>"`                    | e.g. `"Ctrl+Shift+F9"` - also enables it |

## Screen saver

`--screen-saver on|off` (start/stop now) • `--screen-saver-always-show-exit` [persist]

## Discord webhooks

`--discord-webhook on|off` • `--discord-webhook-url <url>` • `--discord-mention-target <t>` (`@everyone`, `<@ID>`, `<@&ROLE>`) • `--discord-notify-start|action|reconnect|errors on|off` • `--discord-disable-embed on|off` • `--discord-mention-on-errors on|off`

## One-shot utilities (run and exit)

`--utils-show-all` • `--utils-hide-all` • `--utils-grid-snap` • `--utils-window-opacity on|off` • `--utils-mute on|off` • `--utils-fps on|off` (session FPS capper; uses saved limit or 5) • `--utils-test-action` • `--utils-reset-all` • `--utils-close-all`

---

Related: [Bloxstrap Integration](Bloxstrap-Fishstrap-Integration) • [Settings Import/Export](Settings-Import-Export)
