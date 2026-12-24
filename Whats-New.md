# What's New

## 6.1.0 (current)

Aquarius Bot Manager 4.2 has buttons for the new features: convert, split, series and the big-build settings in the **🏗 Builder** tab, the **🏷 Rename / Bundles** tab, and shulker recolouring in the **🛠 Crafter** tab. See [ABM's changelog](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki/Changelog).

- **Litematica builder for big builds.** Reads WorldEdit `.schem` and `.schematic` files and converts between formats. Splits a huge schematic into parts that several bots build together, sharing one storage. Places plain blocks several at a time, about three times faster. Flies with an elytra and rockets instead of climbing on scaffold. New storage options: take just what's needed from a shulker, hand back half-used shulkers, craft what runs out, and ender chest overflow. `.litematica check` lists what's short before you start. See [Litematica builder](Litematica#big-builds-with-several-bots), including what to expect from big builds.
- **New: Renamer** (`.rename`). Names items at an anvil: one item type, every shulker box or everything in the input chest, with input and output chests, a stop-after count and XP bottles for the levels.
- **New: BundleMaker** (`.bundlemaker`). Crafts bundles from string and leather, dyes them and packs them into holders, and can run on its own from supply chests to an output chest.
- **KitMaker bundles.** A kit can now hold bundles with exact contents: `.kitmaker bundle <slot> add <item> <count>`.
- **AutoCrafter recolours shulker boxes.** `.autocraft add recolor <color> [count|all]` dyes shulker boxes of other colours, keeping their contents and names, and crafts the dye from flowers when it runs out.

## 6.0.0

- **E-bounce confirmed on 2b2t, and it now looks ahead.** 35-39 blocks/second with no setbacks on the real highways. It changes lanes around blocks in the road, stops and walks through walls and 2-high doorways, follows the road when it steps down, and bounces over slabs and short holes. See [ElytraPilot](ElytraPilot#how-it-gets-past-things).
- **New: [AutoCrafter](AutoCrafter).** Crafts any 1.21.4 crafting recipe up to a target count, with exact batch sizing and output to a chest or packed shulkers. It also makes banners and shields from saved designs, brews every potion (splash and lingering too), makes firework rockets, map and book copies, dyed leather, decorated pots and armor trims, uses the stonecutter and smithing table, and combines damaged gear. First 2b2t run: three shulkers of diamond armor in about 90 seconds.
- **Litematica builder rework.** Supported block order, real neighbour clicks, restock from shulkers and storage chests, wrong blocks broken instead of built around, and signs, item frames and water. See [Litematica builder](Litematica).
- **HighwayBuilder rework.** Adjustable floor width, guardrails, all 8 directions, lava sealing past the walls, and ender chest farming for obsidian. See [HighwayBuilder](HighwayBuilder).
- **Enchanter uses about 40% fewer XP bottles** and throws them faster. It tops up to the anvil's real cost instead of a guess. See [Enchanter](Enchanter).
- **Several Discord manager roles.** `discord role <id>,<id>` or `discord role add <id>` / `discord role del <id>`: anyone with any of them can run manager commands, and manager pings mention all of them.
- **Aquarius Bot Manager viewer** shows the bot's inventory, sign text and map images.

## 5.14.1

- **Anvil shift-click fixed.** Shift-clicking in an anvil now does exactly what the server expects, so the [Enchanter](Enchanter) runs cleanly instead of the server correcting its anvil window after every combine.

## 5.14.0

- **Based on ZenithProxy 3.8.3.**
- **E-bounce reworked for 2b2t's anti-cheat.** Highway bouncing was broken by Grim's newer elytra checks. The new style holds about 36 blocks/second with no setbacks on a Grim test server. It hasn't been run on 2b2t yet, so watch the first trips. `.fly bouncestyle legacy` brings back the old style. See [ElytraPilot](ElytraPilot).
- **PearlPlus 2.2.1**: more reliable trapdoor clicks, a custom load word, restock from a chest. See [PearlPlus](PearlPlus).
- **PearlPlus web API built in**, so the PearlPlus client mod can load pearls without whispering. See [PearlPlus](PearlPlus#web-api).
- **AquariusSentry and World Saver built in.** No separate downloads. See [Sentry & World Saver](Built-in-Plugins).
- **3D view support** for Aquarius Bot Manager's live viewer.
- **[6b6t support](6b6t-Support)**: cracked accounts, the login lobby, `/tpa` auto-accept and hover flight. Not yet tested on 6b6t.

## Earlier

| Version | Highlights |
| --- | --- |
| 5.13 | ElytraPilot handles highway layouts and blockages; Regear takes from several shulkers and repairs with XP; PearlDrop confirms each throw |
| 5.12 | KitMaker kit library; phone [notifications](Notifications); ElytraPilot highway auto-detect |
| 5.10 – 5.11 | VillagerTrader smart targeting and shared supply between trades |
| 5.8 | ElytraPilot can stop on the way or at the end to log out or set spawn |
| 5.6 – 5.7 | Live map and control for Aquarius Bot Manager; HighwayBuilder; schematic building |
| 5.5 | Highway fall recovery; one place for all kit profiles (`kit`) |
| 5.2 – 5.4 | [WhisperControl](WhisperControl) (`protect`, `come`, `goto`, `patrol`, `mine`); AutoBow; ElytraPilot fixes |
| 5.0 – 5.1 | [Access Control](Access-Control) and the [ProxyBridge](ProxyBridge) mod |
| 4.1 | Boat autopilot, bubble columns, KitMaker fixes |

Untested builds go to the dev channel: `channel set java 1.21.4 dev`.
