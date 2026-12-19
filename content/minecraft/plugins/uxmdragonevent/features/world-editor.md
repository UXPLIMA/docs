---
title: The world editor
order: 135
description: Editing an event's map in game with /dragon editworld, the four items, spawns, saving with backups, locks, what happens on a crash and items.yml.
icon: pencil-ruler
---

`/dragon editworld <event>` opens the map of an event so you can build in it and set its dragon spawn and player
spawns, in game. It replaces the old `setcustomspawn` and `setdragonspawn` commands.

```
/dragon editworld event-hard
```

It needs `dragonevent.command.editworld`, and the event must have `custom-world.enabled: true`. For a first map,
follow [A custom event world](../getting-started/custom-world.md).

## What you edit

| `custom-world.type` | You edit | Your changes |
|---|---|---|
| `CUSTOM` | A copy of `custom-worlds/<folder-name>`, in `worlds/edit-<folder-name>` | Reach your map only with the Save World item |
| `VANILLA` | The server's real End, live | Stay at once and cannot be undone. There is no Save item |

A VANILLA End cannot be edited while an event runs or starts. A CUSTOM map can: the running event fights in its
own copy, and your changes apply from the next event.

## Opening it

| When you run the command | |
|---|---|
| Your inventory, armor, game mode, flight and position | Are saved to `data/editor/`, and you get an empty inventory with the four items |
| Your game mode | Becomes creative |
| You arrive | At the event's first player spawn, or the map's world spawn |
| Markers | A floating label shows the dragon spawn and each numbered player spawn |

You cannot open the editor while you are in an event, and you cannot join an event while you are in the editor.

## The items

| Item | Right click on a block | Right click in the air | Sneak and right click |
|---|---|---|---|
| Set Dragon Spawn (dragon head) | The dragon spawns on top of that block | The dragon spawns where you stand | |
| Add/Remove Player Spawn (red bed) | Adds a player spawn on top of that block | Adds one where you stand | Removes the nearest player spawn within 3 blocks |
| Save World (book) | Writes the map into `custom-worlds/<folder-name>` | Same | |
| Exit (oak door) | Leaves the editor | Same | |

The items cannot be dropped, moved into chests or lost. Placing a dragon head or a bed with them places nothing.

## Spawns

| | |
|---|---|
| Saved | In `locations.yml`, a few seconds later, without the Save World item |
| Belong to | The event, not the map. Two events on the same map each have their own spawns |
| The dragon spawn | One per event. Setting it again moves it |
| Player spawns | As many as you like. Each joining player gets one at random |
| Closed map warning | When the map has a block at x 0, z 0 above your dragon spawn, you are told its height: the dragon would fly up to it to land |

An event with no spawns of its own uses those of `default-event`. The first player spawn you add to such an event
gives it its own list: a copy of `default-event`'s spawns plus the new one. `default-event` itself is unchanged. On
another map the copied spawns are in the wrong place: remove them with sneak and right click, or edit them out of
`locations.yml` and `/dragon reload`. An event whose own list is empty, after you removed every spawn, does not fall
back to `default-event` again.

## Saving

Save World copies the edited map into `custom-worlds/<folder-name>`. It runs in the background: you can keep
building, and you are told when it is done.

| | |
|---|---|
| The old map | Moved to `backups/worlds/<folder-name>-<date>-<time>`. The last three backups of each map are kept |
| A failed save | Leaves the old map unchanged. The console says why |
| While an event is starting | Refused, try again once it has started |
| Exit while saving | You leave once the save is done |

To go back to a backup, stop the server, replace `custom-worlds/<folder-name>` with the backup folder, and start
again.

## Leaving

Exit throws away the changes since the last save, deletes the editor copy, gives back your inventory and game mode
and takes you back where you were.

| Situation | What happens |
|---|---|
| You log out | You are taken out of the editor; on your next login you get everything back |
| The server crashes or stops | Same: the saved inventory in `data/editor/` is given back on your next login |
| An event of this map starts | Editors of that map are taken out first, without saving |
| `/dragon reload` | Every editor is taken out, without saving |
| The saved inventory cannot be read | You are told, staff with `dragonevent.notify` get the file name, and the file is kept for them to restore by hand |

## One admin per map

A map can be edited by one admin at a time. Another admin is told who is editing it. Two events that share a map
share the lock too. Players without `dragonevent.command.editworld` cannot enter an editor world.

## In the editor world

| | |
|---|---|
| Creatures and dragons | Do not spawn in a CUSTOM copy. Armor stands can be placed. In the live VANILLA End everything works as usual |
| Damage | Nobody takes any in a CUSTOM copy |
| Ender chest | Cannot be opened, so nothing from creative reaches survival |
| Dropping items | Not possible |

## items.yml

The four items are set in `items.yml`:

```yaml
dragon-spawn:
  material: "DRAGON_HEAD"
  model-data: 0
  glowing: false
  head-data: ""
  display-name: "<#a64dff><bold>Set Dragon Spawn"
  lore:
    - " <gray>Right-click a block to make the dragon"
  slot: 0
```

| Key | Effect |
|---|---|
| `material` | Any item. An unknown name becomes paper |
| `model-data` | Custom model data for a resource pack. `0` means none |
| `glowing` | Adds the enchantment glint |
| `head-data` | For `PLAYER_HEAD`: `texture-<base64 texture>` or `head-<player name>` |
| `display-name`, `lore` | MiniMessage |
| `slot` | The hotbar slot, `0` to `8` |

The sections are `dragon-spawn`, `player-spawn`, `save-world` and `exit`. Changes apply to the next editor
opened after `/dragon reload`.
