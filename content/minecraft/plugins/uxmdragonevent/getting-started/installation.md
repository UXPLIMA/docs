---
title: Installation
order: 111
description: What the server needs, the optional plugins and what each one adds, the first start and the files the plugin writes.
icon: download
---

## Requirements

| | |
|---|---|
| Server | Paper or Folia 1.21.11 or newer, 26.x included |
| Java | 21 or newer. Minecraft 26.x itself needs Java 25 |
| Required plugins | None |
| Internet on the first start | Yes, once. See [the first start](#the-first-start) |
| License key | Yes, from your UXPLIMA purchase |

There is one jar for every server: `uxmDragonEvent-v3.0.0.jar`.

## Optional plugins

Nothing else is needed for an event to run. These plugins add features when they are installed:

| Plugin | What it adds | Without it |
|---|---|---|
| WorldGuard | The join region: players join by walking into a region at spawn, and `REGION_CHECK` portals | Players join through end portals or `/dragon join`. The console says so at startup |
| Vault and an economy plugin | The entry price (`event-price`) | Players cannot join an event with `price-required: true`. Set it to `false` |
| PlaceholderAPI | Other plugins' `%placeholders%` in the plugin's messages and reward lines, and the plugin's placeholders on your scoreboards and holograms | The plugin's own `<placeholders>` still work in its own files |
| ModelEngine 4, ItemsAdder 4 or BetterModel | A custom model for the dragon. Nexo and Oraxen models go through ModelEngine | The vanilla dragon |
| NBTAPI | `dragon.custom-nbt` | The custom NBT is skipped with a console warning |

The plugin makes and deletes its event worlds by itself. Multiverse-Core, Worlds and MyWorlds are not used for
the event world any more. They can stay on the server for your other worlds. With MyWorlds installed, the
plugin also stops MyWorlds portals from taking players into or out of the event world.

## Installing

1. Put the jar into `plugins/`. Remove the old `uxmDragonEvent` jar first if you are updating.
2. Start the server once. The plugin writes its files to `plugins/uxmDragonEvent/` and turns itself off
   because the license key is empty.
3. Stop the server, open `plugins/uxmDragonEvent/config.yml` and paste your key:

   ```yaml
   license-key: "YOUR-KEY"
   ```

4. Start the server again and go on with [Setting up the event](setup.md).

Updating from 2.6.x? Read [Upgrading to 3.0.0](upgrading.md) first: the first start of 3.0.0 moves your
settings into new files.

## The first start

The plugin reads its files with libraries that are not in the jar. On the first start it downloads them from
Maven Central into `plugins/uxmDragonEvent/lib/` and checks each one against a fixed SHA-256 hash, so a changed
file is never loaded. Later starts use the copies in `lib/`.

If the server cannot reach Maven Central, the plugin stops with
`Could not load the libraries uxmDragonEvent needs to read its files`. Allow the connection once, or copy the
`lib/` folder from a server that has it.

The Discord bot's libraries are downloaded by the server itself, from the `libraries` list of the plugin. The
bot stays off until you turn it on in `discord.yml`.

A good start looks like this in the console:

```
[uxmDragonEvent] Loading platform support: Paper 1.21.11
[uxmDragonEvent] Selected economy hook: Vault
[uxmDragonEvent] Loading new event world...
[uxmDragonEvent] Dragon event world reset.
```

### Connections the plugin makes

| To | When | Why |
|---|---|---|
| Maven Central | First start, and when a file in `lib/` is missing or changed | The libraries |
| `www.uxplima.com` | Every start | The license check. It sends the server port, version, player count, TPS and memory use |
| The UXPLIMA update check | Now and then | Tells staff with `dragonevent.notify` about a new version |
| bStats | Now and then | Anonymous usage statistics |
| Discord | Only with the bot turned on | The announcements |

A server behind a firewall needs at least the first two.

Warnings at startup are worth reading: the plugin names a missing WorldGuard, Vault or PlaceholderAPI, a
broken event or attack file, a VANILLA event whose End is not loaded, and a schedule entry it skipped.

## Files

```
plugins/uxmDragonEvent/
├── config.yml            language, license, schedule, entrance, global rules, debug
├── discord.yml           the Discord bot and its three messages
├── items.yml             the world editor's hotbar items
├── events/               one file per event: default-event and the four difficulty events
├── attacks/              the dragon's attacks, several versions per file
├── languages/            messages.yml in eight languages
├── custom-worlds/        your own End maps (make this folder when you need it)
├── locations.yml         lobby spawn, dragon and player spawns (written by the plugin)
├── autostart_data.yml    the schedule's record of past starts (written by the plugin)
├── data/
│   ├── stats.yml         player statistics
│   ├── editor/           inventories of players in the world editor
│   └── license.cache     written by the license check
├── worlds/               the event world while it exists, made and deleted by the plugin
├── backups/              backups of your files before an update changed them, and old custom worlds
└── lib/                  the downloaded libraries
```

| Files | Updated by a new plugin version |
|---|---|
| `config.yml`, `discord.yml`, `items.yml`, the `messages.yml` of your language | Yes: new keys are added with their defaults, keys that no longer exist are removed, and a backup is kept |
| `events/`, `attacks/` | Your files are never changed. A missing bundled attack file is written again at every start and reload, so an update can add new attack files. Of the event files, only a missing `default-event.yml` comes back |
| Everything else | They are the plugin's own records. See [Data files](../config/data-files.md) |

<Callout type="warning" title="Never put anything in the worlds folder">

`plugins/uxmDragonEvent/worlds/` is where the plugin keeps the world of the running event. It deletes that
world and makes it again before every event, on every start and on every reload. Your own maps go in
`custom-worlds/`, never in `worlds/`.

</Callout>

Next: [Setting up the event](setup.md).
