# AquariusMiner

An AFK quarry. It clears an area layer by layer from the top down, picks the right tool, eats, avoids hazards, and stores what it mines in shulkers through an ender chest. It recovers by itself from the usual stalls on a laggy server.

Command: `.aqm`

> 🖥 **Easier from your browser:** in [Aquarius Bot Manager](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki), open the bot's [Control Surface](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki/Control-Surface) and pick **Auto Miner** to turn it on and change its settings with switches and fields. You edit the keep list there too.

## Set it up

1. **Gear:** ender chests, a **silk-touch pickaxe** (kept only for picking the ender chest back up), a normal efficiency pickaxe, food, and **empty shulkers inside the ender chest**.
2. **Depth:** `.aqm minY -59` and `.aqm maxY -50` (the defaults are in the deepslate layer).
3. **What to keep:** `.aqm keep add cobbled_deepslate`. Anything not on the keep list is thrown away.
4. **The area:** stand at a corner, face along it and run `.aqm here <length> <width>`. Or set corners with `.aqm area corners <x1> <z1> <x2> <z2>`, or mine outward forever with `.aqm area unlimited`.
5. **Start:** `.aqm on`. Check progress with `.aqm scan`.

Full shulkers go straight into the ender chest, so never carry full shulkers in the bot's inventory while it mines.

## Useful options

- `.aqm reach 2.5`: stay close to what it mines, so drops land nearby.
- `.aqm pauseplayer on`: pause when a player comes near.
- `.aqm autodc on`: log out when done.
- `.aqm deposit on`: store in chests you choose instead of the ender chest.

All options: [Command Reference](Command-Reference#aquariusminer-aqm).
