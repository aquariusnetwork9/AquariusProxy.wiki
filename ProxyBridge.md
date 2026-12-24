# ProxyBridge

A Fabric mod (Minecraft 1.21.4) that members install in their own game to work with the bot. Download it from [ProxyBridge on GitHub](https://github.com/aquariusnetwork9/ProxyBridge).

## What it does

- **Waypoints:** shows the bot's empty stasis chambers in the world, on screen and in Xaero's Minimap.
- **Pull your pearl from anywhere:** `/pb pull` or a key.
- **Send the bot somewhere without typing coordinates in chat:** `/pb goto <x> <y> <z>`.
- **Command the bot even when you're chat-muted:** whispers to the bot go through the API instead.
- **Manage permissions in-game:** `/pb admin` (admins).
- **Let the bot find you when you're far away:** `/pb reportpos on` (off by default; it shares your location with the bot owner).

## Set it up

1. Install the mod with Fabric API. Xaero's Minimap is optional.
2. Ask the bot owner for the bot's **address and your token** (see [Access Control](Access-Control)).
3. Add the bot: `/pb bots add <name> <address> <token>`, then `/pb bots default <name>`.
4. So whispers reroute: `/pb bots ign <name> <bot's in-game name>`.
5. Optional: set a pull key under **Controls → ProxyBridge**.

**Bot owners:** the bot's side of ProxyBridge (on/off, and which commands the mod may run) is under **Proxy Bridge** on the bot's [Control Surface](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki/Control-Surface) in [Aquarius Bot Manager](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki).

All commands: [Command Reference](Command-Reference#proxybridge-pb).
