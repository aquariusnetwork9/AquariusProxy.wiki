# PearlPlus

Players whisper the bot `load` and it opens their stasis chamber, teleporting them home. Based on [PearlPlus](https://github.com/duccss/PearlPlus) by duccss. To stock chambers with pearls, see [PearlDrop](PearlDrop).

Command: `.pp`

> 🖥 **Easier from your browser:** in [Aquarius Bot Manager](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki), open the bot's [Control Surface](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki/Control-Surface) and pick **Pearl Stasis** to turn it on and change its settings with switches and fields. You edit pearl spots there too; the **📍** button fills in the coordinates of the block the bot is looking at.

## Set it up

1. Build your stasis chambers.
2. Register each player's pearl: `.pp add <player> <name> <x> <y> <z>` (the block the bot clicks to trigger the chamber).
3. Optional: `.pp defaultpearlid <name>` so a plain `load` works.
4. Optional: only allow certain players with `.pp whitelist on` and `.pp whitelist add <player>`.
5. Optional: refill pearls from a chest with `.pp set-restock-container <x> <y> <z>`.
6. Turn it on: `.pp on`

Players then whisper the bot `load` or `load <name>`. Change the word with `.pp loadcommand <word>`.

Other useful options: `.pp list`, `.pp del <player> <name>`, `.pp autodetect on` (registers new pearls by itself), `.pp returnpos on` (goes back to where it stood).

If you have an old PearlPlus jar in the `plugins` folder, delete it.

## Web API

Lets the [PearlPlus client mod](https://github.com/aquariusnetwork9/PearlPlusMod-NG) load pearls without whispering. Off by default.

1. Pick a port: `ppApi port <port>`
2. Give each player a token: `ppApi user add <player>`. It's shown once; `ppApi user reset <player>` makes a new one. A token only loads that player's own pearls.
3. `ppApi on`, and open the port in your firewall if players connect from outside.

Or let players get their own token through the mod with `ppApi selfService on`.

All options: [Command Reference](Command-Reference#pearlplus-pp).
