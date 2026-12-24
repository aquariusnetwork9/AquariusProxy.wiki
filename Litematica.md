# Litematica builder

Builds a structure from a schematic block for block, in the exact block states: stairs, slabs, logs, doors, redstone and all. It also writes signs, fills item frames and places water. Several bots can share one big build.

Command: `.litematica` (also `.schematic`)

> Big builds with several bots, fast placing, elytra flying, the storage and crafting options and the material check are new in 6.1.

> 🖥 **Easier from your browser:** in [Aquarius Bot Manager](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki), the bot's **🏗 Builder** tab uploads schematics from your computer or phone, shows them in 3D, checks the materials and has the build settings as buttons and switches, with convert, split and series for big builds. The 6.1 options need ABM 4.2. See [Builder tab](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki/Builder).

## Build something

1. Put the schematic in the bot's `schematics` folder, or upload the file to the bot's Discord channel.
2. `.litematica list`, then `.litematica load <file>`
3. Set where the schematic's corner goes: `.litematica origin <x> <y> <z>`, or `.litematica origin here`.
4. `.litematica status` lists every material the build needs.
5. `.litematica start`

- `.litematica pause` (resume with `start`), `.litematica stop`
- `.litematica panel` posts a Discord control panel.

## Files it reads

- Litematica `.litematic`
- WorldEdit `.schem`, and `.schematic` files from WorldEdit or old MCEdit
- Vanilla structure-block `.nbt`

`.litematica convert <file> --to=litematic` (or `schem`, `nbt`) writes a copy in another format.

## How it builds

- Blocks go down in an order that keeps them supported, and redstone goes in a safe order.
- It clicks on a neighbouring block like a player would, and only places against air when nothing else works.
- If a wrong block is in the way, it breaks it instead of building around it.
- To reach high parts it walks on the build and pillars or bridges with a scaffold block (`.litematica scaffold <item>`), and removes every scaffold block at the end.
- Signs get their text, dye colour, glow and wax. Item frames get their item and rotation. Water sources and waterlogged blocks are placed.

## Speed

- `.litematica fast on`: plain blocks go down several at a time, without stopping between them, even while the bot walks. Blocks that need a careful look or a second click (stairs, doors, redstone and the like) still go one at a time. About three times faster on a build of plain blocks.
- `.litematica settle <ticks>`: how long it waits after each block placed one at a time (default 8). 4 is faster on a good connection.
- `.litematica reach <blocks>`: how far away it places (default 4.5).

What 2b2t accepts, measured with a bot there:

- Reach is 4.5 blocks to the nearest point of the block. Further than that gets placements refused.
- About 9 placements at once, then about 1 per tick.
- The bot doesn't have to look at the exact side it clicks.

Fast placing stays inside those limits.

To measure another server, stand the bot in open air with a few stacks of a block and use `.litematica probe reach <item>`, `probe rate <ticks> <item>` or `probe multi <n> <item>`. `probe status` shows the result, and `probe stop` ends it.

## Getting around

Besides climbing on scaffold, the bot can fly with an elytra and rockets.

- `.litematica elytra on`: needs an elytra and rockets in its inventory. It puts the elytra on and climbs above anything in its path. Then it flies over, glides down slowly onto the spot and puts its chestplate back on.
- `.litematica elytra distance <blocks>`: fly when the spot is at least this far away (default 24).
- `.litematica elytra rise <blocks>`: also fly when the spot is at least this far up (default 5).
- `.litematica elytra swapback off`: keep the elytra on after landing.
- Over a floating build it places a scaffold block under the spot and lands on that.

For builds that stand on the ground, flying only pays off for long trips. Use `elytra distance 200` and `elytra rise 64`. In our tests short hops cost more time than they saved: a 10-bot castle went from about 4 to almost 8 blocks a second once flying was kept for long trips.

## Materials

The bot restocks itself from chests and shulkers near the build.

