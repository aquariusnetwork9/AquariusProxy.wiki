# StashScanner

Counts the kits in your stash for the [Order System](OrderSystem). It walks your chests, reads every shulker inside without placing it, works out which kit it is, and saves the count to the database. It never breaks, places or takes anything.

Command: `.ss`. Needs the stash database: see [Order System](OrderSystem#set-it-up).

## Use it

1. Point it at the stash: `.ss region <x> <y> <z> <radius>` (`0 0 0` uses where the bot stands).
2. Scan: `.ss scan`
3. The first time, it doesn't know your kits yet. Run `.ss dump` to list the shulkers it didn't recognise, name them in a `kits.json` file, load it with `.ss seed kits.json` and scan again. (`.ss seed` alone loads an example list.)

The latest complete scan becomes the stock customers can order. Chests it can't reach are skipped and listed in the report.
