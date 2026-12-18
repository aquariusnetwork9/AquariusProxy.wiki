# 6b6t support

> 🧪 **New and not yet tested on 6b6t.** Watch the first runs.

AquariusProxy was built for 2b2t; this page covers what's been added for 6b6t. All of it only switches on when the server address ends in `6b6t.org`, so 2b2t and other servers aren't affected.

## Cracked accounts

6b6t accepts cracked accounts. In the **terminal**:

1. `unsupported auth type offline`
2. `unsupported auth offlineUsername <name>`
3. `unsupported auth crackedLoginPassword <password>`: your 6b6t `/login` password. Set it in the terminal only, never in Discord or chat. The bot types `/login` for you when 6b6t asks.
4. `server 6b6t.org`, then `connect`.

## The login lobby

A new 6b6t connection passes through a login lobby and a main lobby before the real world, and sometimes a holding server while 6b6t restarts. The bot walks through this by itself and only counts itself online (and starts its modules) once it's really in the world. Nothing to set up.

## /tpa auto-accept

The bot accepts `/tpa` requests from players on its list, and only them:

- `sixb6ttpa add <name>`
- `sixb6ttpa del <name>`
- `sixb6ttpa list`

It only accepts; it never sends requests.

## Hover flight

`.fly hover on`, then `.fly to <x> <z>`: elytra flight at any speed, including hovering in place, with no fireworks. See [ElytraPilot](ElytraPilot#hover-flight-6b6t).

## Homes

6b6t replaced `/home` with an in-game menu, so there's no homes feature for now.
