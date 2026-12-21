# AquariusProxy

An always-online Minecraft bot for 2b2t (and 6b6t), built on [ZenithProxy](https://github.com/rfresh2/ZenithProxy). Your account stays logged in around the clock; you can join through it and play, or control it from Discord, a terminal or in-game chat.

On top of everything ZenithProxy does, it adds a set of **built-in automation modules**: mining, crafting, building, trading, kit making, enchanting, pearl loading, elytra autopilot and more. There's nothing extra to install. It also handles shift-click in windows stock ZenithProxy doesn't, like anvils, which some modules rely on.

> **Current version: 6.0.0.** See [What's New](Whats-New).

## Start here

- **[Installation](Installation)**: get it running.
- **[Command Reference](Command-Reference)**: every command on one page.
- **[What's New](Whats-New)**: what changed recently.
- **[FAQ](FAQ)**

## Built-in modules

| Module | Command | What it does |
| --- | --- | --- |
| [AquariusMiner](AquariusMiner) | `.aqm` | AFK quarry that banks what it mines into shulkers |
| [PearlPlus](PearlPlus) | `.pp` | Players whisper the bot to load their stasis pearl and teleport home |
| [PearlDrop](PearlDrop) | `.pd` | Throws pearls into stasis chambers to stock them |
| [VillagerTrader](VillagerTrader) | `.trader` | Automatic villager trading with restock and storage |
| [KitMaker](KitMaker) | `.km` | Fills kit shulkers by copying an example kit |
| [Regear](Regear) | `.rg` | Grabs a kit shulker from the ender chest and gears up |
| [Enchanter](Enchanter) | `.enc` | Turns plain gear into max-enchanted gear at an anvil |
| [ElytraPilot](ElytraPilot) | `.fly` | Elytra autopilot: highway bounce, nether flight, long trips |
| [AutoCrafter](AutoCrafter) | `.autocraft` | Crafts anything to a target count: banners, potions, fireworks, trims, shulkers of gear |
| [Litematica builder](Litematica) | `.litematica` | Builds a structure from a schematic, block for block |
| [HighwayBuilder](HighwayBuilder) | `.highway` | Digs nether highways with an obsidian floor and guardrails |
| [Sentry & World Saver](Built-in-Plugins) | `sentry`, `worldsaver` | Activity log and alerts; save the world the bot sees |
| [AquariusSniffer](AquariusSniffer) | `.aqm sniff` | Packet capture for troubleshooting |

**Stash shop:** [Order System](OrderSystem), [StashScanner](StashScanner) and [OrderFiller](OrderFiller) take orders and deliver kits from a stash.

**Sharing a bot:** [Access Control](Access-Control) gives people their own permissions, [WhisperControl](WhisperControl) lets them whisper the bot commands, and the [ProxyBridge](ProxyBridge) mod adds waypoints and pearl pulls from your own game.

**Getting around:** [Movement & Transport](Movement-and-Transport) covers walking, bubble columns and boats.

**Other servers:** [6b6t support](6b6t-Support) covers cracked accounts, its login lobby and `/tpa`.

All modules are **off** until you turn them on, and everything from ZenithProxy (AntiAFK, AutoEat, KillAura, AutoTotem, VisualRange and the rest) still works as before.

## Credits

A fork of [ZenithProxy](https://github.com/rfresh2/ZenithProxy) by rfresh2. VillagerTrader comes from rfresh2's [ZenithProxyVillagerTrader](https://github.com/rfresh2/ZenithProxyVillagerTrader); PearlPlus from duccss's [PearlPlus](https://github.com/duccss/PearlPlus) and [PearlPlusWebAPI](https://github.com/duccss/PearlPlusWebAPI). The e-bounce follows Ark223's [Hyperglide](https://github.com/Ark223/Hyperglide) and uses a pitch solver from musheck's [Musheor](https://github.com/musheck/musheor-addon). Licensed [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.en.html).
