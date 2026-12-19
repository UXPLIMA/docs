---
title: Worlds and the border
order: 134
description: The three kinds of event world, what happens to them between events, the platform, the border, difficulty, end crystals and the server's own End.
icon: globe
---

The plugin makes and loads its event worlds itself: no Multiverse, MyWorlds or restart is needed. Each event
picks its kind of world in its `custom-world` section.

```yaml
custom-world:
  enabled: false
  type: CUSTOM
  folder-name: ""
```

## The three kinds

| | Generated (`enabled: false`) | Your map (`type: CUSTOM`) | The server's End (`type: VANILLA`) |
|---|---|---|---|
| The fight happens in | A freshly generated End | A fresh copy of your map in `custom-worlds/<folder-name>` | The world named `end-world-name` in `config.yml` |
| Made again before every event | Yes | Yes, from your untouched map | No, it is kept |
| Needs a dragon spawn from the editor | No, the dragon appears above the world spawn | Yes | Yes |
| Several player spawns | No | Yes | Yes |
| World border | Yes, when `world-border.enabled` | Yes | No |
| Block-changing attacks | Yes | Yes | No |
| Game rules and difficulty | Set at every start | Set at every start | Only with `apply-end-rules-to-vanilla-world` |
| Players in it before the start | Nobody can be in it | Nobody can be in it | Sent to the lobby spawn |
| Editor Save | | Writes into your map, with a backup | Edits the live End, no Save |

The world type of the next event takes over when that event starts. A running event is never moved.

## The generated world

The plugin makes an End in `plugins/uxmDragonEvent/worlds/event`, named `uxmdragonevent` on the server. It is
deleted and made again at server start, at `/dragon reload` and before every event, so every fight starts on an
untouched island. Between events it stays loaded and only staff with the bypass permissions can enter it; others are told `not-active`.

| | |
|---|---|
| Players arrive | On the 5 by 5 obsidian platform at x 0, y 50, z -30, inside the main island |
| The dragon appears | 25 blocks above the world spawn |
| End cities | Only with `end-rules.generateStructures: true` |

Never put files in `worlds/` yourself, and never point a world plugin at it: the plugin deletes the folder.

## Your own map

The step by step guide is [A custom event world](../getting-started/custom-world.md). In short:

| Folder | Holds |
|---|---|
| `custom-worlds/<name>` | Your map. Only you and the editor's Save change it |
| `worlds/event` | The copy the event fights in, made again before every event |
| `worlds/edit-<name>` | The copy an admin edits with `/dragon editworld`, deleted when they leave |
| `backups/worlds/<name>-<date>` | Your map as it was before each Save, the last three kept |

Copying a map takes time. The start waits for it, and a copy that takes more than 30 seconds fails the start with a
console error. Keep the map small.

Every start puts the 5 by 5 obsidian platform at x 0, y 50, z -30 in the copy, also in your map, and clears the
three layers above it. Keep that spot free in your map.

## The server's own End

```yaml
custom-world:
  enabled: true
  type: VANILLA
```

```yaml
settings:
  end-world-name: world_the_end
  apply-end-rules-to-vanilla-world: true
```

The fight happens in your real End, so the island players know, their builds and the end cities are all there.
`end-world-name` in `config.yml` names it; it must be a loaded End world.

| What happens | |
|---|---|
| At the start | Everyone in that End is sent to the lobby spawn with `vanilla-world-cleared` |
| Before an automatic start | Players in that End are warned at the minutes in `vanilla-world-warning-minutes` |
| During the event | Only players in the event and staff can enter. The rules of the event apply there |
| Players arrive | `PLATFORM`: the plugin builds the obsidian platform at x 0, y 50, z -30 in your End, and it stays. `SURFACE`: on the highest block near x 0, z -30 |
| Game rules and difficulty | Set from the event file with `apply-end-rules-to-vanilla-world: true`, and kept after the event |
| After the event | The End stays as the event left it: broken blocks, crystals gone |
| Not available | Block-changing attacks (the console warns at start), the world border, the editor's Save |

Use VANILLA only when players should fight in the real End. The generated world is safer: every fight starts
clean and nothing in your End changes.

<Callout type="warning" title="Players lose their own dragon fight">

While the event world is the server's End, the plugin removes any other dragon there and stops new ones from
spawning. That also holds between events once a VANILLA event has run, until the next start or `/dragon reload`
of a non-VANILLA event. Players who want to respawn the dragon in your End cannot.

</Callout>

## The platform and the spawn

| Event | Players arrive |
|---|---|
| Has player spawns from the editor (custom map or VANILLA) | At one of them, at random |
| `spawn-type: PLATFORM` | On the obsidian platform at x 0, y 50, z -30 |
| `spawn-type: SURFACE` | Two blocks east of the world spawn. In the generated world that is the platform too. In VANILLA, on the highest block near x 0, z -30 |

The dragon appears at the dragon spawn from the editor, or 25 blocks above the world spawn in the generated world.
The vanilla dragon lands on the highest block at x 0, z 0. If that block is above the dragon spawn, the console and
staff with `dragonevent.notify` are told that the map is closed above, because the dragon would fly up to that
block to land.

## The world border

```yaml
world-border:
  enabled: true
  size: 1000
  center-x: 0
  center-z: -30
```

| Key | Effect |
|---|---|
| `enabled` | Sets the border at every start. `false` leaves the world's own border |
| `size` | The full width in blocks: `1000` reaches 500 blocks out from the centre |
| `center-x`, `center-z` | The centre |

Size the border to the arena. The main island is about 200 blocks wide, so 1000 gives players room to wander off;
300 keeps them near the fight. The border is never set in the server's own End.

## Difficulty

```yaml
settings:
  world-difficulty: EASY
```

`PEACEFUL`, `EASY`, `NORMAL` or `HARD`, set in the event world at every start. It changes how hard the dragon, the
endermen and the attacks hit:

| Difficulty | Attack damage |
|---|---|
| `PEACEFUL` | None |
| `EASY` | Half of `damage`, plus 1 |
| `NORMAL` | `damage` |
| `HARD` | One and a half times `damage` |

`PEACEFUL` also keeps hostile creatures away, endermen and the creatures of attacks included. All bundled events
use `EASY`.

## End crystals

```yaml
settings:
  delete-end-crystals: true
```

The crystals on the pillars heal the dragon. With `true`, they are removed two seconds after each player arrives,
so the dragon can be fought at once. With `false` the fight is the vanilla one: players destroy the crystals first.

## Leaving the event world

Players in the event cannot teleport to another world, and players outside it cannot teleport in. See
[Joining and leaving](joining.md#leaving).
