---
title: Data files
order: 173
description: The files the plugin writes for itself, when it writes them, how to edit them safely, and what to back up.
icon: database
---

The plugin writes these files itself. You can edit them, see [Editing by hand](#editing-by-hand).

| File | Holds |
|---|---|
| `locations.yml` | The lobby spawn and every event's dragon spawn and player spawns |
| `autostart_data.yml` | The last automatic start and the number of starts per month |
| `data/stats.yml` | Every player's statistics |
| `data/editor/` | The saved inventories of admins in the world editor |
| `data/license.cache` | The license check's cache. Leave it alone |

## When they are written

A change is written `save-delay` seconds after it happens (10 by default, in `config.yml`). Changes in that time are
written together, so a busy event does not write the file on every hit. `0` writes at once. `/dragon save` asks
for a write of everything, which follows within `save-delay`; `/dragon reload` and the server stop write at once.

## locations.yml

```yaml
lobby-spawn:
  world: world
  x: 0.5
  y: 64.0
  z: 0.5
  yaw: 0.0
  pitch: 0.0
custom-dragon-spawn: "0.5, 90, 0.5, 0, 0"
player-spawns:
  - "0.5, 51, -29.5, 180, 0"
events:
  event-hard:
    custom-dragon-spawn: "10.5, 95, 3.5, 0, 0"
    player-spawns:
      - "4.5, 60, -20.5, 90, 0"
      - "-6.5, 60, -18.5, 270, 0"
```

| Entry | Set by | Belongs to |
|---|---|---|
| `lobby-spawn` | `/dragon setlobbyspawn` | Every event |
| `custom-dragon-spawn`, `player-spawns` at the top | `/dragon editworld default-event` | `default-event`, and every event without spawns of its own |
| `events.<event>.custom-dragon-spawn`, `player-spawns` | `/dragon editworld <event>` | That event |

Event spawns are written as `x, y, z, yaw, pitch`, without a world, because the event world is a new copy every
time. Set them with the editor rather than by hand: a position slightly off puts players inside a block.

## autostart_data.yml

```yaml
last-run: 1766170800000
runs:
  2026-12: 42
```

| Entry | Holds |
|---|---|
| `last-run` | When the last automatic start happened, for `%dragonevent_last%` |
| `runs.<year-month>` | How many automatic starts that month had, for `max-per-month` |

To start the monthly count over, set this month's number to `0` and `/dragon reload`.

## data/stats.yml

```yaml
<uuid>:
  name: PlayerName
  dragon_kill: 3.0
  dragon_damage: 15420.5
  death: 7.0
  win: 2.0
  lose: 1.0
```

The name is kept next to the UUID so the leaderboards can show players who are offline. It is updated when the
player's statistics are saved. See [Leaderboards and statistics](../features/leaderboards.md).

## data/editor/

While an admin is in the world editor, their inventory, game mode and position are kept here, one file per admin.
The file is deleted when they leave the editor, and used to give everything back after a crash. A file that cannot
be read is kept and named to staff with `dragonevent.notify`, so you can restore the items by hand.

## Editing by hand

| Step | |
|---|---|
| 1 | Edit the file while the server runs |
| 2 | Run `/dragon reload`. The plugin reads your edit and goes on from there |

A file you edited but did not reload yet is not lost when the plugin writes: it is kept next to the file as
`<file>.edited-<time>`, and the plugin's version takes its place. Reload after editing to avoid that.

A file with a YAML mistake is not written over: the plugin keeps what it has in memory, warns in the console and
tells staff with `dragonevent.notify` (`data-file-unreadable`). Fix the file and run `/dragon reload`.

## Backups

| Back up | Why |
|---|---|
| `data/stats.yml` | The only copy of every statistic and every all-time leaderboard |
| `locations.yml` | The spawns you set |
| `events/`, `attacks/`, `config.yml`, `discord.yml`, `languages/` | Your settings |
| `custom-worlds/` | Your maps |

Leave out `worlds/`, `lib/` and `backups/`: they are made again or are backups already. Copy with the server
stopped, or run `/dragon reload` between events first so everything is written.

<Callout type="warning" title="Losing stats.yml loses every leaderboard">

The event world is meant to be thrown away and rebuilt. `data/stats.yml` is not: losing it wipes every player's
history and every all-time leaderboard, and nothing can rebuild it.

</Callout>
