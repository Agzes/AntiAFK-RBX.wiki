<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • FAQ</h1>
</div>

## General

**Is this a cheat / will I get banned?**
AntiAFK-RBX does **not inject** into Roblox, does not read or modify game memory, and does not interact with the game process at all. It works purely through public Windows APIs - simulated key presses, window management, audio volume - exactly like a hardware macro keyboard would. Whether automated activity is allowed in a specific experience is up to its developer and Roblox's rules; use common sense and at your own discretion.

**Is it free? Open source?**
Yes - MIT licensed, source available on GitHub, no ads, no accounts, no payments.

**Does it ask for my Roblox password / token?**
Never. The app has no login functionality whatsoever.

**What data leaves my PC?**
Only two things, both opt-in: update/announcement checks (anonymous HTTPS GET to raw.githubusercontent.com) and [Discord webhooks](Discord-Webhooks) that you configure yourself. Everything else stays local ([details](Settings-Import-Export)).

**Why is my antivirus / SmartScreen warning me?**
Input-simulation utilities get flagged heuristically because malware sometimes uses the same APIs. Build it yourself from source ([How To Compile](How-To-Compile)) or verify downloads against the official [VirusTotal discussion](https://github.com/Agzes/AntiAFK-RBX/issues/32).

## Features

**Why is the default interval 9 minutes?**
Roblox kicks truly idle clients after ~20 minutes. 9 minutes keeps a safe margin even if an occasional cycle fails, without producing suspicious constant activity. See [Anti-AFK Engine](AntiAFK-Core-Engine).

**Will it press keys while I am playing?**
No, if [User-Safe Mode](User-Safe-Mode) (Beta, default) is on - actions wait until you have been idle for 3 seconds, with a 60-second force limit so protection never stalls forever.

**Does it work while the window is minimized / hidden?**
Yes - that is the point of [Hide Roblox](Window-Management) and the [FPS Capper](FPS-Capper). Note that reconnect checks temporarily restore hidden windows to probe them.

**Can I run multiple Roblox clients?**
Yes - see [Multi-Instance](Multi-Instance) (mutex bypass + [Instance Manager](Multi-Instance)) and [Grid Snap](Grid-Snap) to arrange them.

**Does it work with other games?**
Enable [Custom Process Search](Custom-Process-Search) and target any exe/window title - actions, mute, opacity, grid and FPS cap all follow.

**Where are my settings stored?**
Registry (`HKCU\Software\Agzes\AntiAFK-RBX`) and `%APPDATA%\AntiAFK-RBX\macros.json` for macros. Full list: [Settings Reference](Settings-Reference).

**Can I move my setup to another PC?**
[Misc → Import / Export](Settings-Import-Export) produces a JSON backup (webhook URL is redacted for safety). Copy `macros.json` separately if needed.

## Problems

**The app starts but nothing happens.**
Check the system tray - the app lives there. If the icon is missing entirely, see [Troubleshooting](Troubleshooting).

**"Roblox window not found" although the game is open.**
Usually means Roblox was started _before_ AntiAFK-RBX or is minimized into Roblox's own tray. See [Troubleshooting](Troubleshooting).

**Is Linux supported?**
Windows-only natively, but there is a companion project for Linux/Sober: [AntiAFK-RBX-Sober](https://github.com/Agzes/AntiAFK-RBX-Sober).

---

Related: [Troubleshooting](Troubleshooting) • [Settings Reference](Settings-Reference)
