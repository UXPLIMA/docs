---
title: A custom event world
order: 113
description: Fighting the dragon in your own End map, from the folder layout to the editor and the first test event.
icon: map
---

A custom world is an End map you built or downloaded. The plugin keeps your map untouched in `custom-worlds/`
and fights every event in a fresh copy of it, so whatever players or attacks break is gone by the next event.
No world plugin is needed and the server does not have to restart.

## Before you start

| Check | Why |
|---|---|
| The map is an End map, or you are fine with End sky and End rules | The plugin always loads it as the End |
| The arena is centred on x 0, z 0 | The dragon lands on the highest block at x 0, z 0, as on the exit portal of a normal End |
| The sky above x 0, z 0 is open | Otherwise the dragon flies up to that block to land. The plugin warns you |
| Nothing you care about sits at x -2 to 2, y 50 to 53, z -32 to -28 | Every start puts a 5 by 5 obsidian platform there and clears the three layers above it |
| The map is small | The whole folder is copied before every event. A copy that takes longer than 30 seconds fails the start |

Trim the map before you use it: delete the region files far from the arena. An arena of a few hundred blocks
copies in a second or two.

## 1. The folder layout

The folder you put in `custom-worlds/` must have the layout of your Minecraft version:

| Server | The folder holds | Where to get it |
|---|---|---|
| 1.21.11 | A whole world: `level.dat`, `region/`, and for an End map usually `DIM1/` | The world folder as it is |
| 26.x | One dimension: `region/`, `entities/`, `data/`, no `level.dat` | For a map saved as a whole world, the content of its `DIM1` folder |

The plugin refuses a folder with the other version's layout, because it would load as an empty world, and the
console says what to change.

## 2. Put the map in place

```
plugins/uxmDragonEvent/custom-worlds/arena/
```

Make the `custom-worlds` folder if it does not exist, and put your map folder in it. The folder name is how
events refer to the map. `uid.dat` and `session.lock` are skipped when the plugin copies the map, you do not
need to delete them.

## 3. Turn it on in the event file

Open the event that should use the map, for example `events/event-hard.yml`:

```yaml
custom-world:
  enabled: true
  type: CUSTOM
  folder-name: "arena"
```

`folder-name` is the folder's exact name, capital letters included. Run `/dragon reload`. Several events can use
the same map.

## 4. Open the editor

```
/dragon editworld event-hard
```

You get a copy of the map in creative mode, at its first player spawn or its world spawn. Your inventory and
game mode are saved and come back when you leave. Your hotbar holds four items:

| Item | Right click on a block | Right click in the air |
|---|---|---|
| Set Dragon Spawn (dragon head) | The dragon spawns on top of that block | The dragon spawns where you stand |
| Add/Remove Player Spawn (red bed) | Adds a player spawn on top of that block. Sneak to remove the nearest one within 3 blocks | The same, at your position |
| Save World (book) | Writes the map into `custom-worlds/arena` | |
| Exit (door) | Leaves the editor. Changes since the last save are lost | |

A floating label marks the dragon spawn and each player spawn.

## 5. Set the spawns

1. Fly to where the dragon should appear, usually high above the middle of the arena, and set the dragon spawn.
   If the map is closed above x 0, z 0, you are told at which height.
2. Add player spawns where players should arrive. Each player gets one of them at random, so several spawns
   spread a big crowd. The facing is yours when you set it.

Spawns are saved the moment you set them, without the Save World book. They belong to the event, not to the
map: two events on the same map each need their own spawns.

## 6. Build and save

Build what you like. When you are done, use Save World. The plugin writes the map into `custom-worlds/arena`
and moves the old one to `backups/worlds/arena-<date>`. The last three backups are kept.

Then use Exit. You get your inventory back where you were.

## 7. Test it

```
/dragon start event-hard
```

Join and check that you arrive at a player spawn, that the dragon appears where you set it, and that the world
border fits the arena (see below). Then `/dragon stop`.

## The world border

```yaml
world-border:
  enabled: true
  size: 1000
  center-x: 0
  center-z: -30
```

The border is set in the copy at every start. `size` is the full width. Centre it on your arena and size it to
the arena: a border far wider than the arena is the same as none. See
[Worlds and the border](../features/worlds.md#the-world-border).

## Things to know

| | |
|---|---|
| Every event gets a new copy | Changes to the map apply from the next event. A running event keeps its own copy, so you can edit the map while an event runs |
| One editor per map | While one admin edits a map, others are told who is editing it |
| An event start closes the editor | Admins editing the map of an event that starts are taken out first; save before |
| `spawn-type` | Not used once the event has player spawns |
| An event without its own spawns | Uses the spawns of `default-event`. Set the spawns of every event that has its own map |
| The first player spawn you add | Is added to the spawns the event already uses, `default-event`'s included. Remove those first if they are on another map |
| `end-rules.generateStructures` | Only affects land generated outside your map |

The editor in detail: [The world editor](../features/world-editor.md). To use the server's own End instead of a
copy, see [the server's own End](../features/worlds.md#the-servers-own-end).
