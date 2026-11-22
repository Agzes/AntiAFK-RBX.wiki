<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Discord Webhooks</h1>
</div>

## Overview

Post short status updates of your farm to a Discord channel. Configure it on the **Webhook** page of the main window (or tray `Discord Webhook` submenu) in **Advanced Mode** (webhook notifications are paused while Simple Mode is active).

## Supported events

| Event                      | Default        | Embed color | Typical message                                    |
| -------------------------- | -------------- | ----------- | -------------------------------------------------- |
| Started / Stopped          | on             | blue / red  | "Started manually." / "Stopped: Roblox not found." |
| Action (per cycle)         | off            | blue        | "Cycle completed."                                 |
| Auto Reconnect             | on             | blue        | "Reconnect triggered."                             |
| Errors                     | on             | red         | "Roblox not found."                                |
| Macro executed             | off            | purple      | 'Macro "Farm" on window …'                         |
| Interval Macros start/stop | off            | blue / gray | "Enabled with Anti-AFK."                           |
| Heartbeat                  | off            | green       | live status + session stats                        |
| RAM Cleaner                | off            | orange      | "RAM Cleaner optimized N processes"                |
| Auto Reset                 | off            | blue        | "Manual reset sent to all windows."                |
| Test                       | always allowed | blue        | manual test button                                 |

## Delivery pipeline

```mermaid
flowchart LR
    A["Any feature: QueueDiscordWebhookEvent"] --> B{"Master switch ON? + event toggle ON?"}
    B -- "no" --> X["dropped"]
    B -- "yes" --> C{"URL valid? https + discord host + /api/webhooks/id/token"}
    C -- "no" --> X
    C -- "yes" --> D["Queue"]
    D --> E["Worker thread (sends one by one)"]
    E --> F["WinInet HTTPS POST 15 s timeout, system proxy"]
    F --> G{"HTTP 2xx?"}
    G -- "yes" --> H["Webhooks Sent++"]
    G -- "no" --> I["silent failure (test buttons show the error)"]
```

Delivery is **asynchronous and fire-and-forget** - a dead webhook never slows down the engine. The two _Send Test_ buttons run on a background thread too (the UI never freezes); when the request completes, a result dialog reports the HTTP status or the error text.

## Message format

- **Embed mode (default):** colored embed with author "AntiAFK-RBX v4", event title, description with [statistics](Statistics) lines, optional UTC timestamp.
- **Plain mode** (`Disable embed`): single text line.
- **Mentions:** `Mention on errors` prepends your mention target (`@everyone`, `<@USER_ID>`, `<@&ROLE_ID>`) - only for Error and Reconnect events, so you get pinged when something needs attention.
- `Default name` / `Default avatar` toggles switch between the AntiAFK-RBX branding and your webhook's own identity.

## Heartbeat

While Anti-AFK runs, the heartbeat posts a periodic "I'm alive" embed with current session stats.

- Interval: 5 - 1440 minutes (default 60), clock button next to the toggle.

## Privacy & storage

- The URL is validated strictly: must be `https://` on `discord.com` / `discordapp.com` / `canary.` / `ptb.` hosts with an `/api/webhooks/<digits>/<token>` path.
- Stored locally in Registry (`DiscordWebhookUrl`, `DiscordMentionTarget`) - never sent anywhere except Discord itself.
- [Settings export](Settings-Import-Export) always redacts the URL as `[REDACTED]`; importing a backup keeps your current URL unless you confirm otherwise.

CLI flags: `--discord-webhook on|off`, `--discord-webhook-url <url>`, `--discord-mention-target <t>`, `--discord-notify-start|action|reconnect|errors on|off`, `--discord-disable-embed on|off`, `--discord-mention-on-errors on|off`.

---

Related: [Statistics](Statistics) • [Status Bar](Status-Bar)
