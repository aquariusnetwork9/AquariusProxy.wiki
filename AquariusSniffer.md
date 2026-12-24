# AquariusSniffer

A troubleshooting tool that records the network traffic between the bot and the server. Leave it off unless you're tracking down a problem: it fills the log fast.

All commands start with `.aqm sniff`.

> 🖥 **Easier from your browser:** in [Aquarius Bot Manager](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki), open the bot's [Control Surface](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki/Control-Surface) and pick **Packet Sniffer** to turn it on and change its settings with switches and fields.

- `.aqm sniff 5s`: record for 5 seconds (or 1s, 3s, 10s), print it and stop. The quickest way to grab a trace.
- `.aqm sniff on` / `off`, then `.aqm sniff dump` to print what was recorded and `.aqm sniff clear` to empty it.
- `.aqm sniff template <name>`: record only one kind of traffic: `movement`, `combat`, `inventory`, `blocks`, `chunks`, `chat`, `entities` or `keepalive`. `template off` records everything.
- `.aqm sniff filter <text>`: only packets whose name contains that text.
- `.aqm sniff dir in` / `out` / `both`: from the server, to the server, or both.
- `.aqm sniff body on`: show every detail of each packet, not just its name.
