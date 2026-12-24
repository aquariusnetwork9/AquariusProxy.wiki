# VillagerTrader

Trades with villagers for you, nonstop: it refills the items you pay with from a chest, trades, and puts what it bought into another chest. Based on rfresh2's [VillagerTrader](https://github.com/rfresh2/ZenithProxyVillagerTrader).

Command: `.trader`

> 🖥 **Easier from your browser:** in [Aquarius Bot Manager](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki), open the bot's [Control Surface](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki/Control-Surface) and pick **Villager Trading** to turn it on and change its settings with switches and fields. You edit trades and trade groups there too.

## Set it up

1. Build a **compact** trading hall. The bot only trades with villagers it can see; it won't go looking.
2. Place a chest for what you pay with (for example emeralds) and a chest for what you buy. Hoppers keep them going.
3. Add a trade: `.trader add <name> <profession> <pay item> <buy item> <pay chest x y z> <buy chest x y z>`. For trades with two pay items, list both items and both chests.
4. Turn it on: `.trader on`. Check with `.trader list`.

It crafts emerald blocks back into emeralds when it needs to, and for enchanted books it can buy only the enchantment you want. `.trader set help` lists the per-trade options (price caps, restock amounts, enchantment filters, where leftovers go).

Tip: this is the easy way to make the single-enchant books the [Enchanter](Enchanter) uses.
