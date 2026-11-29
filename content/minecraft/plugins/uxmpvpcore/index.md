---
title: uxmPVPCore
order: 51
description: A modular PvP core for Paper, with combat tag, combat rules, a safe zone barrier, statistics and ratings, battle logs, events and FFA.
icon: swords
---

uxmPVPCore runs the PvP side of a server. When two players fight, it tags them: while tagged they
cannot run into a safe zone, log out without a penalty, teleport away or fly. When the fight ends it
counts the kill, moves both players' rating, writes a battle log either can open later, and may drop
the loser's head.

Everything is a module with a file of its own, so a server turns on only what it wants.

| Group | Modules |
|---|---|
| Combat | [Combat Tag](features/combat-tag.md), [Combat Restrictions](features/combat-restrictions.md), [Combat Logging](features/combat-logging.md), [Barrier](features/barrier.md), [Beginner Protection](features/beginner-protection.md), [Item Cooldowns](features/item-cooldowns.md) |
| Progress | [Statistics and Rating](features/statistics.md), [Leaderboards](features/leaderboards.md), [Battle Logs](features/battle-logs.md), [Head Drops](features/head-drops.md), [Kill Messages](features/kill-messages.md) |
| Events | [Event Manager](features/events.md), and the [FFA](extensions/ffa.md) extension |
| Extensions | [FFA](extensions/ffa.md), [BlockRegen](extensions/blockregen.md), [BlockLocker](extensions/blocklocker.md), [GP Expiration](extensions/gp-expiration.md) |

These pages describe uxmPVPCore 2.0.0.

- [Getting Started](getting-started/)
- [Commands](commands.md)
- [Features](features/)
- [Extensions](extensions/)
- [Configuration](config/)
- [Placeholders](placeholders.md)
- [Permissions](permissions.md)
- [Integrations](integrations.md)
- [Troubleshooting](troubleshooting.md)
