# ElytraPilot — autopilot elytra flight

Autonomous elytra flight: deploys, steers, fires fireworks, **simulates its own physics** to stay on course, routes through the nether, and lands itself — covering long-haul travel, the 2b2t **nether-highway bounce**, and a full **overworld↔nether trip planner**.

Command: `.elytrapilot` (alias `.fly`). Needs an elytra worn; firework rockets in the hotbar for climb/glide travel (the highway bounce uses **no** fireworks).

> ✅ **Nether flight and overworld flight are validated end-to-end on 2b2t.** The highway bounce was reworked in 5.14.0 for Grim's newer elytra checks and has only been tested on a test server so far — supervise its first runs on 2b2t. Long autonomous hauls still benefit from a supervised first run on new terrain.

## Capabilities

### 1. No-firework highway bounce (e-bounce)
A pure-**input** ground bounce along a flat road — the 2b2t obsidian highways or any long flat road — with **no fireworks**. The bot holds forward + sprint, bounces off the road and re-deploys the elytra each hop; glide drag preserves the sprint-jump speed, so speed ramps up to the `maxspeed` cap (default ~40 b/s).

> ⚠️ **Reworked in 5.14.0 — not yet confirmed on 2b2t.** Grim (since early 2025) rejects an elytra deploy that doesn't come from a fresh jump press, or that repeats on the next tick. The old bounce held jump and re-deployed every airborne tick, so 2b2t rubber-banded it to a crawl. The new default **`jumptoggle`** style:
>
> - holds jump on the road, releases it while gliding and toggles it while airborne, so every deploy is a real jump press;
> - flies the fastest pitch for each tick of the hop (`bouncepitchmode optimal`, a solver ported from [Musheor](https://github.com/musheck/musheor-addon)), or a fixed angle (`bouncepitchmode fixed`, `bouncefixedpitch 72.4`);
> - re-deploys the same tick the server ends the glide (`bounceedgedeploy on`).
>
> On a Paper 1.21.4 test server running public Grim it holds **~36 b/s with no flags or setbacks** at 50–108 ms ping, on straight and diagonal headings. 2b2t runs its own Grim build, so watch the first runs; `fly bouncestyle legacy` restores the old style. AntiAFK pauses while ElytraPilot is on.

It sustains itself indefinitely:
- **0-tick elytra hot-swap** — when the worn elytra wears down it atomically swaps in a fresh spare from the hotbar in a single tick (no landing, fall-flying never breaks). Spares in the main inventory fall back to a brief land-swap.
- **Ender-chest elytra resupply** — when fresh spares run low it runs a Regear cycle (place ender chest → pull a kit shulker → swap fresh elytras in / spent out → return the kit → recover the chest) and resumes the bounce. Needs a carried ender chest, a silk-touch pickaxe, and a kit shulker of elytras in ender storage.
- **Obstacle stall→pass** and **centerline tracking** route around griefed road blocks and keep the bot on the road axis.

```
.fly highway <N/S/E/W/NE/SE/NW/SW>   # pick a 2b2t nether highway from 0,0
.fly road <y>                         # or: any flat road, at its surface Y...
.fly heading <yaw>                    # ...along a Minecraft yaw (0 south, 90 west, 180 north, -90 east)
.fly ebounce on                       # arm the no-firework bounce
.fly bouncedebug on                   # optional: per-tick telemetry in the log
.fly restart                          # one-shot clean re-arm after a stall
```

### 2. Baritone-style nether flight
For open-nether travel (not a highway), a per-tick **physics-simulation solver** flies the route the way a human "constantly corrects," and native [nether-pathfinder](https://github.com/babbaj/nether-pathfinder) routing plans a path through **unloaded** chunks in ~1s from seed terrain generation — *the native route is the flight plan*. It follows the route through holes rather than climbing to open air, with lava recovery (swim to surface, then redeploy + fire) and a totem-pop abort + logout.

`.fly trip nether <x> <z>` has flown the full leg and **landed on target at full HP with no totems**; 700-block trips are proven (~3.5-block accuracy).

```
.fly trip nether <x> <z>     # fly to nether coords via the native route
.fly native on/off           # native nether-pathfinder routing (default on; legacy A* behind off)
.fly maxflight <ticks>       # safety cap on a single flight leg (raise for long hauls)
```

### 3. Overworld flight from spawn
`.fly trip <x> <z>` is overworld-direct near spawn. From a naked spawn it **gears itself up from nothing** — opens a container with no line of sight, self-kills to relocate when stuck, and matches a kit by contents (elytra + fireworks gate) — then flies a **distance-scaled climb / free-glide** cruise (firework-climb to a ceiling, free-glide down to a floor, repeat, so most of the trip is free) and lands dead-on. A full naked-spawn → 25k → on-target landing (HP 20, no rocket depletion) is done.

```
.fly to <x> <z>              # point-to-point climb/glide, then land
.fly trip <x> <z> [y]        # plan a journey (overworld-direct, or routed through the nether)
.fly trip off                # cancel an in-progress trip
```

## Hover flight (6b6t)

A 6b6t-native alternative to the e-bounce above, which is tuned for 2b2t's anti-cheat specifically. Once a real elytra takeoff is confirmed by the server's own gliding flag,
every tick asserts an absolute target position directly instead of simulating physics — travel at
any chosen speed, **including a dead stop (a true hover)**, at zero firework cost. The server drops
the gliding flag periodically even mid-hover; that's routine, not a failure, and gets redeployed
automatically.

Goes through a normal takeoff (unlike e-bounce, which skips straight to its own ground relaunch),
then holds whatever altitude that takeoff left it at — there's no vertical control yet, and it
doesn't auto-land on arrival (`fly toggle off` / `fly restart` stop and restart a leg). See **[6b6t
support](6b6t-Support)** for the rest of what's 6b6t-specific.

```
fly hover on                 # arm hover-flight mode instead of e-bounce/cruise
fly to <x> <z>                # point-to-point at takeoff altitude, then hovers in place on arrival
```

> 🧪 **New — not yet live-tested against 6b6t.** Unlike the three validated capabilities above,
> this hasn't flown live yet. Supervise a first run.

## Pitstop & goal stop *(5.8.0)*

The pilot can **stop at a programmed goal to log out and/or anchor its respawn point** — at an intermediate **pitstop** along the way, and/or at the flight's **ultimate goal**. The two behaviours are independent and both default **off**.

- **Logout stop** — on arrival it lands, logs out, and (optionally) logs back in after a timer. The timer is **optional**: with no timer (`timer off`) it stays logged out for a manual reconnect. A trip resumes toward its destination automatically on relogin.
- **Set-spawn** — on arrival it anchors a respawn point: places + sets a **bed** in the overworld, or a **respawn anchor charged with glowstone** in the nether. **Best-effort** — if it can't (no bed/anchor/glowstone, or nowhere flat to place), it warns and still logs out. `relogonfail off` keeps the bot logged out on a *failed* spawn-set, so it never returns to an unanchored spot.

The **pitstop** is a geofenced coordinate (`fly pitstop at <x> <z>`): when the bot flies within `radius` of it (in the matching dimension) it runs the stop, then continues to the ultimate goal. The **goal** stop runs once at the true final destination — for a standalone `fly to`, or once at the end of a `fly trip` (never at an intermediate leg).

```
.fly pitstop at <x> <z>          # program the intermediate stop (uses the current dimension)
.fly pitstop logout on            # log out on arrival; relogin after the timer
.fly pitstop setspawn on          # set a bed / charged respawn anchor on arrival
.fly pitstop timer <min> | off    # relogin delay (off / 0 = stay logged out)
.fly goal logout on | setspawn on | timer <min>|off   # the same, at the ultimate destination
```

> 🧪 New in 5.8.0, **off by default — not yet live-tested.** The bed/anchor spawn-set and the relogin timing especially warrant a supervised first run.

## Setup guide

1. Wear an elytra. For climb/glide travel, put a stack (or several) of firework rockets in the hotbar. For self-sustaining bounce hauls, add spare elytras (hotbar for seamless swaps) and, optionally, a carried ender chest + silk-touch pickaxe + a kit shulker of elytras in ender storage with `.fly resupply on`.
2. **Highway bounce:** `.fly highway <dir>` then `.fly ebounce on` (or `.fly restart`).
3. **Long haul / nether:** `.fly trip <x> <z>` (auto-routes overworld or through the nether), or `.fly trip nether <x> <z>` to fly nether coordinates directly.

## Commands

```
.elytrapilot on/off
.fly to <x> <z>                    # point-to-point climb/glide, then land
.fly heading <yaw>                 # free-fly a Minecraft yaw until stopped (0 south, 90 west, 180 north, -90 east)
.fly trip <x> <z> [y]              # plan a journey (overworld, or routed through the nether)
.fly trip nether <x> <z>           # fly nether coordinates via the native route
.fly trip highways on/off          # nether leg: bounce a highway vs fly open-nether
.fly trip off                      # cancel an in-progress trip
.fly highway <N/S/E/W/NE/SE/NW/SW> # follow a 2b2t nether highway from 0,0
.fly ebounce on/off | road <y> | maxspeed <bps>
.fly bouncestyle jumptoggle|legacy | bouncepitchmode optimal|fixed | bouncefixedpitch <deg> | bounceedgedeploy on/off | bouncedebug on/off
.fly restart                       # one-shot clean re-arm of the current mode
.fly native on/off | maxflight <ticks> | seed <n>   # native nether-pathfinder routing
.fly swap on/off | swapdur <n> | sparedur <n>       # mid-flight elytra swap
.fly resupply on/off | resupplyspares <n> | resupplycount <n>   # ender-chest elytra resupply
.fly pitstop at <x> <z> | logout on/off | setspawn on/off | timer <min>|off | nether on/off | radius <n> | relogonfail on/off | off
.fly goal logout on/off | setspawn on/off | timer <min>|off | relogonfail on/off   # log out / set spawn at the destination
.fly ceiling <y> | floor <y> | glidepitch <deg> | climbpitch <deg>   # climb/glide profile
.fly nethercruise <y> | netherceiling <y> | netherfrontier <slow> <hold>
```

Many more fine-tuning knobs exist (the bounce dive/redeploy tuning, cruise economy, solver sim depth, reroute angles, landing search). Run `.fly` with no arguments for the full list — e.g. `boostspeed`, `lookahead`, `arrive`, `descend`, `glideratio`, `solver`, `simticks`, `reroute`, `landsearch`, `baritoneland`, `bouncedive`, `bouncedeploy`, `bounceredeployvy`, `setbackhold` (the `bounce*` dive/redeploy knobs apply to the `legacy` style).
