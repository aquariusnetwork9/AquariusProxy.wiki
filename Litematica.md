# Litematica builder

Builds a structure from a Litematica `.litematic` file (or a vanilla `.nbt` structure) block for block, in the exact block states: stairs, slabs, logs, doors, redstone and all. It also writes signs, fills item frames and places water.

Command: `.litematica` (also `.schematic`)

## Build something

1. Put the schematic in the bot's `schematics` folder, or upload the file to the bot's Discord channel.
2. `.litematica list`, then `.litematica load <file>`
3. Set where the schematic's corner goes: `.litematica origin <x> <y> <z>`, or `.litematica origin here`.
4. `.litematica status` lists every material the build needs.
5. `.litematica start`

- `.litematica pause` (resume with `start`), `.litematica stop`
- `.litematica panel` posts a Discord control panel.

## How it builds

- Blocks go down in an order that keeps them supported, and redstone goes in a safe order.
- It clicks on a neighbouring block like a player would, and only places against air when nothing else works.
- If a wrong block is in the way, it breaks it instead of building around it.
- To reach high parts it walks on the build and pillars or bridges with a scaffold block (`.litematica scaffold <item>`), and removes every scaffold block at the end.
- Signs get their text, dye colour, glow and wax. Item frames get their item and rotation. Water sources and waterlogged blocks are placed.

## Materials

The bot restocks itself from chests and shulkers near the build.

- `.litematica restock chests on/off`, `restock shulkers on/off`, `restock radius <blocks>`
- `.litematica storage <x1> <y1> <z1> <x2> <y2> <z2>`: only use chests in this area (`storage clear` = every chest within the radius).
- `.litematica empties <x> <y> <z>`: where empty shulkers go (default: back where they came from).
- `.litematica carry <n>`: shulkers carried per trip (0 = as many as fit).
- `.litematica echest on/off`: use the ender chest for overflow.

When a material runs out:

- `.litematica missing pause` (default): it stops and alerts you.
- `.litematica missing continue`: it skips those blocks and keeps going.
- While paused, `.litematica skip <n>` or `.litematica skip all` skips the missing blocks.

`.litematica reach <blocks>` sets how far away it places (default 4.5).
