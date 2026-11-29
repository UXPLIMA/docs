---
title: Configuration
order: 160
description: Every file uxmPVPCore writes, the modules and what they depend on, and how files are read and reloaded.
icon: settings
---

uxmPVPCore has one file per module instead of one big `config.yml`. This page maps them; the feature
pages explain each one.

- [Database](database.md)
- [Core and Hooks](core-and-hooks.md)

## How files work

| Topic | Behaviour |
|---|---|
| Defaults | Every file is made from the plugin's built-in defaults. A missing file is written again on start |
| Updates | Keys added by a new version are added to your file; your values stay |
| Mistakes | A value the plugin cannot read, such as text where a number belongs, is reported in the console and its default is used |
| Comments | Most keys have a comment above them in the file, with the placeholders they take |
| Text | MiniMessage, such as `<red>`, `<#FF635F>`, `<bold>`, `<gradient:#7C5CFF:#38BDF8>`. A few older texts also accept `&` colour codes |
| Reloading | `/pvpcore reload <module>` reads one module's files again. `Database.yml` needs a restart |

## The files

All paths are inside `plugins/uxmPVPCore/`.

| File | Module | Page |
|---|---|---|
| `Database.yml` | | [Database](database.md) |
| `hooks.yml` | Hook | [Core and Hooks](core-and-hooks.md#hooksyml) |
| `configs/Core.yml` | Core | [Core and Hooks](core-and-hooks.md#coreyml) |
| `configs/core/commands.yml` | Core | [Commands](../commands.md#renaming-commands) |
| `configs/core/EventManager.yml` | EventManager | [Event Manager](../features/events.md) |
| `configs/combattag/CombatTagSettings.yml` | CombatTag | [Combat Tag](../features/combat-tag.md) |
| `configs/utils/Glow.yml` | Glow | [Combat Tag](../features/combat-tag.md#glow) |
| `configs/combattag/TeleportPrevent.yml` | TeleportPrevent | [Combat Restrictions](../features/combat-restrictions.md#teleporting) |
| `configs/combattag/FlyPrevent.yml` | FlyPrevent | [Combat Restrictions](../features/combat-restrictions.md#flying-and-elytra) |
| `configs/combattag/CommandPrevent.yml` | CommandPrevent | [Combat Restrictions](../features/combat-restrictions.md#commands) |
| `configs/combattag/ItemPrevent.yml` | ItemPrevent | [Combat Restrictions](../features/combat-restrictions.md#picking-up-and-dropping) |
| `configs/combattag/BuildPrevent.yml` | BuildPrevent | [Combat Restrictions](../features/combat-restrictions.md#building) |
| `configs/combattag/CombatLogConfig.yml` | CombatLog | [Combat Logging](../features/combat-logging.md) |
| `configs/combattag/ThiefPrevent.yml` | ThiefPrevent | [Combat Logging](../features/combat-logging.md#drop-protection) |
| `configs/combattag/BarrierSettings.yml` | Barrier | [Barrier](../features/barrier.md) |
| `configs/combattag/BarrierPunishments.yml` | BarrierPunishments | [Barrier](../features/barrier.md#punishments-for-touching-the-glass) |
| `configs/BeginnerGuard.yml` | BeginnerGuard | [Beginner Protection](../features/beginner-protection.md) |
| `configs/ItemCooldowns.yml` | ItemCooldown | [Item Cooldowns](../features/item-cooldowns.md) |
| `configs/statistic/StatisticSettings.yml` | Statistic | [Statistics and Rating](../features/statistics.md) |
| `configs/statistic/AdvancedStatistic.yml` | AdvancedStatistic | [Statistics and Rating](../features/statistics.md#rating), [Leaderboards](../features/leaderboards.md) |
| `configs/TeamIntegration.yml` | TeamIntegration | [Statistics and Rating](../features/statistics.md#teams) |
| `configs/statistic/BattleLogs.yml` | BattleLogs | [Battle Logs](../features/battle-logs.md) |
| `configs/headdrop/HeadDropSettings.yml` | HeadDrop | [Head Drops](../features/head-drops.md) |
| `configs/KillMessageSettings.yml` | KillMessage | [Kill Messages](../features/kill-messages.md) |
| `configs/utils/Broadcast.yml` | Broadcast | [Kill Messages](../features/kill-messages.md#pvp-broadcasts) |
| `configs/extensions/FFA.yml`, `ffa-commands.yml` | FFA | [FFA](../extensions/ffa.md) |
| `configs/extensions/BlockRegen.yml`, `blockregen-commands.yml` | BlockRegen | [BlockRegen](../extensions/blockregen.md) |
| `configs/extensions/BlockLocker.yml` | BlockLockerPlugin | [BlockLocker](../extensions/blocklocker.md) |
| `configs/extensions/GriefPrevention.yml` | GPExpiration | [GP Expiration](../extensions/gp-expiration.md) |
| `menus/battlelog/*.yml` | BattleLogs | [Battle Logs](../features/battle-logs.md#the-menus) |
| `menus/combattag/combat_tags.yml` | CombatTag | [Combat Tag](../features/combat-tag.md#seeing-and-removing-tags) |
| `menus/claims/expired_claims.yml` | GPExpiration | [GP Expiration](../extensions/gp-expiration.md#the-expired-claims-menu) |

Each module with commands also has a `commands.yml` in `configs/<module>/`, such as
`configs/combattag/commands.yml` or `configs/battlelog/commands.yml`.

## Modules

Most modules can be turned off with `enabled: false` in their file. Some modules need others: when a
needed module is off, the one that needs it does not start either.

| Module | Needs |
|---|---|
| Core, Hook, Sound, Bossbar, Actionbar, Glow, Broadcast | Nothing. Leave them on |
| CombatTag | Nothing |
| TeleportPrevent, FlyPrevent, CommandPrevent, ItemPrevent, BuildPrevent, ThiefPrevent | CombatTag |
| CombatLog | CombatTag, Hook, Broadcast |
| Barrier | CombatTag, Sound, Hook |
| BarrierPunishments | Barrier |
| BeginnerGuard | Hook, Core |
| Statistic | Nothing |
| AdvancedStatistic | Statistic, Broadcast |
| BattleLogs | Nothing |
| HeadDrop, KillMessage | CombatTag, BattleLogs |
| ItemCooldown, TeamIntegration, EventManager | Nothing |
| FFA | Hook, EventManager, and WorldGuard installed |

Turning off Broadcast also turns off CombatLog and AdvancedStatistic, and turning off BattleLogs turns
off head drops and kill messages.

Related: [Basic Concepts](../getting-started/concepts.md#modules-and-extensions)
