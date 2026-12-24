# Access Control

Lets several people share one bot, each with only the permissions you give them. **Off by default**; with it off, only the owner and whitelisted players get in, as in ZenithProxy.

Command: `perms` (admins only)

## Roles

| Role | Can |
| --- | --- |
| **admin** | Everything, including managing permissions |
| **operator** | Use every module |
| **user** | Join and control the bot, with the groups you give them |
| **guest** | Only pull their own pearl |

Anyone not on the list gets nothing. Give a user extra abilities with groups: **movement**, **travel** (elytra), **combat**, **crafting** (trading, mining, kits, enchanting) and **automation**. A few sensitive modules stay admin-only.

## Set it up

Add yourself and your admins first so you don't lock yourself out (the account owner is always admin).

1. `perms user add <name> user`: add someone with a role.
2. `perms user grant <name> group.travel`: give them a group. (`perms user deny <name> <permission>` takes something away.)
3. `perms enable on`: turn it on.

Already have a whitelist? `perms migrate` shows what would change and `perms migrate apply` turns it into roles.

## Tokens and the API

Members can control the bot from outside the game (for example with the [ProxyBridge](ProxyBridge) mod) using a personal token:

1. `perms token issue <name>` (shown once; give it to them).
2. `perms api on`

The API only listens on the machine itself by default. If members connect from elsewhere, put it behind a firewall or VPN; don't open it to the whole internet.

## Other ways to manage it

- `perms panel` posts a control panel in Discord.
- The ProxyBridge mod's `/pb admin` opens a screen in-game.

Sharing the bot through a browser instead? [Aquarius Bot Manager](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki) has its own logins and share links, each with their own permissions. See [Security](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki/Security).

All commands: [Command Reference](Command-Reference#access-control-perms).
