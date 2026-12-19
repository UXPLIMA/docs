---
title: Configuration
order: 170
description: Every file the plugin reads and writes, what each one holds, and which page documents it.
icon: settings
---

```
plugins/uxmDragonEvent/
├── config.yml              shared settings: language, schedule, entrance, global rules, debug
├── discord.yml             the Discord bot and its three messages
├── items.yml               the items of the world editor
├── events/                 one file per event: everything about that event
├── attacks/                the attack versions events use
├── languages/<language>/   messages.yml, the texts players read
├── locations.yml           lobby spawn and event spawns, written by the plugin
├── autostart_data.yml      the schedule's monthly count, written by the plugin
├── data/                   statistics, editor inventories, license cache
├── custom-worlds/          your own event maps
├── worlds/                 the event world and editor copies, made by the plugin
├── backups/                backups of the migration and of saved maps
└── lib/                    libraries downloaded at the first start
```

## Files you edit

| File | Holds | Page |
|---|---|---|
| `config.yml` | Language, license, schedule, entrance, cooldowns, global rules, debug | [Settings](settings.md) |
| `events/*.yml` | Everything about one event | [The event file](../events/event-file.md) |
| `attacks/*.yml` | The attack versions | [Attack files](../attacks/attack-files.md) |
| `languages/<language>/messages.yml` | Every text players read | [Messages](messages.md) |
| `discord.yml` | The Discord bot | [Discord announcements](../features/discord.md) |
| `items.yml` | The world editor's items | [The world editor](../features/world-editor.md#itemsyml) |

After an edit, run `/dragon reload`. A reload ends a running event without rewards and gives the entry prices back,
so wait for it to finish.

| When a file has a mistake | |
|---|---|
| `config.yml`, `discord.yml`, `items.yml`, `messages.yml` at startup | The plugin does not start. The console names the file and the line |
| The same files on `/dragon reload` | The old settings stay, and you are told `reload-failed` |
| An event file | That event is skipped and the console says why. The others load |
| An attack version, a timeline step, a pool entry, a schedule entry | That one is skipped, with a console line naming it |

## Files the plugin writes

| File | Page |
|---|---|
| `locations.yml`, `autostart_data.yml`, `data/` | [Data files](data-files.md) |
| `worlds/`, `custom-worlds/`, `backups/worlds/` | [Worlds and the border](../features/worlds.md) |

## Updates

When a new version starts, the plugin adds new keys to `config.yml`, `discord.yml`, `items.yml` and the selected
language's `messages.yml`, and removes keys it no longer uses. Your values stay. Event and attack files are never
changed by an update: new options there take their default until you add them.

## The pages

- [Settings](settings.md): `config.yml` in full
- [Messages](messages.md): languages and every message
- [Data files](data-files.md): what the plugin writes, and what to back up
