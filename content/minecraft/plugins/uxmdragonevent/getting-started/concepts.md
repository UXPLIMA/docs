---
title: Concepts
order: 114
description: Events and event files, how an event starts and ends, the dragon's lives, a player's part in the event, damage and statistics.
icon: lightbulb
---

Read this page once before you change anything. The rest of the docs use these words.

## The words

| Word | Means |
|---|---|
| Event | One dragon fight, from its start to its end. One runs at a time |
| Event file | A file in the `events` folder that says everything about one kind of event: its dragon, world, rules, rewards and attacks. The file name is the event's name |
| `default-event` | The event that `/dragon start` runs when you give no name. It has no attacks |
| Difficulty events | `event-easy`, `event-normal`, `event-hard` and `event-hardcore`: ready-made events with attacks |
| Attack | A special move of the dragon, such as a meteor shower. Defined in the `attacks` folder, used by events |
| Event world | The End where the fight happens. The plugin makes it fresh for every event |
| Lobby spawn | Where players go when they leave or the event ends. Set with `/dragon setlobbyspawn` |
| Life | The dragon has to be killed `required-kills` times. Each kill but the last brings it back at full health |
| Player in the event | A player who joined and has not left. Only they can hurt the dragon, get attacked and get rewards |

## One event, many event files

```
plugins/uxmDragonEvent/events/
├── default-event.yml     the classic fight, no attacks
├── event-easy.yml        8 minutes, gentle attacks
├── event-normal.yml      10 minutes, every mechanic once
├── event-hard.yml        14 minutes, attacks that change the arena
└── event-hardcore.yml    15 minutes, the strongest attacks, short breaks
```

Each file is a whole event. Change one and only that event changes. Copy one to make a new event. The
schedule in `config.yml` says which event starts when, and `/dragon start <event>` starts one by hand. See
[Events](../events/).

Some things are shared by every event:

| Shared by all events (in `config.yml` and the data files) | Set per event (in the event file) |
|---|---|
| The schedule, the timezone and the monthly limit | How long it lasts and how many lives the dragon has |
| The lobby spawn and the entrance (region, portals, `/dragon join`) | The dragon: name, health, damage, glow, model |
| The global block, item and command rules | The world: generated, your own map, or the server's End |
| The statistics and the all-time leaderboards | The end rules, and extra block, item and command rules |
| The language and the messages | The entry price and who may join |
| The Discord bot | The rewards, the attacks, titles, sounds and boss bar |

## The life of an event

1. **Start.** The schedule or `/dragon start` asks for an event. The plugin checks that no event runs, that the
   lobby spawn is set and that the event's world can be used.
2. **The world.** Players editing that event's map are taken out of the editor. The event world is made: a
   fresh End, or a fresh copy of your map. This takes a few seconds.
3. **The dragon.** The dragon spawns with the event's settings. The start message, title and sound go to the
   whole server, the event's start commands run and Discord is told.
4. **The fight.** Players join through the entrance for as long as the event runs. Attacks start once
   players are in. Each death of the dragon but the last is a rebirth.
5. **The end.** Players in the event are sent to the lobby spawn and rewarded, the end message goes to
   everyone, the statistics are saved and Discord is told.

## How an event ends

| How | Rewards | Join prices | Statistic for the players in it |
|---|---|---|---|
| The dragon dies for the last time | Given | Kept | A win |
| The time runs out | Only with `rewards.give-on-time-over: true` | Kept | A loss |
| `/dragon stop` | Only with `rewards.give-on-staff-stop: true` | Given back, unless rewards were given | None |
| `/dragon reload` | None | Given back | None |
| The server stops | None | Given back | None |

Every end sends the players in the event to the lobby spawn, and anyone else in the event world too. When the
dragon dies, everyone reads the `end` message. Otherwise the end message shows the damage ranking, followed by
`timed-out` when the time ran out and by `force-stop` in the other three cases. A reload or a server stop
therefore also reads "A staff member ended the Dragon Event"; change `force-stop` if that bothers you. Every message per end is listed on
[Messages](../config/messages.md#the-end-messages).

The time counts from the start of the event, not from the first join. Leave a minute or two of
`event-duration` for players to arrive.

## Lives and rebirths

```yaml
dragon:
  required-kills: 2
```

The dragon has to be killed `required-kills` times. Every kill but the last is a **rebirth**: the dragon gets
its full health back, the players in the event see the `respawn` title and hear its sound, and the player who
landed the killing blow gets the `each-last-hit` reward. The last kill ends the event and gives the killing
blow `final-last-hit`.

The dragon is never really killed: the plugin takes over the killing blow, so there is no death animation,
no egg and no exit portal, and the fight goes on at once.

## A player's part in the event

From the moment a player joins until they leave, the plugin counts the damage they deal to the dragon.

| The player | What happens |
|---|---|
| Runs `/dragon leave` | Leaves, goes to the lobby spawn |
| Quits the server | Leaves. With `auto-join-after-leaving: true` they are put back in when they log in during the same event |
| Dies, with `rejoin-on-respawn: false` | Leaves, and respawns wherever the server sends them |
| Dies, with `rejoin-on-respawn: true` | Stays in the event, respawns at the event spawn |
| Falls into the void | Without `rejoin-on-respawn`: leaves the event and goes to the lobby spawn, without dying. With it: dies and respawns in the event, or with `disableDamage: true` is sent back to the event spawn. A fall caused by an attack sends them back to the event spawn instead |

With `keep-stats-on-leave: true`, a player who comes back to the same event carries on with the damage they
had. Only the players in the event when it ends are ranked, rewarded and given a win or a loss. See
[Joining and leaving](../features/joining.md).

## Damage and the ranking

Every hit a player in the event lands on the dragon adds to their damage. A killing blow counts only the health
the dragon had left, so one huge hit at the end does not inflate anyone's score. Hits by players who are not
in the event, such as staff watching with `/dragon teleport`, do nothing.

At the end, players are ranked by damage. The `places` rewards go to the top of the ranking and
`every-other-player` to the rest. The ranking is by damage, not by kills: the player who lands the lucky last
arrow gets the killing-blow reward, not first place.

The ranking holds every player in the event when it ends, also one who dealt no damage at all. A player who
left, or is offline at the end, is not in it and gets nothing, whatever damage they did.

## Statistics

Five numbers are kept for every player, across every event:

| Statistic | Counts |
|---|---|
| Damage | All damage dealt to event dragons |
| Dragon kills | Killing blows, one for every life, rebirths included. A life lost to `/kill` or a non-player cause counts for nobody |
| Deaths | Deaths while in an event |
| Wins | Events they were in when the dragon died for the last time, whatever their damage |
| Losses | Events they were in when the time ran out |

Players see theirs with `/dragon stats`. The all-time leaderboards rank damage, kills and wins. See
[Statistics and leaderboards](../features/leaderboards.md).

## The worlds

| World | Role |
|---|---|
| The lobby world | Holds the lobby spawn and the entrance. Any world you like |
| The event world | Where the fight happens. Made by the plugin for every event |
| Your own map | An End map in `custom-worlds/`. Every event that uses it fights in a fresh copy |
| The server's End | Only used by events with `custom-world.type: VANILLA`. Kept between events |

See [Worlds and the border](../features/worlds.md).
