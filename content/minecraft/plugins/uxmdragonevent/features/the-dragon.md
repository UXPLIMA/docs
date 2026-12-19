---
title: The dragon
order: 131
description: Name, glow, health that follows the players, the server's health limit, damage, lives, pinata mode and custom models.
icon: flame
---

Everything about the boss is in the `dragon` section of each event file.

## Name and look

```yaml
dragon:
  name: "<gradient:#9BE7FF:#4FC3F7><bold>Drakmor</bold></gradient> <#4C566A>• <#FF6B6B>❤ <white><current_health>"
  name-visible: true
  boss-bar-visible: true
  boss-bar-flags:
    - CREATE_WORLD_FOG
    - PLAY_BOSS_MUSIC
  glow: true
  glow-color: RED
```

| Key | Effect |
|---|---|
| `name` | The dragon's name, shown above it and on its boss bar. Placeholders such as `<current_health>` and `<rebirths>` are filled on every hit |
| `name-visible` | Shows the name above the dragon |
| `boss-bar-visible` | Shows the dragon's own boss bar, with its name and health |
| `boss-bar-flags` | Effects of that bar: `CREATE_WORLD_FOG` (fog), `PLAY_BOSS_MUSIC` (the dragon fight music), `DARKEN_SCREEN` (a dark sky). An empty list turns them all off |
| `glow` | An outline seen through blocks, for everyone online, players who log in later included |
| `glow-color` | `BLACK`, `DARK_BLUE`, `DARK_GREEN`, `DARK_AQUA`, `DARK_RED`, `DARK_PURPLE`, `GOLD`, `GRAY`, `DARK_GRAY`, `BLUE`, `GREEN`, `AQUA`, `RED`, `LIGHT_PURPLE`, `YELLOW`, `WHITE` |

