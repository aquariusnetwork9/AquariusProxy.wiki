# AquariusProxy

A headless Minecraft proxy/bot originally built around [2b2t.org](https://www.2b2t.org/), built as a fork of [ZenithProxy](https://github.com/rfresh2/ZenithProxy) by rfresh2. It also now has purpose-built [6b6t support](6b6t-Support) 🧪 (cracked accounts, its login-lobby relay, `/tpa` auto-accept, and a 6b6t-native elytra hover flight) alongside the original 2b2t modules — see below for what's specific to each.

It keeps everything ZenithProxy does — an always-online account you can also log into and control in-game, driven remotely from Discord, a terminal, or in-game chat — and adds a fix to the inventory engine plus a set of **native built-in automation modules** (no plugin jars to manage).

> AquariusProxy implements only the Minecraft network protocol (no rendering / lighting / world-gen). It reads, modifies, cancels, and injects packets in either direction. See the original [ZenithProxy](https://github.com/rfresh2/ZenithProxy) project for the proxy fundamentals and the [2b2t.vc wiki](https://wiki.2b2t.vc) for the full **stock** command reference.

> ⚠️ **Java only.** AquariusProxy is validated **only on the Java release channel** (the `.jar`, Java 21+) on **Windows, Ubuntu/Linux, or macOS**, and needs **at least 1 GB of RAM** (a 512 MB VPS is not enough). The native `linux` build and other platforms are **not tested or validated**. See [Installation](Installation).

> **5.14.0 (stable):** ZenithProxy 3.8.3 base, a reworked Grim-safe e-bounce ⚠️, PearlPlus 2.2.1 with its web API built in, and AquariusSentry + World Saver built in — see **[What's New](Whats-New)**.

> 🧪 **New: [6b6t support](6b6t-Support)** — cracked accounts, the auth-lobby/PicoLimbo login relay, whitelist-gated `/tpa` auto-accept, and a 6b6t-native elytra hover-flight mode. Not yet live-tested — see the page for details.

## Getting started

- **[What's New](Whats-New)** — what changed in 5.14.0 and the version history
- **[6b6t support](6b6t-Support)** 🧪 — cracked login, the login-lobby relay, TPA auto-accept, hover flight
- **[Installation](Installation)** — build or download, run, and the control surfaces (terminal / Discord / in-game)
- **[Command Reference](Command-Reference)** — every command, grouped by module
- **[Movement & Transport](Movement-and-Transport)** — pathfinder, bubble-column traversal, and boat autopilot
- **[The ShiftClick / inventory fix](The-ShiftClick-Fix)** — why container automation works here
- **[Notifications (ntfy)](Notifications)** — push alerts for visual range / connection state straight to your phone, no Discord required
- **[Plugin Development](Plugin-Development)** — write your own modules & commands as a drop-in plugin jar
- **[FAQ](FAQ)**

## Built-in modules

| Module | Command | What it does |
| --- | --- | --- |
| [AquariusMiner](AquariusMiner) | `.aqm` | AFK single-block quarry with ender-chest storage, auto-restock, anti-stall self-healing |
| [AquariusSniffer](AquariusSniffer) | `.aqm sniff` | live / buffered packet capture with scenario templates + substring filters |
| [PearlPlus](PearlPlus) | `.pp`, `ppApi` | stasis-pearl loader (players whisper to teleport home), with a built-in web API for the PearlPlus client mod |
| [VillagerTrader](VillagerTrader) | `.trader` | fully automatic villager buy / sell / restock / store |
| [PearlDrop](PearlDrop) | `.pd` | throws ender pearls **into** stasis chambers (the deposit side of PearlPlus) |
| [KitMaker](KitMaker) | `.km` | mass-produces filled kit shulkers from a template shulker |
| [Regear](Regear) | `.rg` | one-shot resupply: pulls a kit shulker from an ender chest and gears up |
| [ElytraPilot](ElytraPilot) | `.fly` | autopilot elytra flight — no-firework highway bounce (reworked for Grim in 5.14.0 ⚠️), physics-solver nether flight, overworld trip planner, and a 6b6t hover-flight mode 🧪 |
| [Enchanter](Enchanter) | `.enc` | auto-builds max-template gear in an anvil station via the cheapest anvil order |
| [AquariusSentry](Built-in-Plugins#aquariussentry--activity-log-and-alerts) | `sentry` | built-in plugin: logs and alerts on what players do around the bot |
| [World Saver](Built-in-Plugins#world-saver--save-the-loaded-world) | `worldsaver` | built-in plugin: saves the loaded world as a singleplayer save |

### Stash system (Postgres + Redis)

A stash-organisation bot + payment-gated order picker. See **[Order System](OrderSystem)** for the full flow + setup.

| Module | Command | What it does |
| --- | --- | --- |
| [StashScanner](StashScanner) | `.ss` | read-only stash census — walks storage, reads each shulker's contents, classifies it as a kit, snapshots to Postgres |
| [OrderFiller](OrderFiller) | `.of` | pops a paid order, withdraws the reserved kit shulkers and deposits them into the order's outgoing chest, posts a manifest |
| [Order System](OrderSystem) | `.order` | native order intake (catalog / stock / order / status), soft-hold + payment gate + Discord manifest |

## Remote control & access

Let a group share one bot, safely. Off by default.

| Feature | Command | What it does |
| --- | --- | --- |
| [Access Control (RBAC)](Access-Control) | `.perms` | role-based permissions + per-user API tokens that replace the owner/whitelist model |
| [ProxyBridge](ProxyBridge) | (client mod) | companion Fabric mod — live waypoints, pearl-pull-anywhere, in-game admin GUI, off-chat `goto` |
| [WhisperControl](WhisperControl) | `.wc` | authorized players whisper the bot to `protect` / `come` / `goto` / `patrol` / `mine` |

## What's different from ZenithProxy

AquariusProxy is ZenithProxy with:

- **Package / branding** renamed `com.zenith` → `com.aquarius`; the product identifies as **AquariusProxy** (banner, jar, Discord).
- A fixed **[ShiftClick](The-ShiftClick-Fix)** quick-move so shift-clicking actually moves items on 2b2t / Grim-protected servers. Every container-using module depends on it.
- The **native built-in modules** listed above — no plugin jars, no separate config files. Every setting lives in the main `config.json` under `client.extra.<module>` and is configured entirely through commands.

Everything from upstream ZenithProxy (AntiAFK, AutoEat, KillAura, AutoTotem, AutoArmor, VisualRange, Spammer, AutoFish, the Discord / terminal / in-game control surfaces, ViaVersion multi-version support, etc.) is still present and unchanged.

## Credits & license

A fork of [ZenithProxy](https://github.com/rfresh2/ZenithProxy) by **rfresh2** — AquariusProxy would not exist without it. The **VillagerTrader** and **PearlPlus** modules are ported from rfresh2's [ZenithProxyVillagerTrader](https://github.com/rfresh2/ZenithProxyVillagerTrader) and duccss's [PearlPlus](https://github.com/duccss/PearlPlus) and [PearlPlusWebAPI](https://github.com/duccss/PearlPlusWebAPI). The e-bounce input pattern follows Ark223's [Hyperglide](https://github.com/Ark223/Hyperglide), and its pitch optimizer is ported from musheck's [Musheor](https://github.com/musheck/musheor-addon) (GPL-3.0). Licensed under [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.en.html), the same as ZenithProxy.
