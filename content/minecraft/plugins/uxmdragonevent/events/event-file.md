---
title: The event file
order: 121
description: Every section and key of an event file in the order of the file, with the bundled value and a link to the page that explains it.
icon: file-cog
---

This page lists every key of an event file, in the order of `default-event.yml`. The value shown is the one in
the bundled `default-event.yml`, which is also what an event gets when you leave the key out (see
[Before you edit an event file](index.md#before-you-edit-an-event-file)). Each section links to the page that
explains it in depth.

Texts are MiniMessage, such as `<gold>`, `<bold>` or `<#81e0f7>`. The plugin's own placeholders are written
`<name>`, PlaceholderAPI's `%name%`. See [Placeholders](../placeholders.md).

## display-name and description

```yaml
display-name: '<#81e0f7>Classic Dragon Hunt'
description:
  - '<#E5E9F0>The classic Dragon Event: no special attacks,'
  - '<#E5E9F0>just you, your friends and the Ender Dragon.'
```

| Key | What it does |
|---|---|
| `display-name` | The event's name in the start message, in `%dragonevent_event%`, `%dragonevent_next_event%` and in the Discord countdown. Without it, the file name is used |
| `description` | One line or a list of lines. Shown in the start message and by `%dragonevent_description%` and `%dragonevent_status%`. Write what kind of fight it is, how long and what to bring |

## settings

```yaml
settings:
  event-duration: 900
  permission-required: false
  price-required: true
  event-price: 500
  price-required-for-every-join: true
  keep-stats-on-leave: true
  auto-join-after-leaving: true
  rejoin-on-respawn: false
  keep-stats-on-respawn: true
  delete-end-crystals: true
  spawn-type: PLATFORM
  auto-flight: false
  world-difficulty: EASY
```

| Key | Value | What it does | More |
|---|---|---|---|
| `event-duration` | `900` | Seconds the event lasts, counted from its start. When it runs out the event ends as time over | [Concepts](../getting-started/concepts.md#how-an-event-ends) |
| `permission-required` | `false` | `true`: only players with `dragonevent.joinevent` can join | [Joining](../features/joining.md#who-may-join) |
| `price-required` | `true` | `true`: joining costs `event-price` through Vault | [Joining](../features/joining.md#the-entry-price) |
| `event-price` | `500` | The price, a whole number | |
| `price-required-for-every-join` | `true` | `true`: a player pays again every time they come back. `false`: only the first join of an event costs | |
| `keep-stats-on-leave` | `true` | A player who leaves and comes back to the same event keeps the damage they had | [Coming back](../features/joining.md#coming-back) |
| `auto-join-after-leaving` | `true` | A player who quit the server is put back into the event when they log in during it | |
| `rejoin-on-respawn` | `false` | `true`: a player who dies stays in the event and respawns at the event spawn. `false`: dying takes them out | [Death](../features/joining.md#death-and-the-void) |
| `keep-stats-on-respawn` | `true` | With `rejoin-on-respawn`, a player who died keeps their damage. `false` starts them from zero | |
| `delete-end-crystals` | `true` | Removes the healing crystals on the pillars two seconds after each player arrives | [Worlds](../features/worlds.md#end-crystals) |
| `spawn-type` | `PLATFORM` | `PLATFORM` or `SURFACE`, where players arrive when the event has no player spawns of its own | [Setup](../getting-started/setup.md#2-where-players-arrive) |
| `auto-flight` | `false` | `true`: players with `dragonevent.fly` can fly as soon as they arrive | [Flight](../features/joining.md#flight) |
| `world-difficulty` | `EASY` | `PEACEFUL`, `EASY`, `NORMAL` or `HARD` for the event world. It scales the damage of mobs and attacks | [Worlds](../features/worlds.md#difficulty) |

## dragon

```yaml
dragon:
  name: "<gradient:#9BE7FF:#4FC3F7><bold>Drakmor</bold></gradient> <#4C566A>• <#FF6B6B>❤ <white><current_health>"
  name-visible: true
  boss-bar-visible: true
  boss-bar-flags:
    - CREATE_WORLD_FOG
    - PLAY_BOSS_MUSIC
  pinata: false
  required-kills: 2
  glow: true
  glow-color: RED
  health: 200
  health-modifier:
    add-as-extra: true
    health-per-player: 0.0
  damage-modifier:
    add-base-to-final-damage: false
    base-damage: 0.0
    multiplier: 1.0
  custom-model:
    model-plugin: DEFAULT
    model-id: unknown
  custom-nbt: ""
```

| Key | Value | What it does |
|---|---|---|
| `name` | Drakmor and its health | The dragon's name, shown above it and in its boss bar. Updated on every hit |
| `name-visible` | `true` | Shows the name above the dragon |
| `boss-bar-visible` | `true` | Shows the dragon's own boss bar |
| `boss-bar-flags` | Fog and boss music | Effects of the dragon's boss bar: `CREATE_WORLD_FOG`, `PLAY_BOSS_MUSIC`, `DARKEN_SCREEN` |
| `pinata` | `false` | `true`: the dragon hovers where it spawned instead of flying |
| `required-kills` | `2` | How many times the dragon must be killed. At least `1` |
| `glow` | `true` | An outline seen through blocks |
| `glow-color` | `RED` | One of the 16 chat colours, such as `GOLD` or `LIGHT_PURPLE` |
| `health` | `200` | The dragon's health |
| `health-modifier.add-as-extra` | `true` | `true`: health plus the per-player part. `false`: only the per-player part |
| `health-modifier.health-per-player` | `0.0` | Health for each player in the event. `0.0` turns it off |
| `damage-modifier.add-base-to-final-damage` | `false` | How `base-damage` is used |
| `damage-modifier.base-damage` | `0.0` | A fixed damage for the dragon's hits. `0.0` keeps the normal damage |
| `damage-modifier.multiplier` | `1.0` | Multiplies the dragon's hits. `1.0` and `0.0` leave them as they are |
| `custom-model.model-plugin` | `DEFAULT` | `DEFAULT`, `MODEL_ENGINE`, `ITEMS_ADDER` or `BETTER_MODEL` |
| `custom-model.model-id` | `unknown` | The model's id in that plugin |
| `custom-nbt` | empty | Extra NBT, without the outer braces. Needs NBTAPI |

Everything in depth: [The dragon](../features/the-dragon.md).

## world-border

```yaml
world-border:
  enabled: true
  size: 1000
  center-x: 0
  center-z: -30
```

| Key | Value | What it does |
|---|---|---|
| `enabled` | `true` | Sets a world border in the event world. Never in the server's own End |
| `size` | `1000` | The full width in blocks |
| `center-x`, `center-z` | `0`, `-30` | The centre |

See [The world border](../features/worlds.md#the-world-border).

## custom-world

```yaml
custom-world:
  enabled: false
  type: CUSTOM
  folder-name: ""
```

| Key | Value | What it does |
|---|---|---|
| `enabled` | `false` | `false`: a freshly generated End. `true`: one of the two types below |
| `type` | `CUSTOM` | `CUSTOM`: a copy of your map in `custom-worlds/`. `VANILLA`: the server's own End, `settings.end-world-name` in `config.yml` |
| `folder-name` | empty | For `CUSTOM`, the folder's name in `custom-worlds/` |

An event with `enabled: true` needs a dragon spawn, set with `/dragon editworld <event>`. See
[Worlds and the border](../features/worlds.md) and [A custom event world](../getting-started/custom-world.md).

## boss-bar

```yaml
boss-bar:
  enabled: true
  name: "<#D9505C><rebirth_hearts> <bold>Rebirths <rebirths></bold> <#4C566A>│ <#DDAA55>⌛ <bold><remaining_game></bold> <#4C566A>│ <#5CC7AC>☻ <bold><players></bold>"
  match-progress-to-dragon-health: true
  color: BLUE
  style: PROGRESS
  flags:
    - CREATE_WORLD_FOG
```

The event's own boss bar, for players in the event, next to the dragon's bar.

| Key | Value | What it does |
|---|---|---|
| `enabled` | `true` | Shows the bar |
| `name` | Hearts, time, players | The bar's text |
| `match-progress-to-dragon-health` | `true` | The bar follows the dragon's health. `false` keeps it full |
| `color` | `BLUE` | `PINK`, `BLUE`, `RED`, `GREEN`, `YELLOW`, `PURPLE`, `WHITE` |
| `style` | `PROGRESS` | `PROGRESS`, `NOTCHED_6`, `NOTCHED_10`, `NOTCHED_12`, `NOTCHED_20` |
| `flags` | Fog | `CREATE_WORLD_FOG`, `PLAY_BOSS_MUSIC`, `DARKEN_SCREEN` |

See [Presentation](../features/presentation.md#the-event-boss-bar).

## end-rules

```yaml
end-rules:
  disablePvP: true
  disableDamage: false
  disableCrystalDamage: true
  keepInventory: true
  announceAdvancements: false
  showDeathMessages: false
  immediateRespawn: true
  generateStructures: false
  disableDragonEgg: true
  disablePickups: false
  disableBlockBreak: false
  disableItemDrop: false
  disableBrokenBlockDrops: false
  disableBlockPlace: false
  disableBreathPickup: false
  disablePotions: false
  disableElytra: false
  disableDragonDestroy: false
  disableCrystalDestroy: false
  disableEndermanGrief: false
```

What the fight in the event world allows. Every rule is explained in [End rules](../features/end-rules.md).

## end-flash

```yaml
end-flash:
  mode: VANILLA
  interval: 60
  force-disable-all-fog: false
```

| Key | Value | What it does |
|---|---|---|
| `mode` | `VANILLA` | `VANILLA`, `INTERVAL`, `ALWAYS` or `OFF`: the flashes of light in the End sky. Minecraft 26.1 and newer |
| `interval` | `60` | Seconds between flashes in `INTERVAL` mode |
| `force-disable-all-fog` | `false` | `true`: in `INTERVAL` and `ALWAYS` mode the boss bars make no fog, which would hide the flashes |

See [Presentation](../features/presentation.md#end-flash).

## block-blacklist, item-blacklist, command-blocking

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

Rules for this event's players, on top of the same rules in `config.yml`. `include-global: false` drops the
`config.yml` rules for this event. See [Blocks, items and commands](../features/player-rules.md).

## commands

```yaml
commands:
  start:
    - ""
  end:
    - ""
```

Console commands, without `/`, run when this event starts and when it ends, at every end. Placeholders work.
See [Presentation](../features/presentation.md#start-and-end-commands).

## sounds and titles

```yaml
sounds:
  start:
    enable: true
    sound: 'ENTITY_LIGHTNING_BOLT_THUNDER'
    volume: 1.0
    pitch: 1.0
  end: ...
  respawn: ...

titles:
  start:
    enable: true
    title: '<gradient:#FFB547:#FF5E3A><bold>Dragon Event'
    subtitle: '<#5CFFD6>Starting...'
    fade-in: 1
    stay: 3
    fade-out: 1
    actionbar: ""
  end: ...
  respawn: ...
```

`start` and `end` go to everyone online, `respawn` to the players in the event when the dragon is reborn. Title
times are seconds. See [Presentation](../features/presentation.md).

## rewards

```yaml
rewards:
  used-rewards: STATIC
  give-on-time-over: false
  give-on-staff-stop: false
  static: ...
  randomized: ...
  dynamic: ...
```

| Key | Value | What it does |
|---|---|---|
| `used-rewards` | `STATIC` | Which of the three sections is used: `STATIC`, `RANDOMIZED` or `DYNAMIC` |
| `give-on-time-over` | `false` | `true`: the ranking is rewarded also when the time runs out |
| `give-on-staff-stop` | `false` | `true`: the ranking is rewarded also when staff stop the event |
| `static`, `randomized`, `dynamic` | Examples | The rewards in each style |

See [Rewards](../features/rewards.md).

## attacks

```yaml
attacks:
  enabled: false
  block-protection-radius: 12
  void-rescue:
    enabled: true
    window: 10
  particle-density: 1.0
  particle-reduction-threshold: 20
  particles-per-player: 60
  crack-reduction-threshold: 50
  disable-in-pinata: true
  timeline-gap: 5
  timeline: ...
  pool: ...
```

| Key | Value | What it does |
|---|---|---|
| `enabled` | `false` | Turns this event's attacks on |
| `block-protection-radius` | `12` | Blocks around every player spawn and the dragon spawn that attacks never change |
| `void-rescue.enabled` | `true` | A player an attack knocks into the void is sent back to the event spawn |
| `void-rescue.window` | `10` | Seconds after an attack's hit in which a void fall counts as caused by it |
| `particle-density` | `1.0` | Multiplies every attack's particles |
| `particle-reduction-threshold` | `20` | Above this many targets, each effect draws fewer particles. `0` turns it off |
| `particles-per-player` | `60` | Most attack particles one player receives in a tick. `0` means no limit |
| `crack-reduction-threshold` | `50` | Above this many targets, Ground Collapse shows fewer cracks each. `0` turns it off |
| `disable-in-pinata` | `true` | No attacks while the dragon is a pinata |
| `timeline-gap` | `5` | Seconds after an attack before the next timeline step |
| `timeline` | Four steps | The big moments, tied to health, lives and time left |
| `pool` | Four entries | The random attacks between the big moments |

`default-event` keeps its timeline and pool as an example but has `enabled: false`. When you turn attacks on in
your own event, write the whole `attacks` section: what you leave out inside it has no default. See
[Timeline and pool](../attacks/timeline-and-pool.md) and [Safety and performance](../attacks/safety-and-performance.md).
