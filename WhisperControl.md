# WhisperControl

Lets trusted players whisper the bot simple orders in-game. Off by default; turn it on with `.wc on`.

> 🖥 **Easier from your browser:** in [Aquarius Bot Manager](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki), open the bot's [Control Surface](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki/Control-Surface) and pick **Whisper Control** to turn it on and change its settings with switches and fields.

## Orders

Whisper these to the bot (for example `/w <bot> protect`):

| Order | What it does |
| --- | --- |
| `protect` | Stays near you and kills hostile mobs around you. Swaps its elytra for a chestplate when fighting. |
| `come` | Comes to you: walks if close, flies if far. `come <x> <z>` goes to coordinates. |
| `goto <x> <y> <z>` | Goes to exact coordinates. |
| `patrol` | Patrols the area you set with `.wc patrol <x> <y> <z> <range>`. |
| `mine` | Mines the box you set with `.wc mine <x1> <z1> <x2> <z2> <minY> <maxY>`. |
| `stop` | Stops whatever it's doing. |
| `help` | Lists the orders. |

## Who can use it

- With [Access Control](Access-Control) off: only the account owner.
- With it on: players with the `module.whispercontrol` permission plus the module behind each order (KillAura for protect, the pathfinder for come and goto, and so on).

## Keep coordinates out of chat

A whispered `goto` sends your coordinates through chat. With the [ProxyBridge](ProxyBridge) mod, use `/pb goto <x> <y> <z>` instead: it goes straight to the bot and never touches chat. The mod also catches a typed `/w <bot> goto …` and reroutes it.

The bot can only see you when you're nearby. To use `come` or `protect` from far away, turn on `/pb reportpos on` in the mod.

## Tips

- If KillAura is set to attack players, whitelist the person being protected.
- `.wc followradius <blocks>` sets how far it ranges while protecting (default 32).
- `.wc panel` posts a setup panel in Discord.
