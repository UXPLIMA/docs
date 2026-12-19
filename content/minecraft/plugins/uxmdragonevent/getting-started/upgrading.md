---
title: Upgrading to 3.0.0
order: 115
description: What the first start of 3.0.0 moves and rewrites by itself, what you must check and redo, and what behaves differently.
icon: circle-arrow-up
---

3.0.0 changes how the plugin keeps its settings and makes its event world. Your settings, rewards, spawns,
schedule and statistics come along by themselves. Permissions, a few defaults and custom maps need a look from
you.

<Callout type="warning" title="Back up first">

Stop the server and copy the whole server folder, or at least `plugins/uxmDragonEvent/` and your world plugin's
data, before you install 3.0.0. The migration writes its own backups, but only of the files it rewrites.

</Callout>

## Before you update

| Check | |
|---|---|
| Server version | Paper or Folia 1.21.11 or newer |
| Java | 21 or newer, 25 for Minecraft 26.x |
| The jar | One jar for every server now: remove every old `uxmDragonEvent` jar |
| A running event | Let it end. Stopping the server ends it without rewards |

## What the first start does by itself

| Change | Details | Backup |
|---|---|---|
| Event settings move to `events/default-event.yml` | Everything about the event in `config.yml` (settings, dragon, world border, custom world, boss bar, end rules, commands, sounds, titles) and all of `rewards.yml` | `backups/backup-<time>-events/` |
| The schedule is rewritten | `auto-start.days` becomes `auto-start.schedule`: the same times on the same days, all for `default-event` | Same |
| The event time is converted | `settings.dragon-event-time` in minutes becomes `settings.event-duration` in seconds | Same |
| Messages move | The `messages` block of `config.yml` becomes `languages/<your language>/messages.yml` | `backups/backup-<time>-messages/` |
| Placeholders are rewritten | `%dragonevent_name%` becomes `<name>` in the plugin's own files, `%player_name%` becomes `<player>` in event files, `%days%` and the other time units become `<days>` in the time format, `%event%` and `%timestamp%` become `<event>` and `<timestamp>` in `discord.yml`. This runs at every start, so old forms you paste in later are rewritten too | None |
| The End world setting is renamed | `settings.event-world-name` becomes `settings.end-world-name`, but only when an event uses `type: VANILLA`. Otherwise it is removed | None |
| Custom maps move | A custom world folder in `plugins/uxmDragonEvent/` moves into `custom-worlds/` | None |
| The old event world is removed | The world the old version made through Worlds, MyWorlds or the server is unloaded and deleted | None |
| New files are written | The four difficulty events, the attack files, `items.yml` and the other seven languages | |
| Spawns stay | The dragon spawn and player spawn you set with the old commands now belong to `default-event` | |

`rewards.yml` is not read any more after its content was copied. Delete it once you have checked the
`rewards` section of `default-event.yml`.

`default-event.yml` keeps every value you had. Settings that did not exist in 2.6.x take the new defaults, and
`attacks.enabled` is `false`, so your event plays as before.

## What you must do

1. **Permissions.** `dragonevent.admin` is gone. Give staff `dragonevent.*` or the new per-command
   permissions, see [Permissions](../permissions.md#coming-from-26x). Until you do, nobody but operators has
   the admin commands.
2. **The timezone.** Check `auto-start.timezone`. An empty or invalid value means the server's timezone, the
   bundled value is `GMT+3`.
3. **Health per player.** `health-per-player` now counts the players in the event, not everyone online. If you
   used it, raise it: the difficulty events use 450 to 1050 per player. See
   [The dragon](../features/the-dragon.md#health).
4. **The health limit.** Paper 26.4 and newer moved the entity health limit from `spigot.yml` to
   `attributes.overrides.minecraft:max_health.max` in `config/paper-global.yml`. The console tells you which
   one to raise when the dragon's health is capped.
5. **Custom maps on 26.x.** A map saved as a whole world must be replaced by the content of its `DIM1`
   folder. See [the folder layout](custom-world.md#1-the-folder-layout).
6. **Custom spawns.** The old spawn commands are gone. Check your map's spawns with `/dragon editworld
   default-event`; correct them with the editor items.
7. **Command blocking.** The global `command-blocking` in `config.yml` still blocks every command in events
   by default. If you allowed commands before, they are still allowed. See
   [Blocks, items and commands](../features/player-rules.md).
8. **The end message.** The `end` message lists the prizes as plain text. If you changed the rewards, change
   that text in `messages.yml` too.
9. **Scoreboards.** Placeholders in other plugins keep the `%dragonevent_name%` form and work as before.

## Removed

| Removed | Instead |
|---|---|
| `dragonevent.admin` | `dragonevent.*` or `dragonevent.command.<name>` |
| `/dragon setcustomspawn`, `/dragon setdragonspawn` | The items of `/dragon editworld <event>` |
| `/dragon reset` | The world is made again before every event by itself |
| `rewards.yml` | The `rewards` section of each event file |
| `settings.event-world-name` | `settings.end-world-name`, used only by VANILLA events |
| `settings.dragon-event-time` | `settings.event-duration` in the event file, in seconds |
| `auto-start.days` | `auto-start.schedule` |
| Worlds, MyWorlds or Multiverse for the event world | Nothing, the plugin makes its worlds itself |
| WorldGuard and PlaceholderAPI as hard requirements | Both optional |
| The three jars | One jar |

## What behaves differently

| | 2.6.x | 3.0.0 |
|---|---|---|
| Health per player | Everyone online when the dragon spawned | Players in the event, followed every second, keeping the health percentage |
| Dying | Always took the player out | `rejoin-on-respawn: true` keeps them in |
| Rewards | Only when the dragon died | Also on time over or staff stop, when the event file says so |
| Join prices | Kept | Given back when the event is cut short without rewards, or the teleport in fails |
| Damage modifier | Applied after armor | Applied before armor, so armor counts once |
| The dragon at the end | Died | Is removed. Other dragons in the event world are removed too |
| Blacklists | One global list | Global list plus a list per event |
| Command blocking | Exact text | Aliases and `plugin:command` forms of a listed command match it too |
| Cooldowns | None | `/dragon join` and `/dragon leave`, 5 seconds |
| Debug | On or off | Categories, ignored messages and players to follow |
| Data files | Hand edits could be overwritten | Edit, then `/dragon reload` |
