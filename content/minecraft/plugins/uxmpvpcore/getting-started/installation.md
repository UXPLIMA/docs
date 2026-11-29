---
title: Installation
order: 111
description: Requirements, the first start, the files the plugin writes and the defaults to check before players fight.
icon: download
---

## Requirements

| Requirement | Detail |
|---|---|
| Server | Paper 26.3 or newer, or a fork of Paper. Folia is not supported |
| Java | 25 or newer |
| PacketEvents | Required. The server does not load uxmPVPCore without it. The glow on tagged players and the barrier's glass wall are drawn with it |
| WorldGuard | Optional. Regions with `pvp` set to deny become safe zones, and the plugin adds two flags. The FFA arena is a WorldGuard region |
| GriefPrevention, uxmClaims | Optional. Claims become safe zones. GriefPrevention is needed by the BlockLocker and GP Expiration extensions |
| BetterTeams, TulparClan | Optional. Teammates and allies get their own glow colour and can be kept out of statistics and head drops |
| PlaceholderAPI | Optional. Adds the `%pvpcorestats_...%` family and the others, see [Placeholders](../placeholders.md) |
| Vault | Optional. Only the BlockRegen extension uses it, for money rewards |
| Floodgate | Optional. Bedrock players are recognised |

uxmPVPCore needs no license key and downloads nothing on start. Every other plugin is found on its
own when it is installed; see [Integrations](../integrations.md).

## First start

1. Put PacketEvents and the uxmPVPCore jar into `plugins/` and start the server.
2. The plugin writes every file with its defaults and starts with SQLite. Nothing else is needed to try
   it.
3. For a network or a large server, set MySQL in `Database.yml` and restart. See
   [Database](../config/database.md).
4. To use an extension, put its jar into `plugins/uxmPVPCore/modules/` and restart. See
   [Extensions](../extensions/).

```
plugins/uxmPVPCore/
├── Database.yml          SQLite or MySQL
├── hooks.yml             plugin hooks you turn off, and the safe zone cache
├── database.db           the SQLite database, when SQLite is used
├── configs/
│   ├── Core.yml          reload messages and how times and dates are written
│   ├── BeginnerGuard.yml new player protection
│   ├── ItemCooldowns.yml item cooldowns
│   ├── KillMessageSettings.yml
│   ├── TeamIntegration.yml
│   ├── core/             EventManager.yml and the /pvpcore commands
│   ├── combattag/        the combat tag and every combat rule, one file each
│   ├── statistic/        statistics, rating and battle logs
│   ├── headdrop/         head drops
│   ├── utils/            Glow.yml and Broadcast.yml
│   ├── extensions/       the files of the extensions you installed
│   └── .../commands.yml  the commands of each module
├── menus/                the battle log, combat tag and expired claim menus
└── modules/              extension jars
```

Every file is made from the plugin's defaults. A file that is missing is written again, and keys added
by an update are added to your file without touching the rest. A value the plugin cannot read is
reported in the console and its default is used. The full map is on
[Configuration](../config/).

<Callout type="warning" title="Permissions are for ops until you grant them">

uxmPVPCore declares no permissions to the server, so every `uxmpvpcore.*` node, the player ones
included, belongs to ops only. Until you grant them, players cannot open `/stats`, `/top`,
`/battlelog` or any other command. See [Permissions](../permissions.md#what-players-need).

</Callout>

## What to check before opening

Some defaults are strict. Look at these before players fight.

| Setting | File | Default and why it matters |
|---|---|---|
| `combatDuration` | `combattag/CombatTagSettings.yml` | 15 seconds after the last hit |
| `type`, `commands` | `combattag/CommandPrevent.yml` | `WHITELIST` with only `mute` and `ban`: a tagged player can use no other command. See [Combat Restrictions](../features/combat-restrictions.md#commands) |
| `punishments` | `combattag/CombatLogConfig.yml` | All five at once: the player is killed, the inventory dropped, commands run, the inventory cleared and a message broadcast. See [Combat Logging](../features/combat-logging.md) |
| `border.mode` | `combattag/BarrierSettings.yml` | Whether tagged players are stopped at safe zones, and how. See [Barrier](../features/barrier.md) |
| `protectionTimeMinutes` | `BeginnerGuard.yml` | New players cannot fight or be attacked for 60 minutes |
| `ratingSettings.mode` | `statistic/AdvancedStatistic.yml` | How rating moves: `ELO`, `FIXED` or `HYBRID`. See [Statistics and Rating](../features/statistics.md) |
| `defaultSettings` | `ItemCooldowns.yml` | Every item cooldown is 0, so none is active until you set one |
| `scheduledEvents` | `core/EventManager.yml` | An FFA event every Saturday at 20:00, Istanbul time. Without the FFA extension nothing happens |
| The player permissions | Your permission plugin | See [Permissions](../permissions.md) |

## Testing

Test with accounts that are not op. An op holds every bypass permission, so for an op commands,
teleports, flying, item cooldowns and logging out are not stopped, and they do not glow.

1. Join with two accounts, or one account and a friend, and hit each other. Both get a chat message,
   a bossbar and an action bar with the damage given and taken and a bar that empties over 15
   seconds, and both glow white for everyone around them.
2. Type a command such as `/spawn` while tagged: it is refused.
3. Wait 15 seconds: the tag ends and a message says so.
4. Fight until one dies. The killer's `/stats` shows the kill, and the dead player gets a chat
   message with a button that opens the battle log.

Changes to a file apply with `/pvpcore reload <module>`. See [Commands](../commands.md#pvpcore).

Related: [Basic Concepts](concepts.md), [Configuration](../config/)
