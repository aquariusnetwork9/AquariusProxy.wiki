# Sentry & World Saver

Both come built into AquariusProxy and are **off** until you turn them on. If you used the separate plugin jars before, delete them from the `plugins` folder; your settings carry over.

## AquariusSentry: activity log and alerts

Records what players do near the bot (blocks broken and placed, chests opened, fights, and changes made while the bot was away) and can alert you on Discord.

1. `sentry on`
2. Optional: mark areas to watch with `sentry zone add <name> <radius>` (around the bot) or `sentry zone add <name> <x1> <z1> <x2> <z2>`.
3. Optional alerts: `sentry alerts on`, then `sentry alerts channel <channel id>`, then `sentry alerts test`.

See what happened with `sentry recent` or `sentry player <name>`. Full guide: [AquariusSentry wiki](https://github.com/aquariusnetwork9/AquariusSentry/wiki).

## World Saver: keep a copy of the world

Saves every chunk the bot loads, and the chests it opens, as a normal singleplayer world in the `world-saver` folder next to the proxy. Copy that folder into your Minecraft `saves` folder to explore it.

- `worldsaver on` / `off`
- `worldsaver save` saves right now.
- `worldsaver containers on` also saves chest contents.

Full guide: [World Saver wiki](https://github.com/aquariusnetwork9/World-Saver/wiki).
