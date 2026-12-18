# Built-in plugins — AquariusSentry and World Saver

Since 5.14.0, [AquariusSentry](https://github.com/aquariusnetwork9/AquariusSentry) and [World Saver](https://github.com/aquariusnetwork9/World-Saver) ship inside `AquariusProxy.jar`. They load like plugins (same commands, same config files in `plugins/config/`), so there is nothing to download or install.

If you used the plugin jars before, delete `AquariusSentry-*.jar` and `World-Saver-*.jar` from `plugins/`. The proxy ignores them anyway and logs a warning at startup. Your existing config files keep working.

Both are **off** by default.

## AquariusSentry — activity log and alerts

Logs what players do around the bot (blocks, containers, combat, entities, and changes made while the bot was away) and can alert you in Discord. Data is stored in `plugins/AquariusSentry/`.

1. `sentry on`
2. Optional: mark the areas you care about with `sentry zone add <name> <radius>` (centred on the bot) or `sentry zone add <name> <x1> <z1> <x2> <z2>`.
3. Optional alerts: `sentry alerts on`, then `sentry alerts channel <channel id>` (or `sentry alerts webhook <url>`), and `sentry alerts test`.

```
sentry on/off | status
sentry recent [count] | player <name> [count]
sentry zone add <name> <radius> | zone add <name> <x1> <z1> <x2> <z2> | zone del <name> | zone list
sentry alerts on/off | zonesOnly on/off | category <category> on/off
sentry alerts minConfidence <confirmed/high/medium/low/unknown>
sentry alerts channel <channel id>|off | webhook <url>|off | test
sentry log <category> on/off | categories
sentry ignore add|del <player> | ignore list
sentry reach <blocks> | self on/off | unattributed on/off
sentry joinLeave on/off | deathMessages <off/nearby/all> | maps on/off
```

Full guide: [AquariusSentry wiki](https://github.com/aquariusnetwork9/AquariusSentry/wiki).

## World Saver — save the loaded world

Saves every chunk the bot loads (and containers it opens) into a normal singleplayer world in `world-saver/<server>-<date>/` next to the proxy. Copy that folder into your Minecraft `saves` folder to open it.

```
worldsaver on/off | status | save
worldsaver name <name> | name auto
worldsaver interval <seconds>
worldsaver containers on/off | skipEmpty on/off | safeRules on/off
```

Alias: `wsave`. Full guide: [World Saver wiki](https://github.com/aquariusnetwork9/World-Saver/wiki).