Fog hides the flashes of the End sky. Leave `CREATE_WORLD_FOG` out when you use `end-flash`, see
[Presentation](presentation.md#end-flash). The event's second boss bar is also on that page.

The event dragon carries the tag `uxmdragonevent:uxpdragon` in its data, for other plugins and scripts.

## Health

```yaml
dragon:
  health: 200
  health-modifier:
    add-as-extra: true
    health-per-player: 0.0
```

`health-per-player` gives the dragon more health for every player in the event:

| `add-as-extra` | The dragon's health |
|---|---|
| `true` | `health` + players x `health-per-player` |
| `false` | players x `health-per-player`, at least one player's worth. `health` is not used |

`health-per-player: 0.0` turns it off and the dragon has `health`.

| How it counts | |
|---|---|
| Who counts | Players in the event, not everyone online. Players in spectator mode do not count |
| When | Every second. The dragon's health follows the players as they join, leave, die and come back |
| Fair to the players | The health percentage stays the same when the count changes. A dragon at 40% stays at 40%, so players who join late never undo the damage done |
| At the spawn | The dragon spawns as the event starts, usually before anyone joined, so it starts with `health` and grows as players arrive |

A server with 200 players online and 25 in the event, `health: 200` and `health-per-player: 750`, gets a dragon
with 200 + 750 x 25 = 18950 health.

### The server's health limit

The server caps the health of every creature, often at 1024 or 2048. A dragon asking for more gets the cap, and
the console warns once:

```
Dragon health 18950.0 is above the server's max health limit (1024.0), 1024.0 will be used. For more raise ...
```

The end of the line names the setting to raise on your server:

| Server | Setting |
|---|---|
| Paper 26.4 and newer | `attributes.overrides.minecraft:max_health.max` in `config/paper-global.yml` |
| Older versions | `settings.attribute.maxHealth.max` in `spigot.yml` |

Set it above the highest health you expect, then restart the server.

### Tuning the health

After every life of the dragon the console says how long it lasted and with how many players:

```
[uxmDragonEvent] events/event-hard.yml: life 1 lasted 312 s, at most 24 players
```

If the lives are shorter than you want, raise `health-per-player` by the same share: a life of 150 seconds that
should take 300 needs twice the value. The difficulty events use 450, 750, 900 and 1050.

## Damage to players

```yaml
dragon:
  damage-modifier:
    add-base-to-final-damage: false
    base-damage: 0.0
    multiplier: 1.0
```

Changes the damage of the dragon's own hits, when its body strikes a player in the event:

| `base-damage` | `add-base-to-final-damage` | A hit deals |
|---|---|---|
| `0.0` | any | The normal damage x `multiplier` |
| above `0.0` | `false` | `base-damage` x `multiplier`, whatever the normal damage was |
| above `0.0` | `true` | (normal damage + `base-damage`) x `multiplier` |

`multiplier: 1.0` leaves the damage as it is. `multiplier: 0.0` turns the whole modifier off, `base-damage`
included: use `1.0` when you only want `base-damage`.

The modifier is applied before armor, so armor reduces the result once. It does not change the dragon's breath,
its fireballs, or its [attacks](../attacks/), which have their own `damage`. With `end-rules.disableDamage: true`
players take no damage at all.

## Lives

```yaml
dragon:
  required-kills: 2
```

How many times the dragon must be killed. Every kill but the last brings it back at full health: the players in
the event see the `respawn` title and hear its sound, and the killing blow gets the `each-last-hit` reward. The
last kill ends the event. The lowest value is `1`.

The dragon does not get stronger between lives. The difficulty events give each life its own attacks instead,
see [The difficulty events](../events/difficulty-events.md). Give `event-duration` about as much time for every
added life.

## Who can hurt it

| | |
|---|---|
| Players in the event | Every hit counts for their damage. A killing blow counts only the health that was left |
| Players not in the event | Their hits do nothing, such as staff watching with `/dragon teleport` |
| Attacks and attack creatures | Never hurt the dragon |
| Other causes | `/kill`, explosions and the like still take health. A death that way costs a life and counts for nobody |
| During some attacks | Shadow Swarm can make the dragon unhittable while its minions are out |

The dragon never really dies: the plugin takes over the killing blow. There is no death animation, no exit
portal and no egg. At the end of the event the dragon is removed.

The plugin keeps one dragon in the event world. Any other dragon that appears there is removed. If the event
dragon disappears while players are in the event, a new one is spawned within a second, with full health for
its life. A dragon whose chunk
unloads because nobody is near is kept, not replaced.

## Pinata mode

```yaml
dragon:
  pinata: false
```

With `true` the dragon hovers where it spawned instead of flying its circles. A moving dragon spends most of the
fight out of reach, and a hundred players chasing it is more a queue than a fight. In pinata mode attacks are off
unless the event sets `attacks.disable-in-pinata: false`.

## Custom models

```yaml
dragon:
  custom-model:
    model-plugin: DEFAULT
    model-id: unknown
```

| `model-plugin` | Uses |
|---|---|
| `DEFAULT` | The vanilla dragon |
| `MODEL_ENGINE` | A ModelEngine 4 model. Nexo and Oraxen models go through ModelEngine too |
| `ITEMS_ADDER` | An ItemsAdder 4 custom entity |
| `BETTER_MODEL` | A BetterModel model |

`model-id` is the model's id in that plugin.

The model plugin is read from `default-event.yml` only, when the server starts and on `/dragon reload`, and
every event uses it. The `model-id` is read from each event. So:

- To use a model, set `model-plugin` in `default-event.yml` and give every event a valid `model-id`.
- An event that sets another `model-plugin` than `default-event` still uses `default-event`'s.

If the model plugin is not installed, the console warns and the vanilla dragon is used. With a model the
[Phantom Dragon](../attacks/attack-types.md#phantom-dragon) attack does not run, because the model would stay
visible.

## Custom NBT

```yaml
dragon:
  custom-nbt: ""
```

Extra NBT for the dragon, for tags or attributes other plugins read. Write it without the outer braces: `{` and
`}` at the start and end break it. Needs NBTAPI; without it the console warns once and the NBT is skipped.
