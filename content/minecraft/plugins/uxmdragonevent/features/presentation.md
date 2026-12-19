---
title: Presentation
order: 140
description: Titles, sounds, the event boss bar, the End sky flashes and the commands run when an event starts and ends, set per event.
icon: sparkles
---

How an event looks and sounds is set in each event file, so a hardcore event can feel different from a relaxed one.
The texts of the chat messages are shared by all events and are on [Messages](../config/messages.md).

## Who sees what

| Moment | Title and sound go to | Chat message |
|---|---|---|
| `start` | Everyone online | `start` to everyone, with the event's name and description |
| `respawn`, when the dragon is reborn | Players in the event | None |
| `end` | Everyone online | The end messages to everyone, see [Concepts](../getting-started/concepts.md#how-an-event-ends) |

## Titles

```yaml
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
  respawn:
    enable: true
    title: '<gradient:#FF7A00:#FF0055><bold>DRAGON REBORN!'
    subtitle: '<#E5E9F0>You have to kill it <#5CFFD6><bold><times></bold> <#E5E9F0>more times!'
```

| Key | Effect |
|---|---|
| `enable` | `false` sends nothing for this moment |
| `title`, `subtitle` | MiniMessage and placeholders |
| `fade-in`, `stay`, `fade-out` | Seconds, decimals allowed such as `0.5` |
| `actionbar` | Shown above the hotbar together with the title. Empty shows nothing |

The `respawn` title takes `<times>`, the kills still needed. It is the moment a player who has never seen a
rebirth learns how it works, so keep the count in the subtitle.

## Sounds

```yaml
sounds:
  start:
    enable: true
    sound: 'ENTITY_LIGHTNING_BOLT_THUNDER'
    volume: 1.0
    pitch: 1.0
  end: ...
  respawn: ...
```

`sound` takes a sound name in capitals such as `ENTITY_ENDER_DRAGON_GROWL`, or a sound key such as
`minecraft:entity.ender_dragon.growl`. Keys of resource pack sounds work too. An unknown name is reported in the
console and nothing plays.

The start sound reaches the whole server, so pick one that carries without becoming irritating three times a day.

## The event boss bar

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

A bar of the event, shown to players in the event, next to the dragon's own bar. The bundled one shows the lives
left as hearts, the time left and the players in the event.

| Key | Values |
|---|---|
| `name` | MiniMessage and placeholders, updated every second |
| `match-progress-to-dragon-health` | `true` fills the bar with the dragon's health. `false` keeps it full |
| `color` | `PINK`, `BLUE`, `RED`, `GREEN`, `YELLOW`, `PURPLE`, `WHITE` |
| `style` | `PROGRESS`, `NOTCHED_6`, `NOTCHED_10`, `NOTCHED_12`, `NOTCHED_20` |
| `flags` | `DARKEN_SCREEN` darkens the sky, `PLAY_BOSS_MUSIC` plays the dragon music, `CREATE_WORLD_FOG` adds fog |

With both bars on, players see two. Set `dragon.boss-bar-visible: false` to keep only this one, or
`boss-bar.enabled: false` to keep only the dragon's. Shadow Swarm turns this bar to its `bar-color`, purple, while its minions are out.

## End flash

```yaml
end-flash:
  mode: VANILLA
  interval: 60
  force-disable-all-fog: false
```

Since Minecraft 26.1 the End sky flashes with light now and then. The event can change how often players in the
event world see it:

| `mode` | The sky |
|---|---|
| `VANILLA` | The game's own flashes, about one every 30 seconds |
| `INTERVAL` | One flash every `interval` seconds |
| `ALWAYS` | Lit for the whole event |
| `OFF` | No flashes |

| | |
|---|---|
| Fog | The fog of a boss bar hides the flashes. Leave `CREATE_WORLD_FOG` out of `dragon.boss-bar-flags` and `boss-bar.flags`, or set `force-disable-all-fog: true` to drop it in `INTERVAL` and `ALWAYS` mode |
| On 1.21.11 | The End has no flashes, the setting does nothing |
| How it works | The plugin sets each player's own time in the event world, and puts it back when they leave. A plugin that sets player time, such as `/ptime`, gets in its way |

## Start and end commands

```yaml
commands:
  start:
    - ""
  end:
    - ""
```

Console commands, written without `/`, run when this event starts and every time it ends, whatever the reason.
Placeholders such as `<event>` work. Use them to trigger a broadcast plugin, a firework show, a hologram update or
a Discord bridge you already run. A command that fails is reported in the console; the others still run.

```yaml
commands:
  start:
    - 'broadcast <event> has begun, go to spawn!'
  end:
    - 'hd reload'
```
