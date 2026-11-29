---
title: Extensions
order: 150
description: The optional extensions of uxmPVPCore, FFA, BlockRegen, BlockLocker and GP Expiration, and how to install them.
icon: puzzle
---

Extensions are optional parts of uxmPVPCore shipped as separate jars. They run inside uxmPVPCore,
use its database and commands, and are reloaded like any module.

| Extension | Module name | Needs | Does |
|---|---|---|---|
| [FFA](ffa.md) | `FFA` | WorldGuard | A scheduled free-for-all event: players join a lobby, are spread over an arena, and the last one alive wins |
| [BlockRegen](blockregen.md) | `BlockRegen` | Vault for money rewards, WorldGuard for region zones | Ores and crops that come back after mining, with rewards |
| [BlockLocker](blocklocker.md) | `BlockLockerPlugin` | BlockLocker, GriefPrevention | Ties BlockLocker protections to GriefPrevention claims |
| [GP Expiration](gp-expiration.md) | `GPExpiration` | GriefPrevention | Delays and announces the deletion of expired claims, and closes some claim loopholes |

## Installing an extension

1. Stop the server.
2. Put the extension's jar into `plugins/uxmPVPCore/modules/`. Create the folder if it is not there.
3. Start the server. The extension writes its files into `plugins/uxmPVPCore/configs/extensions/`
   and the console names it among the loaded modules.

To remove one, stop the server and take the jar out. Its files stay.

An extension whose required plugin is missing does not start, and the console says why. Changes to
an extension's files apply with `/pvpcore reload <module name>`, such as `/pvpcore reload FFA`.
