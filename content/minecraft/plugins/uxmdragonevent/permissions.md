---
title: Permissions
order: 185
description: All nineteen permissions, what each one really allows, which are safe to give away, and how they replace dragonevent.admin.
icon: shield-check
---

Every permission is given to operators by default and to nobody else. `dragonevent.*` gives all of them.

## Admin commands

One permission per admin command, so a helper can start and stop events without being able to reload or
edit worlds.

| Permission | Allows |
|---|---|
| `dragonevent.command.start` | `/dragon start` |
| `dragonevent.command.stop` | `/dragon stop` |
| `dragonevent.command.attack` | `/dragon attack` |
| `dragonevent.command.reload` | `/dragon reload` and `/dragon reload bot` |
| `dragonevent.command.save` | `/dragon save` |
| `dragonevent.command.refresh` | `/dragon refresh` |
| `dragonevent.command.setlobbyspawn` | `/dragon setlobbyspawn` |
| `dragonevent.command.teleport` | `/dragon teleport`, and entering the event world without joining |
| `dragonevent.command.editworld` | `/dragon editworld` in creative mode, and entering the editor's world copies and the event world |
| `dragonevent.command.spawndebug` | `/dragon spawndebug` |

Holding any one of them also:

- shows the admin part of `/dragon help`;
- lets the attacks target you while you fly, so you can test them. Other flying players are never targeted.

## Player permissions

| Permission | Allows | Matters only when |
|---|---|---|
| `dragonevent.joinevent` | Joining the event at all | The event file has `settings.permission-required: true` |
| `dragonevent.joincommand` | `/dragon join` | `config.yml` has `join-command.enabled: true` and `require-permission: true` |
| `dragonevent.fly` | `/dragon fly`, and flight on arrival with `auto-flight: true` | Always |
| `dragonevent.fly.bypass` | Keeping your own flight when you join or leave the event | Always |
| `dragonevent.cooldown.bypass` | `/dragon join` and `/dragon leave` without the cooldowns | `cooldowns` in `config.yml` are above `0` |
| `dragonevent.usecmds` | Every command during an event, whatever `command-blocking` says | A command rule blocks something |
| `dragonevent.teleport.bypass` | Teleporting into the event world without joining | Always |

`permission-required` is set per event, so one event can be for a rank and the others for everyone.

## Staff notices

| Permission | Receives |
|---|---|
| `dragonevent.notify` | Update notices, and the admin notices: an event that could not start, a missing lobby or dragon spawn, an old world that blocks the start, a map closed at the top, a data file that cannot be read, and an editor inventory that could not be given back |
| `dragonevent.seedebugs` | The debug messages turned on in `config.yml` (`debug`, `debug-categories`) |

Give `dragonevent.notify` to whoever looks after the event. Most problems that stop an event are told to these
players as well as to the console.

## What players need

Nothing. The entrance, `/dragon leave` and `/dragon stats` need no permission, and joining is open unless an
event sets `permission-required: true`.

## Permissions to think about

**`dragonevent.fly`.** In a dragon fight flight is a real advantage, not a cosmetic one: a flying player
reaches the dragon whenever they like and never falls. Giving it as a rank perk gives that rank the top of the
damage ranking. See [flight](features/joining.md#flight).

**`dragonevent.usecmds`.** Lets a player in the event use `/home`, `/tpa`, a shop or anything else that
`command-blocking` is there to stop. Only staff who moderate from inside the event need it.

**`dragonevent.teleport.bypass` and `dragonevent.command.teleport`.** Both let a player into the event world
without joining, to watch. They cannot hurt the dragon, they are not ranked, and attacks never aim at them.
Neither lets a player who is in the event teleport out: everyone leaves with `/dragon leave`.

**`dragonevent.command.editworld`.** Puts the player in creative mode inside a copy of the event's map, and
for a VANILLA event inside your real End. Their own inventory is saved and given back, and nothing they take in
creative can leave the editor, but give it only to builders you trust with the map.

## Ready-made groups

A helper who runs events:

```
dragonevent.command.start
dragonevent.command.stop
dragonevent.command.teleport
dragonevent.notify
```

An administrator:

```
dragonevent.*
```

A builder who maintains the event maps:

```
dragonevent.command.editworld
dragonevent.command.reload
```

A donor rank:

```
dragonevent.joincommand
dragonevent.cooldown.bypass
```

Skipping the walk to the entrance is a fair perk. `dragonevent.fly` is not.

## Coming from 2.6.x

`dragonevent.admin` no longer exists. Groups that had it lose every admin command until you give them the new
permissions.

| 2.6.x | 3.0.0 |
|---|---|
| `dragonevent.admin` | `dragonevent.*`, or the `dragonevent.command.` permissions you want |
| `dragonevent.joinevent`, `joincommand`, `usecmds`, `fly`, `fly.bypass`, `teleport.bypass` | Unchanged |
| | New: `dragonevent.cooldown.bypass`, `dragonevent.notify`, `dragonevent.seedebugs` |
