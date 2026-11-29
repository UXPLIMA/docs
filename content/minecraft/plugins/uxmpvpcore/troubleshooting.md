---
title: Troubleshooting
order: 190
description: Common problems with uxmPVPCore and how to fix them.
icon: life-buoy
---

| Problem | Cause and fix |
|---|---|
| The plugin does not load | PacketEvents is missing, the server is older than Paper 26.3, or Java is older than 25. The console says which |
| Players cannot use `/stats`, `/top` or `/battlelog` | No permission is given by default. Grant the player nodes, see [Permissions](permissions.md#what-players-need) |
| Nothing stops me in combat | You are op, and ops hold every bypass permission. Test with an account that is not op |
| Tagged players cannot use any command | `CommandPrevent.yml` allows only `/mute` and `/ban` by default. See [Commands](features/combat-restrictions.md#commands) |
| Ender pearls do not work in combat | Every teleport cause is refused by default, pearls included. Remove `ENDER_PEARL` from `preventCauses`. See [Teleporting](features/combat-restrictions.md#teleporting) |
| Tagged players cannot pick up loot | `preventItemPickup` in `ItemPrevent.yml` is on by default |
| Blocks broken in combat drop nothing | `removeBreakDrops: true` in `BuildPrevent.yml`. Set it to `false` to refuse breaking instead |
| Players can still fly with an elytra in some world | Add the world to `disabledWorlds` of `FlyPrevent.yml` to allow it; the `preventFly` and `preventGlide` switches have no effect in 2.0.0 |
| A combat logger lost everything and was killed | All five combat log punishments run by default. See [Punishments](features/combat-logging.md#punishments) |
| Glow is white, not red | Red is only for members of enemy teams. Without a team plugin everyone sees white |
| Players run into spawn while tagged | Spawn is not a safe zone to uxmPVPCore: set WorldGuard `pvp deny` on it. Check `border.mode` is `BOTH` or `INVISIBLE` |
| A new safe zone is not respected | Answers are cached for 5 minutes. `/pvpcore reload Hook` |
| A kill counted no statistics | The tag ended without a death, the players are in one team, or an anti-abuse check stopped it: same IP, AFK victim, or the same victim too often. See [What counts as a kill](features/statistics.md#what-counts-as-a-kill) |
| No head drop or kill message after a kill | The battle was not saved: fights under 3 seconds or 5 damage are skipped. See [Which fights are saved](features/battle-logs.md#which-fights-are-saved) |
| Combat logs do not show in battle logs | Turn on `saveLogoutBattles` in `filterSettings` as well as `saveCombatlogs` |
| `/top` shows old numbers | Leaderboards are cached for 5 minutes. `/top cache clear` |
| A player is missing from `/top` | They do not meet the leaderboard's requirements. `/top types` lists them |
| Daily kills do not reset at midnight | They reset every 24 hours from server start |
| Item cooldowns do nothing in one world | That world has a section in `worldSettings`; every item left out of it has no cooldown. See [Per world](features/item-cooldowns.md#per-world) |
| FFA does not start, "No FFA profiles found" | Add a profile to `FFA.yml` by hand. See [Setting it up](extensions/ffa.md#setting-it-up) |
| FFA setup is lost after a restart | Run `/ffa admin saveconfig` after the setup commands |
| FFA stops right after joining closes | Fewer than `minPlayersToStart` players joined |
| The scheduled FFA never happens | The FFA extension is not installed, or `eventName` in `EventManager.yml` does not match a profile's `eventName` |
| Nobody can lock chests with BlockLocker | `whitelistWorlds` is empty. See [BlockLocker](extensions/blocklocker.md) |
| Nobody can break blocks in one world | The BlockRegen default zone protects the world called `dungeon`. See [BlockRegen](extensions/blockregen.md) |
| A kill toast says "Yumruk" | That is the word for a bare-hand kill in 2.0.0. Leave `{weapon}` out of the message |
| The console shows lines like `WeaponSkillModifier: ...` on every kill | Debug output of the rating modifiers in 2.0.0; harmless |

## A pvpcoretag placeholder is empty

Only `%pvpcoretag_tagged%` and `%pvpcoretag_status%` work in 2.0.0. The others, such as the time left
or the attacker, are empty while the player is tagged. Show those in uxmPVPCore's own bossbar or
action bar with the [combat placeholders](placeholders.md#combat), or use `%pvpcoretag_status%` on a
scoreboard.

## Reporting a problem

Open a ticket in the UXPLIMA Discord with the uxmPVPCore and Paper versions, the error from the console
if there is one, and the file you changed.

Related: [Installation](getting-started/installation.md), [Permissions](permissions.md)
