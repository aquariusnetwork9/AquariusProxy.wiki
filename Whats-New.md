# What's New

## 5.14.1 (current)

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
