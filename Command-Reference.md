# Command Reference

Every AquariusProxy command on one page. Type them with no prefix in the terminal, `.` in Discord, or `/` or `!` in-game. `help <command>` shows any command's full options; each module's page explains how to use it.

ZenithProxy's own commands (AntiAFK, AutoEat, KillAura and the rest) work as usual: run `help`, or see the [ZenithProxy command list](https://wiki.2b2t.vc/Commands).

> 🖥 **Rather click than type?** [Aquarius Bot Manager](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki) has switches and settings for the modules on the bot's [Control Surface](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki/Control-Surface), its own tabs for the builder, the AutoCrafter, the Renamer and the BundleMaker, and a console with autocomplete for everything else.

## Everyday

```
connect / disconnect        log in / out of the server
reconnect                   log out and back in
status                      what the bot is doing
server <address>            change server
inventory                   show and move items
waypoints add <name> <x> <y> <z>
help [command]
```

## Walking (`.b`) and boats (`.boat`)

```
.b goto <x> <z> | goto <x> <y> <z> | goto <waypoint>
.b follow <player> | mine <block> | stop
.boat mount | goto <x> <z> | stop
```

## AquariusMiner (`.aqm`)

```
.aqm on/off
.aqm minY <y> | maxY <y>
.aqm here <length> <width> | area corners <x1> <z1> <x2> <z2> | area unlimited
.aqm keep add <item> | remove <item> | list
.aqm reach <blocks> | sprint on/off | legit on/off
.aqm pauseplayer on/off | autodc on/off
.aqm food on/off | restock on/off | shovel on/off
.aqm deposit on/off | deposit chest add <x> <y> <z>
.aqm scan
```

## AquariusSniffer (`.aqm sniff`)

```
.aqm sniff on/off | dump | clear | 1s | 3s | 5s | 10s
.aqm sniff template <name>/off | filter <text>/off | dir in/out/both | body on/off
```

## PearlPlus (`.pp`)

```
.pp on/off
.pp add <player> <name> <x> <y> <z> | del <player> <name> | list
.pp defaultpearlid <name>/none | loadcommand <word>
.pp load <player> <name>
.pp whitelist on/off | add <player> | remove <player> | list
.pp autodetect on/off | returnpos on/off | droppearlafterload on/off
.pp set-restock-container <x> <y> <z> | set-restock-container clear

ppApi on/off | port <port>
ppApi user add <player> | reset <player> | remove <player> | list
ppApi selfService on/off
```

## PearlDrop (`.pd`)

```
.pd scan [radius] | list
.pd all | pick <numbers> | drop <x> <y> <z>
.pd count <n> | stop
.pd closetrapdoor on/off
```

## VillagerTrader (`.trader`)

```
.trader on/off
.trader add <name> <profession> <pay item> <buy item> <pay chest x y z> <buy chest x y z>
.trader add <name> <profession> <pay 1> <pay 2> <buy item> <pay 1 chest> <pay 2 chest> <buy chest>
.trader del <name> | clear | list
.trader set help
```

## KitMaker (`.km`)

```
.km on/off
.km template auto | template <x> <y> <z>
.km scanradius <n> | match loose/smart/exact
.km maxkits <n> | partial on/off
.km pauseplayer on/off | autodc on/off
.km status | panel
.km bundle <slot> add <item> <count> | bundle <slot> clear | bundle <slot> list   (6.1)
```

## Regear (`.rg`)

```
.rg on/off
.rg name <name> | color <colour>/off
.rg armor on/off | totem on/off | return on/off | once on/off
```

## Enchanter (`.enc`)

```
.enc on/off
.enc scan | status | templates
.enc variant <group> <choice>
.enc curse <item> vanishing/binding on/off
.enc max <n> | xp on/off | pace <action> <settle> <fill> <anvil>
.enc pauseplayer on/off | autodc on/off
```

## ElytraPilot (`.fly`)

```
.fly to <x> <z> | heading <yaw>
.fly trip <x> <z> | trip nether <x> <z> | trip off
.fly highway <N/S/E/W/NE/SE/NW/SW> | road <y>
.fly ebounce on/off | maxspeed <speed> | restart
.fly bouncestyle jumptoggle/legacy
.fly swap on/off | resupply on/off | resupplyspares <n>
.fly pitstop at <x> <z> | pitstop logout on/off | pitstop setspawn on/off | pitstop timer <min>/off
.fly goal logout on/off | goal setspawn on/off | goal timer <min>/off
.fly ceiling <y> | floor <y>
.fly hover on/off
```

Run `.fly` alone for every fine-tuning setting.

## AutoCrafter (`.autocraft`)

