# PearlDrop

Stocks stasis chambers: the bot walks to each chamber, throws an ender pearl in and steps back. The other half of [PearlPlus](PearlPlus).

Command: `.pd`. The bot needs ender pearls.

> 🖥 **Easier from your browser:** in [Aquarius Bot Manager](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki), open the bot's [Control Surface](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki/Control-Surface) and pick **Pearl Drop** to turn it on and change its settings with switches and fields.

## Use it

1. Stand near your chambers and run `.pd scan`. It lists every chamber with a number and whether it's empty.
2. Fill them:
   - `.pd all`: every empty chamber.
   - `.pd pick 1 3 4`: chosen ones from the list.
   - `.pd drop <x> <y> <z>`: the empty chamber nearest those coordinates.
3. `.pd stop` cancels.

`.pd count <n>` sets how many pearls go in each chamber. More options: [Command Reference](Command-Reference#pearldrop-pd).
