---
title: Events
order: 120
description: What an event file is, the five bundled events, how a file is read and what to know before you edit one.
icon: calendar-range
---

Every kind of event is one file in `plugins/uxmDragonEvent/events/`. The file holds everything about that event:
its name, how long it lasts, the dragon, the world, the rules, the rewards and the attacks. What you see in a
file is what the event does; files do not borrow from each other.

## The bundled events

| File | Name in game | Length | Attacks | Block-changing attacks |
|---|---|---|---|---|
| `default-event.yml` | Classic Dragon Hunt | 15 minutes | None | |
| `event-easy.yml` | The Trickster Dragon | 8 minutes | Gentle | No |
| `event-normal.yml` | Dragon of Mirrors | 10 minutes | Every mechanic once | Meteor explosions only |
| `event-hard.yml` | The Collapsing End | 14 minutes | Strong | Yes |
| `event-hardcore.yml` | Wrath of the Void | 15 minutes | The strongest, short breaks | Yes |

The difficulty events only run when you schedule or start them. See
[The difficulty events](difficulty-events.md).

## Starting an event

| How | Example |
|---|---|
| By hand | `/dragon start event-hard` |
| On the schedule | An entry with `event: event-hard` in `config.yml`, see [Scheduling](../features/scheduling.md) |
| By hand, without a name | `/dragon start` starts `default-event` |

The event's name is the file name without `.yml`, with the same capital letters. One event runs at a time: a
scheduled start that comes while another event runs is skipped, with a console warning.

## default-event

`default-event` is special in a few ways:

| | |
|---|---|
| It always exists | If its file is missing it is written again with the bundled settings, and if it cannot be read the bundled settings are used |
| `/dragon start` without a name | Starts it |
| Its spawns are the fallback | An event without its own dragon spawn or player spawns uses `default-event`'s |
| Its model plugin is used by every event | `dragon.custom-model.model-plugin` is read from `default-event.yml` only, see [Custom models](../features/the-dragon.md#custom-models) |
| Between events | Placeholders such as `%dragonevent_event%` show `default-event`'s values |

## Before you edit an event file

A file is read on top of the bundled `default-event.yml` that ships inside the plugin jar. Every key you leave
out takes the bundled value, not the value of your own `default-event.yml`. How far that goes depends on the
section:

| Section | A key you leave out inside it |
|---|---|
| Most sections (`settings`, `dragon`, `world-border`, `custom-world`, `boss-bar`, `end-rules`, `end-flash`, `titles`, `sounds`, `command-blocking`) | Takes the bundled value, key by key |
| `rewards` | `used-rewards`, `give-on-time-over` and `give-on-staff-stop` key by key. Each of `static`, `randomized` and `dynamic` is taken whole: yours if you wrote it, the bundled one if not |
| `block-blacklist`, `item-blacklist` | The section is taken whole: what you leave out is `include-global: true`, `list-type: BLACKLIST`, an empty list |
| `attacks` | The section is taken whole. What you leave out inside it has no bundled value: no timeline, no pool, `timeline-gap: 0` |
| Lists (`description`, `commands.start`, `boss-bar.flags`, `list` of a rule) | Your list replaces the bundled list, it is not added to it |

<Callout type="warning" title="Typos are silent">

A key the plugin does not know is ignored without a warning. `event-duraton: 300` leaves the event at the
bundled 900 seconds and nothing tells you why. A value of the wrong kind, such as `spawn-type: PLATFROM`, is
reported in the console and the whole event is skipped. Copy a whole bundled file and change values in it,
rather than writing a short file from scratch.

</Callout>

After an edit, `/dragon reload` reads the files again. A reload ends a running event, so reload between events.

Files are never changed by a plugin update. A bundled event file you delete does not come back, except
`default-event.yml`.

## What is shared and what is per event

| Per event, in the event file | Shared, in `config.yml` and the data files |
|---|---|
| Name, description, length, lives | The schedule and its timezone |
| Entry price, permission, rejoin rules | The lobby spawn and the entrance |
| The dragon, its health and damage | The global block, item and command rules |
| The world and its border | Statistics and all-time leaderboards |
| End rules, extra block, item and command rules | Language and messages, including the start and end messages |
| Rewards | The Discord bot and its three messages |
| Attacks, titles, sounds, boss bar, start and end commands | The world editor's items |
| Its dragon spawn and player spawns (in `locations.yml`) | The dragon's model plugin, from `default-event` |

The start and end messages and the Discord messages are shared: if two events give different prizes, write the
end message so that it fits both, or keep the prize list out of it.

## The pages

| Page | Covers |
|---|---|
| [The event file](event-file.md) | Every section and key of an event file |
| [The difficulty events](difficulty-events.md) | What happens in each bundled difficulty event, and how to tune them |
| [Creating an event](creating-an-event.md) | A new event from start to schedule, step by step |
