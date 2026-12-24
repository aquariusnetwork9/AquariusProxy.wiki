# Enchanter

Turns plain gear into fully enchanted gear at an anvil. Stock chests with gear and enchanted books, and the bot combines them in the cheapest order (so nothing hits "Too Expensive!"), paying the XP itself from a chest of bottles.

Command: `.enc`

> 🖥 **Easier from your browser:** in [Aquarius Bot Manager](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki), open the bot's [Control Surface](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki/Control-Surface) and pick **Auto Enchanter** to turn it on and change its settings with switches and fields.

## Set up the station

Within 32 blocks of where the bot stands:

- a **stack of anvils** over the work spot, so a new one drops when one breaks;
- a chest of **plain gear**;
- chests of **single-enchant books** (one enchantment per book);
- a chest of **XP bottles**;
- an **empty chest** for finished gear.

Then:

1. Stand the bot in the station and run `.enc scan`. It reports what it found; fix anything missing.
2. `.enc on`. Watch with `.enc status`; stop with `.enc off`.

## What it makes

Every enchantable item gets a max loadout (Unbreaking III, Mending and the best enchantments for that item). Where you have to choose, pick with `.enc variant`, for example:

- `.enc variant sword_damage smite` (default sharpness)
- `.enc variant tool_yield silk_touch` (default fortune)
- `.enc variant armor_protection blast_protection`

`.enc templates` shows exactly what each item gets and roughly how many bottles it costs.

Curses are never added unless you ask: `.enc curse <item> vanishing on` or `binding on` (binding is armor and elytra only). You need a matching curse book in stock.

## Tips

- Use [VillagerTrader](VillagerTrader) to make the books.
- It reads the real anvil cost and throws just enough bottles to cover it, two bottles a second, so a full set uses far fewer bottles than it used to.
- On a laggy server, slow it down with `.enc pace`.
- More options: [Command Reference](Command-Reference#enchanter-enc).
