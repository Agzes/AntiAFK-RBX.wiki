<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Bloxstrap / Fishstrap Integration</h1>
</div>

## Overview

If you launch Roblox through **Bloxstrap**, **Fishstrap** or **Voidstrap**, this integration makes AntiAFK-RBX start together with the game and begin protecting it automatically - one-click farming from your launcher.

Toggle: **Misc → Fish/Void/Bloxstrap Integration** (hidden in [Simple Mode](Main-UI)). Registry: `BloxstrapIntegration`. CLI: `--bloxstrap-integration on|off`.

## What enabling does

```mermaid
flowchart TD
    A["Toggle ON"] --> B["Find launcher folder: read HKCR roblox-player DefaultIcon -> exe path -> parent dir"]
    B --> C{"Settings.json or AppSettings.json found?"}
    C -- "no" --> E["balloon: 'Integration Error' + toggle reverts"]
    C -- "yes" --> D["Add entry to CustomIntegrations array: Name: 'AntiAFK-RBX - AutoLaunch' LaunchArgs: --bloxstrap-integration PreLaunch: true, AutoClose: true"]
    D --> OK["Launcher will start AntiAFK-RBX every time you launch Roblox"]
```

The integration entry is inserted cleanly (JSON-aware, empty-array aware) and removed completely when you toggle off. Failure reasons are reported via tray balloons: registry key missing, settings file missing/unreadable, no `CustomIntegrations` array, or write permission denied.

## What happens at game launch

When the launcher starts AntiAFK-RBX with `--bloxstrap-integration`:

| Behavior                                       | Why                                      |
| ---------------------------------------------- | ---------------------------------------- |
| splash skipped                                 | instant background start                 |
| starts minimized to tray                       | no window popping over your game         |
| tray notifications disabled                    | zero distraction                         |
| **Anti-AFK starts immediately**                | protection ready before you even load in |
| a second copy launched this way exits silently | avoids duplicates                        |

## Notes

- Works with any launcher that supports Bloxstrap-style _Custom Integrations_.
- Moving/reinstalling the launcher? Toggle the integration off and on to refresh the recorded path.
- The integration only _launches_ AntiAFK-RBX; all protection behavior is configured as usual.

---

Related: [Auto-Start Features](Auto-Start-Features) • [Launch Arguments](Launch-Arguments)
