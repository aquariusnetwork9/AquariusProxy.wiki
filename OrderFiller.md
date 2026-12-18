# OrderFiller

Delivers paid orders for the [Order System](OrderSystem): it fetches the right kit shulkers from the stash, puts them in the order's pickup chest, and sends a receipt to Discord. One order at a time; it never breaks or places blocks.

Command: `.of`. Needs the stash database and a recent [StashScanner](StashScanner) scan.

## Set it up

1. Register pickup chests: `.order outgoing <x> <y> <z> [label]`
2. Optional: `.of maxpertrip <n>` (shulkers per trip, about the number of free inventory slots), `.of manifestchannel <channel id>` (where receipts go).
3. `.of on`. It waits until a paid order comes in.

If a kit is missing (stock changed since the last scan), the order still completes and the receipt shows what was short. `.of partial off` makes orders all-or-nothing. `.of pause` / `.of resume` hold and continue; `.of test <order>` runs a paid order by hand.
