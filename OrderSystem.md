# Order System

A kit shop run by the bot. [StashScanner](StashScanner) counts the kits in your stash, customers order, the order waits for payment, and [OrderFiller](OrderFiller) carries the kits to a pickup chest and posts a receipt in Discord.

Command: `.order`

## How an order goes

1. A customer orders, for example `.order pvp:5 obby:3`. The stock is held for 15 minutes.
2. They pay. Your shop bot confirms it, or you run `.order paid <order>`.
3. OrderFiller fetches the kits and puts them in a pickup chest.
4. A receipt goes to Discord showing what was delivered, and anything short.

Customers only ever see the pickup chest: your stash location never leaves the database.

## Set it up

1. Install **Postgres** and **Redis** on the same machine, then run `database stash setup`. If Postgres needs a password or runs elsewhere, set it with `.db password`, `.db host` and so on, then run the setup again.
2. Scan your stash and set up the kit list: see [StashScanner](StashScanner).
3. Register pickup chests: `.order outgoing <x> <y> <z> [label]`
4. Turn on delivery: `.of on`
5. Test it: place an order and run `.order paid <order>`.

A shop or ticket bot can confirm payments automatically by sending them to the bot through Redis.

## Commands

- `.order catalog` / `.order stock`: kit types and what's in stock.
- `.order <kit:amount> …`: place an order.
- `.order status <order>` / `.order cancel <order>`
- `.order paid <order>`: mark as paid (admin).
- `.order outgoing <x> <y> <z>`: add a pickup chest (admin).
