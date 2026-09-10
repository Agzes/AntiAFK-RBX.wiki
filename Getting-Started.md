<a href="https://github.com/Agzes/AntiAFK-RBX/wiki/"><kbd><- Back to Home</kbd></a>

<div align="center">
    <h1>AntiAFK-RBX • Getting Started</h1>
</div>

A complete beginner's guide: from downloading the program to everyday use and future updates. No prior knowledge needed - just follow the steps in order.

```mermaid
flowchart LR
    A["1 Download"] --> B["2 First launch"]
    B --> C["3 Look around"]
    C --> D["4 Open Roblox"]
    D --> E["5 Press Start"]
    E --> F["6 Everyday use"]
    F --> G["7 Update when told to"]
```

## Step 1 - Download

1. Open the official [GitHub Releases](https://github.com/Agzes/AntiAFK-RBX/releases) page.
2. Download the `.exe` file from the newest release.
3. **Only** download from GitHub or SourceForge. The program has no other website - any other site offering "AntiAFK-RBX" is fake.
4. If Windows shows _"Windows protected your PC"_ - this appears because the program is not digitally signed, not because it is a virus. Click **More info → Run anyway**. Paranoid? Compile it yourself ([How To Compile](How-To-Compile)) or check the [VirusTotal discussion](https://github.com/Agzes/AntiAFK-RBX/issues/32).

> Error like _"MSVCP140.dll is missing"_? Install the free [Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) once, and the program will start. Details: [Errors With Run](Errors-With-Run).

## Step 2 - First launch

Run the downloaded `AntiAFK-RBX.exe`. You will see:

1. A short **welcome screen** explaining the basics - read it, press **Continue**.
2. The main window opens. The program now lives in the **system tray** (the corner near the clock; if you do not see the icon, press the little `^` arrow there).

The tray icon color tells you everything:

| Icon            | Meaning                             |
| --------------- | ----------------------------------- |
| gray            | protection is OFF                   |
| colored         | protection is RUNNING               |
| colored + badge | running with several Roblox clients |

## Step 3 - Look around (2 minutes)

Reopen the main window anytime by **left-clicking the tray icon**. There are six tabs, but for basic use you only need the first one:

| Tab         | What it is                                   | Needed now? |
| ----------- | -------------------------------------------- | ----------- |
| **General** | interval, action type, macros, start button  | ✅ yes      |
| Auto+Utils  | extra automations (reconnect, mute, grid...) | later       |
| Misc        | updates, screen saver, backups               | later       |
| Advanced    | fine-tuning for experienced users            | later       |
| Statistics  | what the program has done for you            | curiosity   |
| Webhook     | Discord notifications                        | later       |

Do not worry about changing things - every row has a **`?` help button**, and _Simple Mode_ hides advanced stuff automatically.

## Step 4 - The settings that matter (or why defaults are fine)

For basic AFK farming you do not need to change anything. The three important things are already set well:

| Setting        | Where                     | Default       | What it means                                                                    |
| -------------- | ------------------------- | ------------- | -------------------------------------------------------------------------------- |
| Interval       | General → Interval        | **9 minutes** | how often the program "touches" Roblox so it does not kick you                   |
| Action         | General → Action          | **W/S**       | the harmless movement it performs                                                |
| User-Safe Mode | Advanced → User-Safe Mode | **Beta**      | the program **waits while you are using the PC** and acts only when you are away |

That's it. Really. You are ready.

## Step 5 - Start!

1. Open Roblox and join any game.
2. In AntiAFK-RBX press the big blue **Start** button.
3. You will see: the button turns red (**Stop**), the tray icon lights up, and a small pill at the bottom of the screen reports what is happening.

Now you can minimize everything and go afk - the program keeps Roblox alive by itself. To stop protecting, press **Stop** (or the hotkey below).

## Step 6 - Everyday use

| I want to...                               | Do this                                                                       |
| ------------------------------------------ | ----------------------------------------------------------------------------- |
| stop/start without opening anything        | press **`Ctrl+Shift+F1`** anywhere ([hotkeys](Global-Hotkeys))                |
| close the window but keep working          | just close it - it minimizes to tray, never exits                             |
| exit completely                            | right-click tray icon → **Exit**                                              |
| know what it's doing                       | read the bottom-screen pill ([Status Bar](Status-Bar))                        |
| check how much it worked                   | Statistics tab                                                                |
| silence the game while farming             | Auto+Utils → **Mute Roblox**                                                  |
| stop background clients eating CPU         | Auto+Utils → **FPS Capper** ([guide](FPS-Capper))                             |
| run 2+ Roblox accounts                     | General → **Multi-Instance bypass**, then Grid Snap ([guide](Multi-Instance)) |
| get a Discord message if something happens | Webhook tab ([guide](Discord-Webhooks))                                       |

## Step 7 - Updating in the future

You never have to check manually:

1. When a new version comes out, the program shows a green **Update Available** banner in the main window and a tray notification.
2. Click it - your browser opens the official Releases page.
3. Download the new `.exe`, close AntiAFK-RBX (tray → Exit), delete the old file, put the new one in its place. Done.
4. All your settings, macros and statistics survive the update - they are stored separately from the program ([where exactly](Settings-Import-Export)).

Updates arrive automatically only if the **Update/Announcement Checker** toggle (Misc tab) is on - it is on by default.

## If something goes wrong

- Something misbehaves? → [Troubleshooting](Troubleshooting) covers every known problem.
- Short answers to common doubts (ban risk, antivirus, privacy) → [FAQ](FAQ).
- Still stuck? Ask in the [Discord server](https://agzes.github.io/go/to/discord) or [create an issue](https://github.com/Agzes/AntiAFK-RBX/issues).

---

Related: [FAQ](FAQ) • [Troubleshooting](Troubleshooting) • [Main UI](Main-UI)
