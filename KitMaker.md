# KitMaker

Makes kit shulkers in bulk. Show it one example kit and it copies it exactly (same items, same amounts, same slots) until it runs out of shulkers or materials.

Command: `.km`

> 🖥 **Easier from your browser:** in [Aquarius Bot Manager](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki), open the bot's [Control Surface](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki/Control-Surface) and pick **Kit Builder** to turn it on and change its settings with switches and fields. You edit kit templates there too.

## Set it up

1. Around one floor, within reach, set up: a chest of **empty shulkers**, an **empty chest** for finished kits, and chests with the **materials**.
2. Place your **example kit** shulker on the floor near the bot and run `.km template auto`. (Or point it at a placed shulker or a chest holding one with `.km template <x> <y> <z>`.)
3. Stand on the floor and run `.km on`. `.km status` shows what it found.

If your chests can't fill every slot, `.km partial on` builds the kit anyway with the gaps left empty. `.km maxkits <n>` stops after that many. More options: [Command Reference](Command-Reference#kitmaker-km).
