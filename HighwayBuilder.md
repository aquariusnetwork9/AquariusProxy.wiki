# HighwayBuilder

Digs nether highways. It tunnels through netherrack, lays an obsidian floor with guardrails, seals any lava it uncovers, and keeps itself stocked with obsidian by mining ender chests. Works in all 8 directions, diagonals included.

Command: `.highway` (also `.hwy`)

> 🖥 **Easier from your browser:** in [Aquarius Bot Manager](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki), open the bot's [Control Surface](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki/Control-Surface) and pick **Highway Builder** to turn it on and change its settings with switches and fields.

## Start

1. Stand the bot on the highway line, facing the way you want to build.
2. Give it pickaxes, obsidian (or shulkers of obsidian), food, and ender chests if you want it to farm obsidian.
3. `.highway start <n/s/e/w/ne/nw/se/sw>`

It starts one block ahead of the bot and keeps going until you stop it, it runs out of supplies, or it reaches `.highway distance`.

- `.highway pause` / `.highway resume`
- `.highway stop`
- `.highway status`

## What it builds

| Setting | Default | |
| --- | --- | --- |
| `.highway width <blocks>` | 5 | Floor width |
| `.highway height <blocks>` | 3 | Air above the road |
| `.highway rails on/off` | on | Obsidian guardrails one block up on both sides |
| `.highway railclear on/off` | off | Also dig out the space above the rails |
| `.highway floor on/off` | on | Lay the floor (off = dig only) |
| `.highway block <item>` | obsidian | Building block |
| `.highway distance <blocks>` | 0 | 0 = until stopped or the world border |

## Lava

With `.highway lava on` (default), every lava source the dig exposes is sealed before it can flow onto the road, including sources up to `.highway lavarange` blocks past the walls (default 2). Flowing lava is sealed once it settles. Obsidian is placed straight into lava when that's the quickest fix.

## Obsidian supply

- `.highway echest on` (default): when obsidian runs low it places ender chests and mines them for obsidian, inside a small netherrack box so the drops can't fall away.
- It unpacks shulkers of obsidian it carries and pulls more shulkers from its ender chest.
- `.highway restock chests on` / `restock shulkers on` / `restock radius <blocks>`: restock from chests or shulkers placed near the road.

If it falls off the road it climbs back, re-checks the last section, and carries on.
