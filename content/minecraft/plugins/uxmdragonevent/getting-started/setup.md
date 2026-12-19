---
title: Setting up the event
order: 112
description: The lobby spawn, where players arrive, the three ways players get in, a test run and the schedule.
icon: map-pin
---

An event needs two things from you: a lobby spawn and a way for players to get in. The event world, its spawn
and the dragon's spawn are handled by the plugin, unless you fight in [your own map](custom-world.md).

## 1. The lobby spawn

Stand where players should land when they leave or when the event ends, and run:

```
/dragon setlobbyspawn
```

| Rule | Why |
|---|---|
| Set it before anything else | No event starts without it. Staff are told `spawn-not-set` |
| Not in the event world | It is refused with `invalid-world` |
| Not inside the join region | A player sent back would walk straight into the event again |
| In a world that is always loaded | Players are sent here at every end, and after a crash |

The lobby spawn is shared by every event and saved in `locations.yml`.

## 2. Where players arrive

In the plugin's own event world, players arrive on a 5 by 5 obsidian platform inside the main island, at
x 0, y 50, z -30, and have to dig or build their way out. The dragon appears 25 blocks above the world spawn.

```yaml
settings:
  spawn-type: PLATFORM
```

`spawn-type` is set in each event file:

| Value | Where players arrive |
|---|---|
| `PLATFORM` | On the obsidian platform at 0 50 -30 |
| `SURFACE` | Two blocks east of the world spawn. In the plugin's own world the world spawn is the platform itself, so this lands on the platform too. It only differs for a [VANILLA event](../features/worlds.md#the-servers-own-end), which uses the top of the island |

In your own map you place the player spawns yourself, as many as you like; see
[A custom event world](custom-world.md).

## 3. How players get in

There are three entrances. Pick one or two:

| Entrance | Needs | Players | Good for |
|---|---|---|---|
| A region at spawn | WorldGuard | Walk into an area you built, such as a portal frame | A visible entrance everyone passes |
| End portals | `allow-end: true` in `bukkit.yml` | Jump into an end portal | Survival servers with a stronghold portal or a portal at spawn |
| `/dragon join` | Nothing | Type a command | Servers without a hub, or as a rank perk next to a region |

The region and the end portals do not work together: turning on the portal mode turns off the region. The
command works next to either.

<Callout type="warning" title="A fresh install has no entrance">

The region needs WorldGuard, the portal mode and the command are off by default. On a server without WorldGuard
nobody can join until you turn on the portals or the command. The console says so at startup.

</Callout>

### A region at spawn (WorldGuard)

```yaml
settings:
  lobby-world-name: world
  worldguard-region-name: dragonportal
  end-portals:
    all-end-portals-leads-to-event: false
```

1. Build an entrance in `lobby-world-name`. Anything works: a portal frame, water, a doorway. Only the region
   counts.
2. Make a WorldGuard region around it named `dragonportal`, for example `//wand`, select the area and
   `/rg define dragonportal`.
3. A player who walks into the region joins the event. While no event runs they are told `not-active` and sent
   to the lobby spawn.

A real end portal inside the region never takes players to the server's End: the plugin stops it.

### End portals

```yaml
settings:
  end-portals:
    all-end-portals-leads-to-event: true
    include-all-worlds: false
    list-type: WHITELIST
    world-list:
      - "world"
    portal-behavior-when-event-is-inactive: REGION_CHECK
    accepted-portal-types:
      - END_PORTAL
```

| Key | Effect |
|---|---|
| `all-end-portals-leads-to-event` | `true` turns the portal mode on and the region entrance off |
| `include-all-worlds` | `true`: portals in every world lead to the event, the list is not read |
| `list-type`, `world-list` | Which worlds' portals lead to the event. The list names the world the portal stands in |
| `accepted-portal-types` | `END_PORTAL`, `NETHER_PORTAL`, `END_GATEWAY`. Portals of other types work as usual |
| `portal-behavior-when-event-is-inactive` | What those portals do while no event runs, see below |

The default `world-list` is `world_the_end`, the End itself. A stronghold portal stands in your overworld, so
for it to lead to the event put your overworld's name in the list, as above.

| Behaviour while no event runs | The portal |
|---|---|
| `REGION_CHECK` | Inside the WorldGuard region: sends the player to the lobby spawn. Anywhere else: works as usual |
| `TELEPORT_LOBBY` | Sends the player to the lobby spawn with `not-active` |
| `TELEPORT_BACK` | Sends the player back to where they stood with `not-active` |
| `NOTHING` | Works as usual, to the server's End |

An end portal only fires with `allow-end: true` in `bukkit.yml`, a nether portal only with
`allow-nether: true` in `server.properties`.

### The command

```yaml
settings:
  join-command:
    enabled: true
    require-permission: false
```

`/dragon join` joins the running event from anywhere. With `require-permission: true` it needs
`dragonevent.joincommand`, which makes skipping the walk to spawn a rank perk. See
[Joining and leaving](../features/joining.md).

## 4. A test run

```
/dragon start
```

Starts `default-event` now, whatever the schedule says. You are told `starting`, the event world is made, and a
few seconds later the start message goes to everyone. Then:

1. Walk through your entrance. You pay the entry price (500 by default) and arrive on the platform. Without
   Vault and an economy plugin nobody can pay: set `price-required: false` in the event files first.
2. Look at the dragon's name, the boss bars and the world border.
3. Hit the dragon and check `%dragonevent_top_name_1%` on your scoreboard, if you have one.
4. `/dragon stop`. You are sent to the lobby spawn and your entry price is given back.

Then try an event with attacks:

```
/dragon start event-normal
```

Run each event you plan to schedule once by hand before the schedule runs it unattended.

## 5. The schedule

```yaml
auto-start:
  enabled: true
  timezone: 'Europe/Istanbul'
  schedule:
    - day: EVERYDAY
      time: "20:00"
      event: default-event
    - day: [SATURDAY, SUNDAY]
      time: "16:00"
      event: event-hard
```

Each entry starts its event at that time. Set `timezone` first: it is `GMT+3` until you change it, so a server
in another timezone starts events at the wrong hour. See [Scheduling](../features/scheduling.md).

## Saving

Spawns and statistics are written to disk by themselves, `save-delay` seconds after they change (10 by default),
and when the server stops. There is nothing to save by hand.
