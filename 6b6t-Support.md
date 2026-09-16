# 6b6t support

> 🧪 **New, not yet live-tested.** Everything on this page has been built against protocol facts
> already proven in sibling projects (packet captures, a live client mod) and compiles cleanly, but
> none of it has run against a real 6b6t connection from AquariusProxy itself yet. Treat a first run
> as supervised, the same way any other freshly-added capability on this wiki is flagged.

AquariusProxy was originally built entirely around 2b2t. 6b6t is a different server with different
plumbing — a cracked-friendly login flow, an auth-lobby/limbo relay before the real world, a
`/tpa`-based teleport system, and (for now) no `/home` command at all. This page covers what's been
added specifically for it. Everything here only activates when the destination server address ends
in `6b6t.org` (the same convention `isOn2b2t()` already used for 2b2t-specific behavior) — 2b2t and
any other server see no change.

## Cracked-account login

6b6t accepts cracked (offline-mode) accounts. Point AquariusProxy at one with the existing
`unsupported auth` commands:

```
unsupported auth type offline
unsupported auth offlineUsername <name>
server 6b6t.org
```

The account's identity (UUID) is generated the standard offline-mode way
(`OfflinePlayer:<name>`), stable across reconnects — the same scheme AquariusProxy's own
server side already uses for players connecting to *it*.

6b6t also gates a fresh cracked login behind its own in-game password (separate from any Microsoft
credentials). The auth lobby prompts for it in chat ("please login with the command: /login
&lt;password&gt;"); AquariusProxy detects that prompt and sends `/login <password>` on its own —
set the password once, from the terminal only (never Discord/in-game, and the input is redacted
from Discord command logging the same way `auth password` is for MSA):

```
unsupported auth crackedLoginPassword <password>
```

This only matters for `accountType: offline` — premium/MSA logins are unaffected.

## The login relay (auth lobby → main lobby → real world)

A fresh 6b6t connection doesn't land in the real world immediately. It passes through two
intermediate backend switches first — an **auth lobby** (where the `/login <password>` above gets
sent, then the bot walks itself through the portal it's teleported to), and a **main lobby** — each
one resending a full login packet the same way a Bungee/Velocity server switch does, before the
real survival world. AquariusProxy now tracks this automatically: "online" doesn't fire (and no
other module starts acting) until it's actually confirmed in the real world, not partway through
the relay. Nothing to configure — this runs whenever `isOn6b6t()` is true.

There's also **PicoLimbo**, a backup holding server 6b6t routes fresh connections through when the
real backend is restarting. It's detected from chat rather than the login packet, and the proxy
waits it out for a while before giving up and reconnecting (which just re-triggers the same holding
pattern if the restart is still in progress) — the wait (`limboPatienceSeconds`, default 90) and the
auth-lobby portal-walk duration (`portalWalkTicks`, default 60) both also live under
`client.extra.sixB6TAutoLogin` in `config.json`, no command yet.

## TPA auto-accept

6b6t delivers **every** chat message — including other players' — as a system message, which means
a naive "does this line mention my name" check can be spoofed by anyone typing the right words in
public chat. `SixB6TTpaAutoAccept` only answers requests from names on an explicit whitelist (the
whitelist is the actual trust boundary; the chat-shape parsing underneath is defense in depth, not
the guarantee):

```
sixb6ttpa add <name>
sixb6ttpa del <name>
sixb6ttpa list
```

Whitelisted requests get `/tpy <name>` sent back automatically, paced so multiple simultaneous
requests don't look like chat spam. This is accept-only — there's no `/tpahere` on 6b6t, so the bot
never *initiates* a teleport to someone else.

## Elytra hover flight

A 6b6t-native alternative to [ElytraPilot](ElytraPilot)'s e-bounce (which needs a 2b2t-specific
ViaVersion protocol pin and has no reason to work here). See **[ElytraPilot § Hover flight
(6b6t)](ElytraPilot#hover-flight-6b6t)** for the full writeup — short version: real takeoff, then
direct per-tick position control instead of simulated physics, so it can travel at any speed
including a dead stop (a true hover) at zero firework cost.

```
fly hover on
fly to <x> <z>
```

## Homes — on hold

6b6t removed the `/home` text command in favor of a new in-game GUI as of 2026-09-16. There's
deliberately no Homes module here yet — a text-command wrapper would have nothing to wrap. This may
change if 6b6t brings the command back or the GUI turns out to have its own scriptable control
surface.

## Config quick reference

| Setting | Default | What it does |
| --- | --- | --- |
| `authentication.accountType` | `device_code` | set to `offline` for a cracked 6b6t account |
| `authentication.crackedLoginPassword` | *(empty)* | 6b6t's in-game `/login` password |
| `client.extra.sixB6TAutoLogin.enabled` | `true` | the auth-lobby/limbo relay handling |
| `client.extra.sixB6TAutoLogin.portalWalkTicks` | `60` | ticks spent walking through the auth-lobby portal |
| `client.extra.sixB6TAutoLogin.limboPatienceSeconds` | `90` | how long to wait out PicoLimbo before reconnecting |
| `client.extra.sixB6TTpaAutoAccept.enabled` | `true` | the `/tpa` auto-accept module |
| `client.extra.sixB6TTpaAutoAccept.whitelist` | *(empty)* | names auto-accepted — manage with `sixb6ttpa add/del/list` |
| `client.extra.sixB6TTpaAutoAccept.repeatWindowMs` | `3000` | suppresses double-answering one request's two chat lines |
| `client.extra.sixB6TTpaAutoAccept.sendSpacingMs` | `300` | paces accepts so a burst isn't mistaken for chat spam |
| `client.extra.elytraPilot.hoverFlight` | `false` | the 6b6t hover-flight mode — see [ElytraPilot](ElytraPilot) |
