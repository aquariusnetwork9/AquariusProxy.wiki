# Installation

## The easy way: Aquarius Bot Manager

[Aquarius Bot Manager](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki) (ABM) is the dashboard made for AquariusProxy. It runs one bot or dozens on a Windows PC or a Linux VPS, and you control them all from your browser.

1. **Install ABM.** On Windows, download it and double-click **Start Aquarius Bot Manager.bat**. On Linux, run the one-line installer. Step by step: [ABM installation](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki/Installation).
2. **Open the dashboard** in your browser and create your login.
3. **Click 🚀 Deploy**, name the bot and pick **AquariusProxy**. ABM downloads Java and the bot for you.
4. **Start the bot.** If it doesn't connect by itself, click **C** on its card. The first time, its console shows a Microsoft link and code: open the link, enter the code and sign in.

From then on, everything is in the dashboard: switches and settings for the modules on the [Control Surface](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki/Control-Surface), tabs for the builder, the AutoCrafter, the Renamer and the BundleMaker, a live 3D view and map, and a console for any command on this wiki.

## Run it yourself

You need **Java 21 or newer** and at least **1 GB of RAM** (2 GB recommended). It runs on Windows, Linux and macOS.

**With the launcher (updates itself):** download the launcher for your system from the [latest launcher release](https://github.com/aquariusnetwork9/AquariusProxy/releases/latest), unzip it into its own folder and run `launch`. It downloads Java and AquariusProxy and asks a few setup questions.

**Just the jar:**

1. Download **AquariusProxy.jar** from the [Releases](https://github.com/aquariusnetwork9/AquariusProxy/releases) page and put it in its own folder.
2. Start it: `java -jar AquariusProxy.jar`

**Then:** type `connect`. The first time, it shows a Microsoft link and code: open the link, enter the code and sign in.

To play through the bot, join `localhost:25565` with Minecraft 1.21.4 (other versions work too).

On a VPS, run it inside `tmux` or `screen` so it keeps going when you close SSH. For several bots, give each its own folder.

## Sending commands

The same commands work everywhere; only the prefix changes:

| Where | Prefix | Example |
| --- | --- | --- |
| Terminal | none | `aqm on` |
| Aquarius Bot Manager console | none | `aqm on` |
| Discord | `.` | `.aqm on` |
| In-game chat | `/` or `!` | `/aqm on` |

This wiki uses the `.` prefix.

## First commands

- `connect` / `disconnect`: log the bot in or out.
- `status`: what it's doing right now.
- `help`: every command. `help <command>` explains one.

## Updating

Download the new jar from Releases and replace the old one, then restart. Your settings are kept.

With the launcher, updates install by themselves.

Cracked 6b6t account? See [6b6t support](6b6t-Support).
