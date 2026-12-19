---
title: Blocks, items and commands
order: 137
description: The block, item and command rules for players in an event, set once in config.yml and per event, and how the two layers combine.
icon: ban
---

Three rules decide what players in an event may place, use and type. Each exists twice: once in `config.yml` for
every event, and once in each event file for that event only.

## The global rules, in config.yml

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

## The event's rules, in the event file

```yaml
block-blacklist:
  include-global: true
  list-type: BLACKLIST
  list: []

item-blacklist:
  include-global: true
  list-type: BLACKLIST
  list: []

command-blocking:
  include-global: true
  disable-all-commands: false
  block-namespaced-commands: false
  list-type: BLACKLIST
  list: []
```

## How the two combine

| `include-global` | A block, item or command is refused when |
|---|---|
| `true` (bundled) | The event's rule refuses it, or the global rule refuses it |
| `false` | The event's rule refuses it. The global rule is not read for this event |

The event's rule can only add to the global one. To allow in one event what the global rule refuses, set
`include-global: false` in that event and copy the global entries you still want into its list.

| `list-type` | The list holds |
|---|---|
| `BLACKLIST` | What is refused. Everything else is allowed |
| `WHITELIST` | What is allowed. Everything else is refused |

A `WHITELIST` with an empty list refuses everything. When you switch an event's rule to `WHITELIST`, fill its list
in the same edit.

## Blocks

`block-blacklist` decides which blocks players in the event may place. It works on top of
`end-rules.disableBlockPlace`: with that rule `true` nothing can be placed anyway.

| Bucket | |
|---|---|
| Water and lava buckets | Count as `WATER` and `LAVA`: list those names to stop the buckets |
| Other buckets | Powder snow, fish and the like are not checked by the list. Only `disableBlockPlace: true` stops them |

Beds and TNT are refused by default because both explode in the End. Refusing what breaks the fight is better
than turning building off entirely: the list stays short, and the parts of the fight that work stay as they are.

## Items

`item-blacklist` decides which items players in the event may use. A listed item cannot be used with a click, and
hitting with it in the main hand does nothing. With `WHITELIST`, add `AIR` to the list, or players cannot hit
with an empty hand. The mace is refused by default because its damage grows with the
distance fallen, and in a dragon fight that distance has no limit.

## Writing material names

| Pattern | Matches |
|---|---|
| `TNT` | Exactly TNT. Capital letters do not matter here |
| `*_BED` | Every name ending in `_BED`: all bed colours |
| `NETHERITE_*` | Every name starting with `NETHERITE_` |

The part next to the `*` is compared exactly, capital letters included: `*_bed` matches nothing. Write names in
capitals, as in the Minecraft material list.

## Commands

```yaml
command-blocking:
  disable-all-commands: true
  block-namespaced-commands: true
  list-type: WHITELIST
  list:
    - "/example"
```

| Key | Effect |
|---|---|
| `disable-all-commands` | `true`: every command is refused, the list is not read |
| `block-namespaced-commands` | `true`: every command typed with a plugin prefix, such as `/essentials:home`, is refused |
| `list-type`, `list` | Which commands are refused (`BLACKLIST`) or the only ones allowed (`WHITELIST`) |

<Callout type="warning" title="By default every command is refused">

The bundled `config.yml` has `disable-all-commands: true`, so players in an event can type no command at all,
except `/dragon`. The whitelist below it is not read. To allow some commands, set `disable-all-commands: false`
and list them under `WHITELIST`.

</Callout>

| Rule | |
|---|---|
| Write entries with the `/` | `"/msg"` is safest: a command the server does not know is only matched with the `/`. Only the command itself, without arguments |
| Aliases count | Listing `/msg` also covers `/tell`, `/w` and `/essentials:msg`, when they are the same command on the server |
| `/dragon` is always allowed | Its aliases too, so players can always `/dragon leave` |
| Who it covers | Players in the event, while it runs. Not staff watching without joining |
| `dragonevent.usecmds` | Skips the command rules |

A refused command gets the `command-blocked` message.

### Examples

Allow chat and a few useful commands in every event:

```yaml
command-blocking:
  disable-all-commands: false
  block-namespaced-commands: true
  list-type: WHITELIST
  list:
    - "/msg"
    - "/r"
    - "/party"
```

Allow everything but the commands that would help in the fight:

```yaml
command-blocking:
  disable-all-commands: false
  block-namespaced-commands: true
  list-type: BLACKLIST
  list:
    - "/fly"
    - "/heal"
    - "/feed"
    - "/god"
    - "/repair"
```

Teleports to another world are refused for players in the event whatever this list says, see
[Leaving](joining.md#leaving).
