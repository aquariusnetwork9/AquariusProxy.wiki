# Movement & Transport

For flying, see [ElytraPilot](ElytraPilot).

## Walking (pathfinder)

The bot walks, mines and builds its way around using a built-in version of Baritone. Command: `.b`

- `.b goto <x> <z>` or `.b goto <x> <y> <z>`: walk somewhere.
- `.b goto <waypoint>`: walk to a saved waypoint (`waypoints add <name> <x> <y> <z>`).
- `.b follow <player>`: follow someone.
- `.b mine <block>`: mine a block type.
- `.b stop`: stop.

## Bubble columns

The pathfinder rides bubble columns by itself: soul sand columns up, magma columns down. Just use `.b goto` as normal. Aim for a solid block at the top or bottom, not the column itself. It can overshoot a little when stepping off.

## Boats

The bot can drive a boat across open water. Command: `.boat`

1. Get the bot within about 8 blocks of a boat and run `.boat mount`.
2. `.boat goto <x> <z>`: it steers there and stops.

Open water only: it doesn't steer around islands. `.boat stop` stops; `fwd`, `back`, `left` and `right` steer by hand.
