---
title: Features
order: 130
description: What each module of uxmPVPCore does, and the file that controls it.
icon: layers
---

| Page | Module | File |
|---|---|---|
| [Combat Tag](combat-tag.md) | CombatTag, Glow | `combattag/CombatTagSettings.yml`, `utils/Glow.yml` |
| [Combat Restrictions](combat-restrictions.md) | TeleportPrevent, FlyPrevent, CommandPrevent, ItemPrevent, BuildPrevent | one file each in `combattag/` |
| [Combat Logging](combat-logging.md) | CombatLog, ThiefPrevent | `combattag/CombatLogConfig.yml`, `combattag/ThiefPrevent.yml` |
| [Barrier](barrier.md) | Barrier, BarrierPunishments | `combattag/BarrierSettings.yml`, `combattag/BarrierPunishments.yml` |
| [Beginner Protection](beginner-protection.md) | BeginnerGuard | `BeginnerGuard.yml` |
| [Item Cooldowns](item-cooldowns.md) | ItemCooldown | `ItemCooldowns.yml` |
| [Statistics and Rating](statistics.md) | Statistic, AdvancedStatistic, TeamIntegration | `statistic/StatisticSettings.yml`, `statistic/AdvancedStatistic.yml`, `TeamIntegration.yml` |
| [Leaderboards](leaderboards.md) | AdvancedStatistic | `statistic/AdvancedStatistic.yml` |
| [Battle Logs](battle-logs.md) | BattleLogs | `statistic/BattleLogs.yml`, `menus/battlelog/` |
| [Head Drops](head-drops.md) | HeadDrop | `headdrop/HeadDropSettings.yml` |
| [Kill Messages](kill-messages.md) | KillMessage, Broadcast | `KillMessageSettings.yml`, `utils/Broadcast.yml` |
| [Event Manager](events.md) | EventManager | `core/EventManager.yml` |

All paths are inside `plugins/uxmPVPCore/configs/`, except the menus.
