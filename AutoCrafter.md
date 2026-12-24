# AutoCrafter

Crafts items until there are as many as you asked for. It knows every 1.21.4 crafting table recipe, crafts the in-between parts itself (logs → planks → sticks, diamond blocks → diamonds), takes ingredients from nearby chests, and sizes every batch so nothing overflows. Finished items stay in the inventory, go into a chest, or get packed into shulker boxes.

Command: `.autocraft` (also `.craft`)

> 🖥 **Easier from your browser:** in [Aquarius Bot Manager](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki), the bot's **🛠 Crafter** tab does everything on this page with buttons, and has designers for banners, shields and firework rockets. See [Crafter tab](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki/AutoCrafter).

## Quick start: 27 diamond chestplates in a shulker

1. Stand the bot at a station with a crafting table, chests of materials, a chest of **empty shulkers** and an empty **output chest**. Everything should be within 8 blocks and 3 blocks up or down.
2. `.autocraft output shulker`
3. `.autocraft outputpos here` (uses the chest nearest the bot) or `.autocraft outputpos <x> <y> <z>`. Don't pick the empty-shulker chest.
4. `.autocraft add diamond_chestplate 27`
5. `.autocraft plan diamond_chestplate 27` to check nothing is missing.
6. `.autocraft on`

The bot pulls the blocks, crafts at the table, places an empty shulker, fills it, breaks it and puts it in the output chest. It stops when every target is met. Add as many targets as you like; each one gets its own shulker when it fills one.

## How counts work

A target is a total, not a batch. `.autocraft add torch 256` means "make sure there are 256 torches". Items already in the bot's inventory (and in the output chest, loose or inside shulkers) count, so running it again never makes extras.

- `.autocraft list`, `.autocraft del <item>`, `.autocraft clear`
- `.autocraft keep <item> <count>`: never use an ingredient below this amount (good for keeping your own stack of diamonds).
- `.autocraft recheck <seconds>`: keep watching and top targets back up when they drop. `0` stops when done.
- `.autocraft status`: what it's doing, or why it's waiting.

## Output

| Mode | What happens |
| --- | --- |
| `inventory` | Finished items stay on the bot. |
| `chest` | Each batch goes into the output chest. |
| `shulker` | Batches are packed into empty shulkers (taken from any nearby chest) and the full shulkers go into the output chest. |

The bot works out how much fits before it crafts, so it never fills its inventory or the output chest past full.

## Banners and shields

Save a design once, then craft as many as you want:

1. `.banner save flag white|red:stripe_bottom,blue:cross`, or `.banner copy flag` to copy the banner or shield the bot is holding. A `/give` command with banner patterns works too, and heraldic names (`chief`, `saltire`, `bordure`...) are understood.
2. `.autocraft add banner flag 16` or `.autocraft add shield flag 4`

It dyes wool, crafts the base banner, applies each layer at a loom, and copies finished banners to save dye. `.banner patterns` lists every pattern and what it needs (some need a banner pattern item).

## Potions

`.autocraft add potion <effect> [splash|lingering] <count>`, for example `.autocraft add potion strong_harming splash 6`. `.autocraft potions` lists every brewable effect and its ingredients.

The bot fills water bottles at a nearby water source, crafts or places a brewing stand, picks a recipe chain it actually has the ingredients for, and fuels the stand with blaze powder only when it's empty. It brews 3 at a time and picks the stand back up when done. Add gunpowder for splash and dragon's breath for lingering.

## Other special items

| Command | Makes |
| --- | --- |
| `.autocraft add firework <design> <count>` | Firework rockets from a design saved with `.firework save` (plain rockets: `.autocraft add firework_rocket <count>`, duration set by `.autocraft flight 1-3`) |
| `.autocraft add map <count>` / `add book <count>` | Copies of the filled map or written book the bot carries |
| `.autocraft add tipped <count>` | Tipped arrows from the lingering potion it carries |
| `.autocraft add dyed <leather_item> <dye+dye> <count>` | Dyed leather armor |
| `.autocraft add pot <back> <left> <right> <front> <count>` | Decorated pots (brick or sherd names) |
| `.autocraft add trim <armor> <pattern> <material> <count>` | Armor trims at a smithing table |
| `.autocraft add mapzoom` / `add maplock` | Zooms out or locks the carried map once (cartography table) |
| `.autocraft add repair <item\|all>` | Combines damaged copies of plain gear into fewer, fresher items, once |

With `.autocraft stations on` (default) it also uses the stonecutter and smithing table for normal targets, like stone slabs or netherite gear.

**Repair** only ever uses plain items. Anything enchanted, trimmed, renamed, dyed or unbreakable is left alone, because combining in a crafting grid wipes all of that.

## Settings

- `.autocraft radius <n>`: how far it looks for chests and stations (default 8).
- `.autocraft reserve <slots>`: inventory slots kept free (default 1).
- `.autocraft sources on/off`: take ingredients from nearby chests.
- `.autocraft recursive on/off`: craft missing in-between parts.
- `.autocraft table on/off`: place a carried crafting table if none is nearby.
- `.autocraft pace <click> <settle> <action>`: slow it down on a laggy server.
- `.autocraft recipes <item>`: show every recipe for an item.