- `.litematica restock chests on/off`, `restock shulkers on/off`, `restock radius <blocks>`
- `.litematica storage <x1> <y1> <z1> <x2> <y2> <z2>`: only use chests in this area (`storage clear` = every chest within the radius).
- `.litematica empties <x> <y> <z>`: where empty shulkers go (default: back where they came from).
- `.litematica carry <n>`: shulkers carried per trip (0 = as many as fit). 6 works well.

How it uses the storage:

- A trip plans for everything the bot still needs, not just the next few blocks.
- `.litematica kit on/off` (on): when it needs only a little from a shulker, it opens the shulker right at the storage, takes that and puts it back. The shulker stays where other bots can use it.
- `.litematica handback on/off` (on): on each trip it opens the shulkers it carries but needs less than half of, keeps what it needs and puts them back.
- `.litematica craft on/off` (off): when something runs out, it crafts it from what it carries: planks from logs, and slabs, stairs, doors, trapdoors and fences from planks. It needs a crafting table in its inventory, plus a stonecutter for stone stairs, slabs and walls. With crafting on, the storage can hold logs instead of planks, which take a quarter of the space. The bot does build slower that way: about 15–20% slower in our tests.
- `.litematica echest on/off` (off) and `echest shulkers <n>` (12): each trip brings extra whole shulkers and keeps them in the bot's ender chest. The bot needs an ender chest and a silk-touch pickaxe. On a 10-bot castle it saved trips but didn't make the build faster.
- `.litematica check`: compares what's left to build with what's in the storage (and, with several bots, what they carry). It lists anything short and how much of it could be crafted from spare stock.

When a material runs out:

- `.litematica missing pause` (default): it stops and alerts you.
- `.litematica missing continue`: it skips those blocks and keeps going.
- While paused, `.litematica skip <n>` or `.litematica skip all` skips the missing blocks.

## Big builds with several bots

1. Split the schematic into parts: `.litematica split <file> --blocks=6000`. The parts go in a folder named after it (`<name>-parts`).
   - `--terrain` leaves out natural ground saved with the build.
   - `--exclude=grass_block,stone` leaves out the blocks you list.
   - `--area=x0,z0,x1,z1` splits only part of it.
2. Give every bot the same schematics folder (`.litematica folder <path>`) and a name (`.litematica fleet name <name>`).
3. On every bot: `.litematica series <name>-parts`. On one bot, set the shared corner with `.litematica origin <x> <y> <z>`.
4. Set the same storage area on every bot, then `.litematica start` on each one, a few seconds apart.

Each bot takes a free part, builds it, brings back what's left over and takes the next. Two bots never work right next to each other, and lower parts go first. The bots share what they've seen in the storage chests, so a chest one bot has looked in doesn't need to be opened again by the others. `.litematica series status` shows who builds what. `series materials` writes out everything the whole build needs, and `series reset` makes every part free again.

### What to expect

What makes a big build slow isn't its size. It's the number of different blocks. Every new block type means a trip to the storage or opening a shulker, and the bots share the same shulkers.

| Build | 10 bots placed | Each bot |
|---|---|---|
| A huge sign, 1 block type | about 25 blocks a second | about 2.5 |
| A detailed castle, 64,000 blocks of 122 types | about 5–8 blocks a second | about 0.6 |

The castle takes about 3 hours with 10 bots. A single bot with everything in its inventory places about 4 blocks a second on plain blocks. On a detailed build with many bots, most of a bot's time goes to fetching materials, not placing.

- **Small or medium builds, however detailed:** one bot.
- **Big, simple builds** (floors, walls, signs, pixel art): several bots work very well.
- **Big, detailed builds:** they work but take hours. Expect to finish a few blocks by hand at the end: rare blocks that ran out, and spots no bot could get to.

For a big, detailed build:

- Put the storage right next to the build.
- Stock about one and a half times the common blocks. With 10 bots, a material with only a few shulkers runs out while bots still hold half-used ones.
- Spread rare items over several shulkers so bots don't wait on the same one.
- Run `.litematica check` before starting.
- Keep parts at about 3,000–6,000 blocks, and use about one bot per two or three parts.
- Turn on `fast`, `kit` and `handback`. Set `carry 6`, and fly only for long trips (`elytra distance 200`).
