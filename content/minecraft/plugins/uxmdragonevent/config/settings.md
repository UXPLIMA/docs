---
title: Settings
order: 171
description: config.yml in full, key by key, with what each setting does and the page that explains it in depth.
icon: sliders-horizontal
---

`config.yml` holds what all events share. Everything about a single event is in its
[event file](../events/event-file.md).

## Top of the file

```yaml
config-version: "3.0.0"
language: en
license-key: ""
```

| Key | What it does |
|---|---|
| `config-version` | Written by the plugin, tells it which keys to add on an update. Leave it alone |
| `language` | The language of every message: `en`, `tr`, `es`, `pt_br`, `de`, `fr`, `ru` or `pl`. Anything else uses `en`. See [Messages](messages.md) |
| `license-key` | The key from your UXPLIMA purchase |

## auto-start

```yaml
auto-start:
  enabled: true
  max-per-month: 100
  timezone: 'GMT+3'
  vanilla-world-warning-minutes: [5, 1]
  schedule:
    - day: EVERYDAY
      time: "20:00"
      event: default-event
```

| Key | What it does |
|---|---|
| `enabled` | `false` turns automatic starts off |
| `max-per-month` | The most automatic starts in one calendar month |
| `timezone` | The timezone of the schedule, such as `Europe/Istanbul` or `GMT+3`. Empty or invalid uses the server's |
| `vanilla-world-warning-minutes` | Minutes before the automatic start of a VANILLA event when players in that End are warned |
| `schedule` | The starts: `day`, `time` and `event` per entry |

See [Scheduling](../features/scheduling.md).

## settings

```yaml
settings:
  remaining-time-format: '<days> days <hours> hours <minutes> minutes <seconds> seconds'
  next-event-time-format: 'dd/MM HH:mm'
  apply-end-rules-to-vanilla-world: true
  same-ip-limit: 0
  save-delay: 10
  join-command:
    enabled: false
    require-permission: true
  end-portals:
    all-end-portals-leads-to-event: false
    include-all-worlds: false
    list-type: WHITELIST
    world-list:
      - "world_the_end"
    portal-behavior-when-event-is-inactive: REGION_CHECK
    accepted-portal-types:
      - END_PORTAL
  end-world-name: 'world_the_end'
  lobby-world-name: world
  worldguard-region-name: dragonportal
```

| Key | What it does | More |
|---|---|---|
| `remaining-time-format` | `%dragonevent_remaining%`, the time to the next automatic start. A unit that is 0 is left out with the text after it | [Scheduling](../features/scheduling.md#telling-players-when) |
| `next-event-time-format` | `%dragonevent_next%` and `%dragonevent_last%`, a Java date pattern | Same |
| `apply-end-rules-to-vanilla-world` | VANILLA events set their game rules and difficulty on the server's End at the start | [Worlds](../features/worlds.md#the-servers-own-end) |
| `same-ip-limit` | Most players from one address in an event at once. `0` is no limit | [Joining](../features/joining.md#same-ip-limit) |
| `save-delay` | Seconds between a change of statistics or spawns and writing it to disk. Changes in that time are written together. `0` writes at once | [Data files](data-files.md) |
| `join-command.enabled` | Turns `/dragon join` on | [Setup](../getting-started/setup.md#the-command) |
| `join-command.require-permission` | `/dragon join` needs `dragonevent.joincommand` | Same |
| `end-portals.*` | End portals as the entrance | [Setup](../getting-started/setup.md#end-portals) |
| `end-world-name` | The server's End that VANILLA events use. It must be a loaded End | [Worlds](../features/worlds.md#the-servers-own-end) |
| `lobby-world-name` | The world holding the WorldGuard region | [Setup](../getting-started/setup.md#a-region-at-spawn-worldguard) |
| `worldguard-region-name` | The region players walk into to join | Same |

## cooldowns

```yaml
cooldowns:
  join: 5
  leave: 5
```

Seconds a player waits between two `/dragon join`, or two `/dragon leave`. `0` turns the cooldown off.
`dragonevent.cooldown.bypass` skips it. See [Commands](../commands.md).

## Global rules

```yaml
block-blacklist:
  list-type: BLACKLIST
  list:
    - "*_BED"
    - "TNT"

item-blacklist:
  list-type: BLACKLIST
  list:
    - "MACE"

command-blocking:
  disable-all-commands: true
  block-namespaced-commands: true
  list-type: WHITELIST
  list:
    - "/example"
```

What players in any event may place, use and type. Each event can add its own rules or drop these. By default
every command but `/dragon` is refused. See [Blocks, items and commands](../features/player-rules.md).

## Debug

```yaml
debug: false
debug-categories:
  - NONE
ignore: []
target-ids: []
```

Debug messages explain what the plugin does and why, step by step. Turn them on when something does not work and
the console says nothing, and off again when you are done: they are many.

| Key | What it does |
|---|---|
| `debug` | Turns debug messages on |
| `debug-categories` | Which parts report. `ALL`, or a list of the ones below. A misspelled name makes `config.yml` unreadable |
| `ignore` | Messages never shown, by their name, such as `ATTACK_STARTED`. A misspelled name makes `config.yml` unreadable |
| `target-ids` | Player UUIDs. When set, only messages about those players are shown, plus the ones about no player |

| Category | Reports |
|---|---|
| `EVENT` | Starts, ends, the dragon, lives |
| `JOIN` | Every check on the way in and why it failed, leaving, coming back |
| `PORTAL` | Portals and the region: why a portal did or did not lead to the event |
| `ATTACK` | Why an attack did or did not run |
| `REWARD` | Each reward given, its commands, placeholders that were not filled, players who were offline |
| `RULES` | Blocks, items and commands refused, and for whom |
| `AUTO_START` | The schedule: what is planned, what started, what was skipped |
| `DISCORD` | The bot: logging in, the channel, each message sent or refused |
| `PERFORMANCE` | The cost of Ground Collapse's crack effects |

The messages go to the console and to players with `dragonevent.seedebugs`.

```yaml
debug: true
debug-categories:
  - JOIN
  - PORTAL
```

Run `/dragon reload` after changing these.
