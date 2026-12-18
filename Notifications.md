# Notifications

The bot can send alerts to your phone through [ntfy](https://ntfy.sh): free, no account needed. This works alongside Discord, not instead of it.

It can tell you when:

- a player comes into view, leaves or logs out nearby;
- the bot connects, disconnects or fails to log in;
- and, if you turn them on: combat and safety, queue, proxy security and access, account login and maintenance alerts.

## Set it up

1. Install the **ntfy** app and subscribe to a topic name only you know (make it random).
2. Turn it on in the bot's settings under **notifications → ntfy**: set **enabled** and your **topic**. Each kind of alert can be switched on or off and given a priority.

There's no command for this yet. The easiest way is the bot's **Config** tab in [Aquarius Bot Manager](https://github.com/aquariusnetwork9/Aquarius-Bot-Manager/wiki/Notifications), under Notifications. Otherwise edit `config.json`. Changes apply without a restart.
