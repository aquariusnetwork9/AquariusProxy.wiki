# ElytraPilot

Elytra autopilot. It takes off, steers, uses fireworks, finds its way through the nether and lands by itself. Three main modes: bouncing along a highway with no fireworks, flying through the nether, and long trips that pick the best route.

Command: `.fly`. The bot needs an elytra on and, for normal flight, fireworks in the hotbar.

> 🖥 **Easier from your browser:** in [Aquarius Bot Manager](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki), open the bot's [Control Surface](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki/Control-Surface) and pick **Elytra Autopilot** to turn it on and change its settings with switches and fields. Click anywhere on its map to set a destination, then **▶ Send to Elytra**. You edit saved trips there too.

## Highway bounce (e-bounce)

Bounces along a flat road (the 2b2t nether highways, or any long flat road) with **no fireworks**, at up to about 40 blocks/second.

1. Pick the road: `.fly highway <N/S/E/W/NE/SE/NW/SW>` for a 2b2t highway, or `.fly road <y>` plus `.fly heading <yaw>` for any flat road (yaw: 0 south, 90 west, 180 north, -90 east).
2. Start: `.fly ebounce on`. If it stalls, `.fly restart`.

**Works on 2b2t.** It holds 35-39 blocks/second on the 2b2t highways with no setbacks. Use `.fly highway <dir>` on the 2b2t highways: it keeps the bot on the centre line. `.fly heading` on its own doesn't steer back to the middle, so when the bot is already on a spawn highway it switches to that highway's centre line by itself.

### How it gets past things

The bot looks 8-32 blocks down the road while it bounces:

- **Something in the lane** (a block, a torch post, a wall at one side): it moves over to a clear lane that still has floor, and carries on at full speed.
- **Nothing clear** (a full wall, a 2-high doorway): it stops before it, walks through or around, and starts bouncing again on the other side.
- **The road steps down a block**: it follows the new level. A small bump (slab height) or a short hole is bounced straight over.
- **Stuck against something**: after a few setbacks in a row it stops and walks past instead of hitting it again.

`.fly bouncestyle legacy` brings back the old pre-Grim style (it gets flagged on 2b2t).

For long hauls it keeps itself going:

- **Spare elytras** in the hotbar are swapped in mid-air when the worn one runs low.
- **Resupply** (`.fly resupply on`): with an ender chest, a silk-touch pickaxe and a shulker of elytras in the ender chest, it restocks spares on the road and carries on.
- It steers around griefed blocks and keeps to the middle of the road.

Carry spares: a worn-out elytra stops the bounce.

## Nether flight

`.fly trip nether <x> <z>` plans a route through the nether, even through unloaded chunks, and flies it. It handles lava and holes, and logs out if a totem pops. Proven on 2b2t with landings a few blocks from the target.

## Long trips

`.fly trip <x> <z>` plans the whole journey: straight across the overworld near spawn, or through the nether for longer distances. From a bare spawn it can gear itself up from a nearby kit first. It climbs with fireworks and glides down to save rockets, then lands on target.

- `.fly to <x> <z>`: simple point-to-point flight.
- `.fly trip off`: cancel.

## Stops along the way

ElytraPilot can stop to **log out** or **set spawn** (a bed in the overworld, a charged respawn anchor in the nether), either at a pitstop on the way or at the destination. Both are off by default.

- `.fly pitstop at <x> <z>`, then `.fly pitstop logout on` and/or `.fly pitstop setspawn on`.
- `.fly goal logout on` / `.fly goal setspawn on` for the destination.
- `.fly pitstop timer <minutes>` logs back in after a while; `off` stays logged out.

## Hover flight (6b6t)

`.fly hover on`, then `.fly to <x> <z>`: flies at any speed, including standing still in the air, with no fireworks. Built for 6b6t and not yet tested there. See [6b6t support](6b6t-Support).

## More settings

`.fly` on its own lists every setting (climb height, speeds, swaps and more). The main ones are in the [Command Reference](Command-Reference#elytrapilot-fly).
