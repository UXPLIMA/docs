---
title: Attack files
order: 151
description: The attacks folder, the keys every attack version has, target rules, damage and difficulty, reactions, and how to make your own version.
icon: file-code
---

Every `.yml` file in `plugins/uxmDragonEvent/attacks/` is read. The bundled files hold one type each, with a
version for every difficulty that uses it:

```yaml
void-beam-hard:
  type: VOID_BEAM
  speed: 0.8
  name: Void Beam
  display-name: '<#B266FF>Void Beam'
  can-kill: false
  target: ALL
  damage: 4.0
  telegraph: 2
  duration: 2
  width: 1.5
  follow-targets: true
  follow-speed: 5
  message:
    - '<#D7B8FF><italic>"Stand still... and burn in the void."'
  title:
    enable: true
    title: ''
    subtitle: '<#B266FF>Void Beam'
    fade-in: 0
    stay: 2
    fade-out: 0.5
  sound:
    enable: true
    sound: ENTITY_ENDER_DRAGON_GROWL
    volume: 1.0
    pitch: 0.6
```

The top-level key, `void-beam-hard`, is the version's name. Events use that name in their timeline and pool.

## Rules of the folder

| Rule | |
|---|---|
| Names are unique over all files | When two files have the same name, the file whose name sorts first wins, and the console warns |
| Any file name | Put your versions in the bundled files or in new files, such as `my-attacks.yml` |
| Bundled files come back | A missing bundled file is written again at every start and reload. To stop using a version, take it out of the events, not the folder |
| Changes | Apply after `/dragon reload` |
| A mistake | The console names the file, the version and the key. That version is skipped, the others load |

Because bundled files come back, do not move bundled versions into a file of your own and delete the original: the
names would then exist twice. Copy them under new names instead.

## Keys every attack has

| Key | Default | What it does |
|---|---|---|
| `type` | | What the attack does, see [Attack types](attack-types.md). Required |
| `name` | The version's name | The attack's name in messages and placeholders |
| `display-name` | `name` | The attack's name on scoreboards, MiniMessage. Used by the `_display` placeholders |
| `can-kill` | `false` | `false`: the attack never takes a player below half a heart and saves them from the void it knocks them into |
| `target` | `ALL` | Who the attack aims at, see below |
| `target-count` | `1` | How many players for the rules other than `ALL` |
| `damage` | `0` | Damage per hit at `NORMAL` difficulty, see below |
| `telegraph` | `0` | Seconds of warning before the attack hits |
| `duration` | `0` | Seconds the attack lasts after the warning |
| `speed` | `1.0` | How fast the attack plays out. `0.8` is 20% slower: longer warning, slower effects |
| `hold-still` | `false` | `true`: the dragon hovers in place, facing a target, while the attack runs |
| `block-drops` | `false` | `true`: blocks the attack places drop an item when a player breaks them |
| `message` | none | One line or a list of lines, sent to the players in the event when the attack starts |
| `title` | none | A title for the players in the event, with `enable`, `title`, `subtitle`, `fade-in`, `stay`, `fade-out` |
| `sound` | none | A sound for the players in the event, with `enable`, `sound`, `volume`, `pitch` |

`telegraph` and `duration` are the times at speed `1.0`. With `speed: 0.8`, a `telegraph: 2` warns for 2.5 seconds.
Most bundled versions use `0.8`.

`message` and `title` take `<target>` (the target names), `<target_count>`, `<attack>` (the name) and
`<newline>`.

## Targets

| `target` | Aims at |
|---|---|
| `ALL` | Every valid player |
| `RANDOM` | `target-count` players at random |
| `NEAREST` | The `target-count` players nearest to the dragon |
| `FARTHEST` | The `target-count` players farthest from the dragon |
| `TOP_DAMAGER` | The `target-count` players with the most damage in this event |
| `CLUSTER` | Players in groups: the one with most others within 8 blocks first, then the next group |

`target-count` is a number, such as `3`, or a share of the players in the event, such as `"30%"`, rounded up.

A valid target is a player in the event, online, alive, in the event world and not in spectator mode. A player who
can fly right now, in creative mode or with flight turned on, is not a target, unless they hold an admin command
permission. `/dragon attack <version> <player>` aims at that player even when they fly. When nobody is a valid target the attack does not start, and the timeline step
gets one more try later.

Some attacks hurt only their targets, others anyone in the event in their area: see the Hits column on
[Attack types](attack-types.md).

## Damage

`damage` is the damage at `NORMAL` difficulty. The event world's `world-difficulty` changes it like a mob's hit, and
armor reduces it:

| `world-difficulty` | A `damage: 8` hit |
|---|---|
| `PEACEFUL` | 0 |
| `EASY` | 5, half plus 1 |
| `NORMAL` | 8 |
| `HARD` | 12, one and a half times |

All bundled events use `EASY`. On Folia, a player in another region than the dragon takes the value unchanged by
the difficulty. With `end-rules.disableDamage: true` attacks hurt nobody.

## Reactions

Some types give players something when a thing happens: Mirror Dragons' `penalty`, Hatching Eggs' `on-break`,
Ender Shuffle's `after-swap`. A reaction takes:

```yaml
penalty:
  effects:
    - BLINDNESS 2 0
    - SLOWNESS 2 1
  effect-particles: true
  commands: []
  message:
    - '<#9AE6FF><italic>"Wrong one."'
  sound:
    enable: true
    sound: BLOCK_GLASS_BREAK
    volume: 1.0
    pitch: 0.8
```

| Key | What it does |
|---|---|
| `effects` | Potion effects as `TYPE seconds amplifier`. The amplifier starts at 0: `SLOWNESS 2 1` is Slowness II for 2 seconds |
| `effect-particles` | `false` hides the particles of those effects |
| `commands` | Console commands. `<player>` and `<attack>` are filled |
| `message` | Sent to the player. `<player>` and `<attack>` are filled |
| `sound` | Played to the player |

Effect names are the game's: `SPEED`, `SLOWNESS`, `BLINDNESS`, `NAUSEA`, `REGENERATION`, `WEAKNESS` and so on.

## Making your own version

1. Copy a bundled version and give it a new name, in the same file or a new one:

   ```yaml
   void-beam-mine:
     type: VOID_BEAM
     speed: 0.8
     name: Void Beam
     display-name: '<#B266FF>Void Beam'
     damage: 6.0
     telegraph: 1.5
     duration: 2
     width: 2
   ```

2. Use the name in an event's timeline or pool.
3. `/dragon reload`, then `/dragon attack void-beam-mine` in a running event to see it.

Change a bundled version directly only when every event that uses it should change. `/dragon attack list` shows
the name of every version.
