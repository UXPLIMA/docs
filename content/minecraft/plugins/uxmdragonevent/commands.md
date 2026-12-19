---
title: Commands
order: 160
description: Every player and admin command, what each one checks first, and the commands that were removed in 3.0.0.
icon: terminal
---

The plugin has one command, `/dragon`, with eight names. They all work the same way:

`/dragon`, `/dragonevent`, `/dragon-event`, `/dragonadmin`, `/uxmdragon`, `/uxmdragonevent`, `/udragon`, `/uxdragon`

Tab completion only lists the subcommands you have the permission for. It also completes event names after
`start` and `editworld`, attack names after `attack`, and players in the event after an attack name.

## Player commands

| Command | What it does | Permission |
|---|---|---|
| `/dragon` or `/dragon help` | Shows the help. Players with any admin permission also see the admin part | None |
| `/dragon join` | Joins the running event | None, or `dragonevent.joincommand` (see below) |
| `/dragon leave` | Leaves the event and goes to the lobby spawn | None |
| `/dragon stats` | Shows your own all-time statistics | None |
| `/dragon fly` | Turns flight on or off while you are in the event | `dragonevent.fly` |

`/dragon` followed by a word it does not know answers `wrong-command`.

### /dragon join

| Check | Answer when it fails |
|---|---|
| `settings.join-command.enabled` is `true` | `join-via-portal` |
| With `require-permission: true`, the player has `dragonevent.joincommand` | `join-command-no-perm` |
| The join cooldown has passed | `on-cooldown` |
| Then every join check of the event | See [Joining and leaving](features/joining.md#the-checks-on-the-way-in) |

### /dragon leave

Works at any time during an event. It has its own cooldown (`cooldowns.leave`). A player who is not in the
event is told `not-playing`, and `not-active` when no event runs.

### /dragon fly

Only works while an event runs, for a player in that event who stands in the event world. Each use turns
flight on if it is off, and off if it is on. See [flight](features/joining.md#flight).

### Cooldowns

```yaml
cooldowns:
  join: 5
  leave: 5
```

Seconds between two uses of `/dragon join` and of `/dragon leave` by the same player. `0` turns a cooldown
off. `dragonevent.cooldown.bypass` skips both. The cooldowns keep a player from spamming the event's join
and leave messages, and from using join and leave to get out of a bad spot.

Every use starts the cooldown, also one that failed: a player who types `/dragon join` while no event runs
waits the cooldown before they can try again.

## Admin commands

| Command | What it does | Permission |
|---|---|---|
| `/dragon start [event]` | Starts an event now | `dragonevent.command.start` |
| `/dragon stop` | Ends the running event | `dragonevent.command.stop` |
| `/dragon attack <attack> [player] [seconds]` | Starts a dragon attack now | `dragonevent.command.attack` |
| `/dragon attack list` | Lists every attack and the running event | `dragonevent.command.attack` |
| `/dragon editworld <event>` | Opens the world editor for that event's world | `dragonevent.command.editworld` |
| `/dragon setlobbyspawn` | Sets the lobby spawn where you stand | `dragonevent.command.setlobbyspawn` |
| `/dragon teleport` | Takes you to the event spawn without joining | `dragonevent.command.teleport` |
| `/dragon reload` | Reads every file again | `dragonevent.command.reload` |
| `/dragon reload bot` | The same, and reconnects the Discord bot | `dragonevent.command.reload` |
| `/dragon save` | Asks for the spawns and the statistics to be written to disk | `dragonevent.command.save` |
| `/dragon refresh` | Builds the all-time leaderboards again | `dragonevent.command.refresh` |
| `/dragon spawndebug` | Shows the spawn point of the world you stand in | `dragonevent.command.spawndebug` |

`dragonevent.*` gives all of them. See [Permissions](permissions.md).

### /dragon start

```
/dragon start
/dragon start event-hard
```

Without a name it starts `default-event`. The name is a file name in the `events` folder without `.yml`.

| Check | Answer when it fails |
|---|---|
| No event is running | `already-active` |
| No event is starting | `already-starting` |
| The event exists | `unknown-event` |

Then the event itself is checked:

| Check | Message to staff with `dragonevent.notify` |
|---|---|
| The lobby spawn is set | `spawn-not-set` |
| A VANILLA event's End is loaded and is an End | `start-failed`, the console says why |
| The world of the old version was removed | `old-world-not-removed` |
| An event with `custom-world.enabled: true` has a dragon spawn | `dragon-spawn-not-set` |

These go only to online players with `dragonevent.notify`: without it, or from the console, you get no reply at
all, and the reason is in the console log.

When every check passes you are told `starting`, the event world is prepared, and the event begins a few
seconds later. Everyone on the server reads `force-start`, a line saying staff started the event, before the
normal start message. A world that cannot be made or copied stops the start later, with `start-failed` and a
console line.
See [Troubleshooting](troubleshooting.md#an-event-does-not-start).

A start by command works whether the schedule is on or off, and does not count toward
`auto-start.max-per-month`.

### /dragon stop

Ends the running event at once. What happens next depends on the event file:

| `rewards.give-on-staff-stop` | Rewards | Join prices | Wins and losses |
|---|---|---|---|
| `false` (default) | None | Given back to everyone who paid | Not counted |
| `true` | Given by the damage ranking | Kept | Not counted |

Everyone is told the leaderboard and `force-stop`. See [How an event ends](getting-started/concepts.md#how-an-event-ends).

### /dragon attack

```
/dragon attack list
/dragon attack void-beam-normal
/dragon attack meteor-shower-hard Steve
/dragon attack shadow-swarm-easy Steve 30
/dragon attack darkness-veil-normal 20
```

Starts an attack from the `attacks` folder right now, in the running event. It is the way to try an attack
before you put it in an event.

| Argument | Meaning |
|---|---|
| `<attack>` | The attack's name, such as `void-beam-normal`. `list` shows them all |
| `[player]` | Aims the attack at this one player instead of its own targets. They must be in the event |
| `[seconds]` | Runs the attack for this long instead of its own `duration`. Decimals work |

A single number after the attack is read as seconds, unless an online player has that number as their name.

The attack runs even when the event's timeline and pool would not pick it now, and Wing Shockwave runs even
when the dragon flies high. A running attack is cancelled first. It still refuses to run when:

| Reason | Answer |
|---|---|
| No event runs | `not-active` |
| The name is not in the `attacks` folder | `attack-unknown` |
| The event has `attacks.enabled: false` (as `default-event` does) | `attack-not-allowed` |
| The dragon is a pinata and the event has `attacks.disable-in-pinata: true` | `attack-not-allowed` |
| The attack changes blocks and the event uses the server's own End (`type: VANILLA`) | `attack-not-allowed` |
| The player is not in the event | `attack-target-not-playing` |
| The dragon is not there, or nobody in the event can be targeted | `attack-not-started` |
| The duration you gave is not a number of seconds | `attack-invalid-duration` |

To try every attack, start one of the [difficulty events](events/difficulty-events.md): they have
attacks turned on. When a forced attack ends, the event's own attacks wait for the
[timeline gap and the pool cooldown](attacks/timeline-and-pool.md#how-the-two-work-together) as after any
other attack.

### /dragon editworld

```
/dragon editworld event-hard
```

Opens the world of an event that uses a custom world, in creative mode, with items to set the dragon spawn
and the player spawns and to save the map. Your inventory is kept and given back when you leave. See
[The world editor](features/world-editor.md).

### /dragon setlobbyspawn

Sets the lobby spawn to where you stand, facing included. It cannot be in the event world (`invalid-world`).
Players are sent there when they leave, when the event ends and when they are refused at a portal. No event
starts without it.

### /dragon teleport

Takes you to the event spawn while an event runs, without joining it. You are not on the leaderboard, your
hits on the dragon do nothing, attacks never target you, and you can teleport out freely. When the event
ends you are sent to the lobby spawn with everyone else.

### /dragon reload

Reads `config.yml`, `discord.yml`, `items.yml`, the messages, every event file and every attack file again.

<Callout type="warning" title="Reloading ends a running event">

A reload ends the running event first, without rewards: it is counted like a staff stop with
`give-on-staff-stop: false`, and join prices are given back. It also closes every open world editor. Reload
between events. While an event is starting, the reload is refused with `reload-while-starting`.

</Callout>

A file with a mistake in it is not loaded: the console says which file and where, the old settings of that
file stay in use, and you are told `reload-failed`. An event file or attack entry with a mistake is skipped on
its own, with a console line, and the others load.

`/dragon reload` reads `discord.yml` again but does not reconnect the Discord bot. After changing the token or
`enabled`, use `/dragon reload bot`.

### /dragon save and /dragon refresh

The plugin writes spawns and statistics by itself, `save-delay` seconds after they change (10 by default),
and when the server stops. `/dragon save` asks for a write of everything; it reaches the disk within
`save-delay` seconds. `/dragon reload` writes at once. Before you copy the folder for a backup, run
`/dragon save` and wait a few seconds, or copy with the server stopped.

The all-time leaderboards are rebuilt when the server starts, after every event and on reload.
`/dragon refresh` rebuilds them now.

### /dragon spawndebug

Prints the spawn point of the world you are standing in, as `world, x, y, z, yaw, pitch`. Useful to see
where `spawn-type: SURFACE` will put players.

## Removed in 3.0.0

| Old command | Use instead |
|---|---|
| `/dragon setcustomspawn` | The player spawn item of `/dragon editworld <event>` |
| `/dragon setdragonspawn` | The dragon spawn item of `/dragon editworld <event>` |
| `/dragon reset` | Nothing: the event world is made again before every event by itself |

Spawns set with the old commands were kept: they now belong to `default-event`. See
[Upgrading to 3.0.0](getting-started/upgrading.md).