```
.autocraft on/off | status | list | clear
.autocraft add <item> <count> | del <item>
.autocraft add banner <design> <count> | add shield <design> <count>
.autocraft add potion <effect> [splash|lingering] <count> | potions
.autocraft add firework <design> <count> | add map/book/tipped <count>
.autocraft add dyed <leather_item> <dye+dye> <count> | add pot <back> <left> <right> <front> <count>
.autocraft add trim <armor> <pattern> <material> <count> | add mapzoom | add maplock
.autocraft add repair <item|all>
.autocraft add recolor <color> [count|all]   (6.1)
.autocraft output inventory/chest/shulker | outputpos here | outputpos <x> <y> <z>
.autocraft keep <item> <count> | reserve <slots> | radius <n> | recheck <seconds>
.autocraft plan <item> <count> | recipes <item>
.banner save <name> <design> | copy <name> | list | show <name> | del <name> | patterns
.firework save <name> <design> | list | show <name> | del <name>
```

## Litematica builder (`.litematica`)

```
.litematica list | load <file> | origin <x> <y> <z> | origin here
.litematica start | pause | stop | status | panel
.litematica missing pause/continue | skip <n> | skip all
.litematica scaffold <item> | reach <blocks>
.litematica restock chests/shulkers on/off | restock radius <blocks>
.litematica storage <x1> <y1> <z1> <x2> <y2> <z2> | storage clear | empties <x> <y> <z> | carry <n> | echest on/off
.litematica convert <file> --to=litematic|schem|nbt
.litematica fast on/off | fast burst <n> | settle <ticks>
.litematica elytra on/off | elytra distance <blocks> | elytra rise <blocks> | elytra swapback on/off
.litematica kit on/off | handback on/off | craft on/off | echest shulkers <n> | check
.litematica split <file> [--blocks=<n>] [--terrain] [--exclude=a,b] [--area=x0,z0,x1,z1] [--out=<folder>]
.litematica series <folder> | series status | series materials | series reset | series off
.litematica fleet name <name> | folder <path> | tools
.litematica probe reach <item> | probe rate <ticks> <item> | probe multi <n> <item> | probe status | probe stop
```

## Renamer (`.rename`) — 6.1

In Aquarius Bot Manager: the **🏷 Rename / Bundles** tab ([Rename and Bundles](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki/Rename-and-Bundles)).

```
.rename on/off | add <item|shulkers|all> <name> | del <item|all> | list | clear | status
.rename input here | input <x> <y> <z> | input clear | output here | output <x> <y> <z> | output clear
.rename max <items> | radius <n> | xp on/off | xpreserve <bottles> | reserve <slots> | pace <action> <settle> <fill>
```

## BundleMaker (`.bundlemaker`) — 6.1

In Aquarius Bot Manager: the **🏷 Rename / Bundles** tab ([Rename and Bundles](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki/Rename-and-Bundles)).

```
.bundlemaker on/off | craft on/off | pack on/off | perholder <1-16> | dye <color|off> | dyed on/off | status
.bundlemaker automate on/off | leather/string/dyechest/output here | leather/string/dyechest/output <x> <y> <z>
.bundlemaker trip <stacks> | pace <click> <settle>
```

## HighwayBuilder (`.highway`)

```
.highway start [dir] | pause | resume | stop | status
.highway dir <n/s/e/w/ne/nw/se/sw> | distance <blocks>
.highway width <blocks> | height <blocks> | rails on/off | railclear on/off | floor on/off | block <item>
.highway lava on/off | lavarange <0-4> | echest on/off
.highway restock chests/shulkers on/off | restock radius <blocks>
```

## Sentry & World Saver

```
sentry on/off | status | recent | player <name>
sentry zone add <name> <radius> | zone add <name> <x1> <z1> <x2> <z2> | zone del <name> | zone list
sentry alerts on/off | channel <id> | test
worldsaver on/off | status | save | containers on/off
```

## WhisperControl (`.wc`)

Whisper orders: `protect`, `come`, `goto <x> <y> <z>`, `patrol`, `mine`, `stop`, `help`.

```
.wc on/off
.wc followradius <blocks> | comethreshold <blocks>
.wc killaura on/off | chestplateswap on/off
.wc patrol <x> <y> <z> <range>
.wc mine <x1> <z1> <x2> <z2> <minY> <maxY>
.wc panel
```

## Access Control (`perms`)

```
perms enable on/off | status
perms user add <name> [role] | role <name> <admin/operator/user/guest> | remove <name> | list
perms user grant <name> <permission> | deny <name> <permission>
perms token issue <name> | revoke <name> <number>
perms api on/off
perms migrate [apply]
perms panel
```

## ProxyBridge (`/pb`, in your own game)

```
/pb pull | goto <x> <y> <z> | status
/pb bots add <name> <address> <token> | default <name> | ign <name> <in-game name> | list
/pb admin | reportpos on/off
```

## 6b6t

```
unsupported auth type offline
unsupported auth offlineUsername <name>
unsupported auth crackedLoginPassword <password>      (terminal only)
sixb6ttpa add <name> | del <name> | list
```

## Stash shop

```
database stash setup
.ss region <x> <y> <z> <radius> | scan | dump | seed [file] | status
.of on/off | pause | resume | maxpertrip <n> | partial on/off | status
.order catalog | stock | <kit:amount> … | status <order> | cancel <order>
.order paid <order> | outgoing <x> <y> <z>
```
