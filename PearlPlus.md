# PearlPlus — stasis pearl loader

A stasis-pearl loader baked in from the [PearlPlus 2.2.1](https://github.com/duccss/PearlPlus) plugin (by duccss / steve2b2t / Leonetic). Players whisper the bot to teleport themselves home via a stored ender pearl trapped in a stasis chamber. Coexists with ZenithProxy's separate `PearlLoader` — no collision.

Command: `.pearlplus` (alias `.pp`). The HTTP API for the PearlPlus client mod is built in too: see [Web API](#web-api) below.

The **deposit** side — throwing pearls *into* chambers to stock them — is a separate module: see [PearlDrop](PearlDrop).

A `PearlPlus` or `PearlPlusWebAPI` jar in `plugins/` is ignored; delete it after updating.

## What it does

- Per-player stored pearls (a player can have several, each with an id and a trigger location), an optional default pearl id, and a whitelist.
- Players whisper `load` (default pearl) or `load <id>` and the bot pulls that player's pearl. The word is configurable with `.pp loadcommand <word>`.
- Grim-safe loading: the bot looks at the trapdoor before clicking, aims at its real interaction box, and releases its claim on the chamber after a load.
- Auto-detect of newly placed pearls (with an optional temporary mode + distance check), optional return-to-start-position after firing, and optional drop-pearl-after-load.
- Optional restock: when the bot runs out of pearls after a load, it refills from a container you set.

## Setup guide

1. Build your stasis chambers and note each trigger block / pearl location.
2. Register a pearl for a player: `.pp add <playerName> <pearlId> <x> <y> <z>`.
3. (Optional) set a default so a bare `load` works: `.pp defaultpearlid <id>`.
4. (Optional) lock it down: `.pp whitelist on` then `.pp whitelist add <playerName>`.
5. (Optional) restock from a chest: `.pp set-restock-container <x> <y> <z>`.
6. Enable it: `.pp on`. Players now whisper the bot `load` / `load <id>`.

## Commands

```
.pearlplus on/off
.pp list | list clear
.pp add <playerName> <pearlId> <x> <y> <z>
.pp del <playerName> <pearlId>
.pp defaultpearlid <word|none>
.pp load <playerName> <pearlId>
.pp loadcommand <word>
.pp returnpos on/off
.pp strict on/off
.pp autodetect on/off
.pp autodetect temp on/off
.pp distancecheck on/off
.pp autodefault on/off
.pp whitelist on/off | add | remove | clear | list
.pp droppearlafterload on/off
.pp set-restock-container <x> <y> <z> | set-restock-container clear
.pp debug true/false
```

## Web API

The [PearlPlusWebAPI](https://github.com/aquariusnetwork9/PearlPlusWebAPI) HTTP API is part of AquariusProxy, so the [PearlPlus client mod](https://github.com/aquariusnetwork9/PearlPlusMod-NG) can load pearls without whispering. It is **off** by default.

1. `ppApi port <port>` and, if it should only be reachable locally or over a VPN, `ppApi bindHost <host>` (default `0.0.0.0`).
2. Give each player their own token: `ppApi user add <playerName>`. The token is shown once; `ppApi user reset <playerName>` makes a new one. A player token only works for that player's pearls.
3. `ppApi on`, and open the port in your firewall if players connect from outside.

Players can also get a token themselves with `ppApi selfService on`: the client mod proves their Minecraft account through `/pearlplus/auth/challenge` and `/pearlplus/auth/verify`.

| Endpoint | What it does |
| --- | --- |
| `POST /pearlplus/status` | The caller's pearls and default pearl. |
| `POST /pearlplus/load` | Load one of the caller's pearls. |
| `POST /pearlplus/auth/challenge`, `/pearlplus/auth/verify` | Self-service token for a Mojang-verified player. |

Requests carry the token in the `Authorization` header. Settings live in `config.json` under `client.extra.pearlPlus.webApi`.

```
ppApi on/off
ppApi port <port> | bindHost <host>
ppApi auth <token> | auth regenerate       # the master token
ppApi masterToken on/off
ppApi user add|reset|remove <playerName> | user list
ppApi selfService on/off | selfService cooldown <minutes>
ppApi rateLimiter on/off | rateLimiter requestsPerMinute <requestCount>
```
