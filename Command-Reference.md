# Command Reference

Prefix: **none** in the terminal, `.` in Discord, `/` or `!` in-game (configurable). Aliases shown in parentheses. Each module's page has the full description + setup guide.

For the **stock** ZenithProxy commands (`connect`, `disconnect`, `help`, `antiafk`, `autoeat`, `killaura`, `autototem`, `autoarmor`, `visualrange`, `spammer`, `autofish`, `playtime`, `stats`, `waypoints`, …) run `help`, or see the [2b2t.vc command wiki](https://wiki.2b2t.vc/Commands).

## [AquariusMiner](AquariusMiner) (`aqm`)

```
.aquariusminer on/off
.aqm minY <y> | maxY <y>
.aqm here <length> <width>            # box: length forward, width right, from bot pos+facing
.aqm area unlimited | chunks <width> <length> | anchor <center/corner> | corners <x1> <z1> <x2> <z2>
.aqm keep add <item> | remove <item> | list | clear | reset
.aqm cave on/off
.aqm legit on/off                     # break only blocks in line of sight
.aqm reach <blocks> | sprint on/off
.aqm fullstacks on/off | freeslots <n>
.aqm dryrun on/off | badfood on/off | autodc on/off | pauseplayer on/off
.aqm restock on/off | shovel on/off
.aqm food on/off | food count <n> | food min <n>
.aqm clearbox <size> | layer <blocks>
.aqm verify on/off | verify retries <n>
.aqm collect on/off | collect seconds <n>
.aqm scan
.aqm deposit on/off
.aqm deposit chest add <x> <y> <z> | clear
.aqm deposit supply add <x> <y> <z> | clear
.aqm deposit refill on/off | empties <n> | maxdist <blocks>
.aqm sniff …                          # see the AquariusSniffer page
```

## [AquariusSniffer](AquariusSniffer) (`aqm sniff`)

```
.aqm sniff on/off | dump | clear | 1s | 3s | 5s | 10s
.aqm sniff live on/off | body on/off | dir in/out/both
.aqm sniff filter <text>/off | template <name>/list/off
```

## [VillagerTrader](VillagerTrader) (`trader`)

```
.trader on/off
.trader add <id> <profession> <inputItem1> <outputItem> <inputItem1ChestPos> <outputChestPos>
.trader add <id> <profession> <inputItem1> <inputItem2> <outputItem> <input1ChestPos> <input2ChestPos> <outputChestPos>
.trader del <id> | clear | list
.trader set help                      # prints all per-trade setting subcommands
.trader waitForInteractTimeout <ticks>
.trader logTradeStatusToDiscord on/off
```

## [PearlPlus](PearlPlus) (`pp`)

```
.pearlplus on/off
.pp list | list clear
.pp add <playerName> <pearlId> <x> <y> <z>
.pp del <playerName> <pearlId>
.pp defaultpearlid <word|none>
.pp load <playerName> <pearlId>
.pp returnpos on/off | strict on/off
.pp autodetect on/off | autodetect temp on/off | distancecheck on/off | autodefault on/off
.pp whitelist on/off | add | remove | clear | list
.pp droppearlafterload on/off
```

## [PearlDrop](PearlDrop) (`pd`)

```
.pearldrop on/off
.pd scan [radius] | list
.pd drop <x> <y> <z> [n] | pick <indices> | all
.pd count <n> | stop
.pd depth <n> | radius <n> | yrange <n> | tolerance <n>
.pd spacing <ticks> | eyeheight <d> | priority <n>
.pd closetrapdoor on/off
```

## [KitMaker](KitMaker) (`km`)

```
.kitmaker on/off
.km template <x> <y> <z>
.km scanradius <n> | floorband <down> <up>
.km match loose/smart/exact | enchantlevels on/off
.km maxkits <n> | pauseplayer on/off | autodc on/off
.km status
```

## [Regear](Regear) (`rg`)

```
.regear on/off
.rg name <text> | color <name>/off | scanradius <n>
.rg armor on/off | totem on/off | return on/off | pauseplayer on/off | once on/off
```

## [ElytraPilot](ElytraPilot) (`fly`)

```
.elytrapilot on/off
.fly to <x> <z> | heading <degrees>
.fly trip <x> <z> [y] | trip nether <x> <z> | trip highways on/off | trip off
.fly highway <N/S/E/W/NE/SE/NW/SW>
.fly ebounce on/off | road <y> | maxspeed <bps> | restart
.fly native on/off | maxflight <ticks> | seed <n>          # native nether-pathfinder routing
.fly resupply on/off | resupplyspares <n> | resupplycount <n>   # ender-chest elytra resupply
.fly ceiling <y> | floor <y> | glidepitch <deg> | climbpitch <deg>
.fly swap on/off | swapdur <n> | sparedur <n>
.fly nethercruise <y> | netherceiling <y> | netherpath on/off | netherfrontier <slow> <hold>
# + boostspeed, interval, lookahead, arrive, descend, glideratio, groundy, takeoff, solver,
#   simticks, reroute, landsearch, baritoneland, bouncedive, bouncedeploy, pass — run `.fly`
```

## [Enchanter](Enchanter) (`enc`)

```
.enchanter on/off
.enc scan | status | templates
.enc radius <n> | band <down> <up>
.enc variant <group> <choice>         # e.g. sword_damage smite, tool_yield silk_touch
.enc max <n>
.enc xp on/off | xpbuffer <levels> | xpreserve <n>
.enc pace <action> <settle> <fill> <anvil>
.enc pauseplayer on/off | autodc on/off
```

# Stash system

Requires the data layer (Postgres + Redis). One-command localhost setup: `database stash setup` (or `.db stash on` + `.db on` to add it to an existing DB setup). See [Order System](OrderSystem).

## [StashScanner](StashScanner) (`ss`)

```
.stashscanner on/off | scan
.ss mode region/list
.ss region <x> <y> <z> <radius>       # 0 0 0 = use the bot's feet as the origin
.ss band <down> <up>
.ss dryrun on/off
.ss seed [path]                        # load kits.json into the catalog (default: bundled example)
.ss dump                               # print unmatched content signatures to label
.ss status
```

## [OrderFiller](OrderFiller) (`of`)

```
.orderfiller on/off | pause | resume
.of maxpertrip <n> | partial on/off
.of manifestchannel <id>
.of test <order_id>                    # dispatch a paid order without Redis
.of status
```

## [Order System](OrderSystem) (`order`, alias `ord`)

```
.order catalog | stock
.order <kit:qty> [kit:qty ...]         # e.g. .order pvp:5 obby:3 food:5
.order status <order_id> | cancel <order_id>
.order paid <order_id> [ref]           # admin/test: mark paid + enqueue
.order outgoing <x> <y> <z> [label]    # admin: register a pickup chest
```
