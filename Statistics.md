<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Statistics</h1>
</div>

## Overview

AntiAFK-RBX tracks lifetime counters so you can see how much work the program has done for you. Counters are persisted and survive restarts.

## Tracked counters

| Counter             | Incremented when                                                      |
| ------------------- | --------------------------------------------------------------------- |
| `Total AFK Time`    | session finalized (sum of all sessions) - shown live while running    |
| `Actions Performed` | each action cycle that performed at least one action / interval macro |
| `Auto Reconnects`   | each successful reconnect click                                       |
| `Longest Session`   | updated at session end if the new one is longer                       |
| `Last Action`       | timestamp of the most recent action ("N sec/min/h ago")               |
| `Webhooks Sent`     | each Discord delivery confirmed with HTTP 2xx                         |
| `Program Launches`  | once per app start                                                    |
| `AFK Sessions`      | completed start→stop sessions                                         |

## Where you see it

```mermaid
flowchart LR
    S["Counters (atomic, REG_QWORD)"] --> A["Main UI page: Statistics"]
    S --> B["Tray menu: Statistics submenu"]
    S --> C["Timings overlay (live: next action in Xs, session time)"]
    S --> D["Current Timings dialog (tray)"]
    S --> E["Discord webhook embeds: Session / Total lines"]
```

The **Timings** row on the General page shows live values while running: status, countdown to the next action, last action age, session time, and the next scheduled interval macro.

## Resetting

- Main UI **Statistics → Reset Statistics** or tray `Statistics → Reset Statistics`.
- A dark confirmation dialog guards the action (_cannot be undone_).
- CLI alternative: delete counters via [factory reset](Settings-Import-Export).

## Storage & persistence

- Values are stored as 64-bit integers in the Registry (`HKCU\Software\Agzes\AntiAFK-RBX`): `TotalAfkTime`, `AfkActions`, `AutoReconnects`, `LongestAfkSession`, `DiscordWebhooksSent`, `ProgramLaunches`, `AfkSessionsCompleted`.
- They are included in [settings export/import](Settings-Import-Export), so backups carry your stats too.
- ⚠️ Counters are flushed to the Registry on graceful exit **and every minute while Anti-AFK is running** (and when Windows ends the session) - even a crashed process loses at most the last minute; still, closing via `Exit` in the tray is the cleanest way to stop.

---

Related: [Discord Webhooks](Discord-Webhooks) • [Main UI](Main-UI)
