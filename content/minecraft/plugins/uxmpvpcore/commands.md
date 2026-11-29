---
title: Commands
order: 120
description: Every command of every module, with its permission, aliases and what it does, and how to rename them.
icon: terminal
---

Every module brings its own commands, and each command has a permission. Arguments in angle brackets
are required, those in round brackets optional. All permissions are for ops until you grant them; see
[Permissions](permissions.md).

## Players

| Command | Permission | What it does |
|---|---|---|
| `/stats (player)`, `/stat` | `uxmpvpcore.statistic.use` | Your statistics, or another player's |
| `/top (type) (page)`, `/leaderboard` | `uxmpvpcore.statistic.use` | A leaderboard. Without a type, the rating leaderboard |
| `/top types` | `uxmpvpcore.statistic.use` | The leaderboard types and their requirements |
| `/top help` | `uxmpvpcore.statistic.use` | The `/top` commands |
| `/battlelog (page)`, `/bl` | `uxmpvpcore.battlelog.use` | Opens the menu of recent battles |
| `/battlelog view <id or code>` | `uxmpvpcore.battlelog.use` | Opens one battle |
| `/battlelog share <code>` | `uxmpvpcore.battlelog.use` | Posts one of your own battles in chat, with a button others click to open it |
| `/battlelog player <player> (page)` | `uxmpvpcore.battlelog.use` | The battles of a player |
| `/battlelog recent (page)` | `uxmpvpcore.battlelog.use` | The most recent battles |
| `/battlelog stats (player)` | `uxmpvpcore.battlelog.use` | Kills, deaths and damage over the battles in the cache |
| `/combattags` | `uxmpvpcore.combattag.use` | A menu of the players in combat |
| `/beginner`, `/protection` | `uxmpvpcore.beginnerguard.use` | How long your new player protection lasts |
| `/beginner cancel` | `uxmpvpcore.beginnerguard.use` | Ends your protection at once, so you can fight |
| `/killmsgtoggle` | `uxmpvpcore.killmessage.use` | Turns kill messages off or on for you until you leave |
| `/pvpbroadcasttoggle` | `uxmpvpcore.broadcast.use` | Turns PvP broadcasts off or on for you until you leave |
| `/event`, `/event list`, `/event next` | `uxmpvpcore.event.use` | The scheduled events, and the next one |
| `/ffa`, `/ffa join` | `uxmpvpcore.ffa.use` | Joins the open FFA event. Needs the [FFA extension](extensions/ffa.md) |
| `/ffa leave` | `uxmpvpcore.ffa.use` | Leaves the FFA event |
| `/expiredclaims`, `/eclaims` | `uxmpvpcore.griefprevention.use` | Claims waiting to be deleted. Needs the [GP Expiration extension](extensions/gp-expiration.md) |

Seeing another player's statistics with `/stats <player>` also needs `uxmpvpcore.statistic.others`,
and an offline player's `uxmpvpcore.statistic.offline`.

## Staff

| Command | Permission | What it does |
|---|---|---|
| `/pvpcore`, `/pvpc` | `uxmpvpcore.admin` | Lists the subcommands |
| `/pvpcore reload <module>`, `rl` | `uxmpvpcore.admin` | Reads one module's files again |
| `/combattag list`, `/ct list` | `uxmpvpcore.combattag.admin` | A menu of the players in combat, where a click removes a tag |
| `/combattag untag <player>` | `uxmpvpcore.combattag.admin` | Removes a player's combat tag. Nothing is counted |
| `/beginner give <player> <minutes>` | `uxmpvpcore.beginnerguard.admin` | Gives an online player new player protection, replacing what they had |
| `/adminpvpstats`, `/aps` | `uxmpvpcore.statistic.admin` | Lists the subcommands |
| `/aps set <player> <stat> <value>` | `uxmpvpcore.statistic.admin` | Sets a statistic |
| `/aps add <player> <stat> <value>` | `uxmpvpcore.statistic.admin` | Adds to a statistic |
| `/aps remove <player> <stat> <value>` | `uxmpvpcore.statistic.admin` | Subtracts from a statistic |
| `/aps reset <player> (what)` | `uxmpvpcore.statistic.admin` | Resets one group of statistics, or all of them |
| `/aps view <player>` | `uxmpvpcore.statistic.admin` | Shows every statistic of a player |
| `/resetseason` | `uxmpvpcore.statistic.admin` | Ends the season: everyone's rating starts again |
| `/top cache stats` | `uxmpvpcore.statistic.admin` | How full the leaderboard cache is |
| `/top cache clear (type)` | `uxmpvpcore.statistic.admin` | Empties the leaderboard cache, of one type or all |
| `/top cache warmup` | `uxmpvpcore.statistic.admin` | Fills the leaderboard cache now |
| `/battlelog admin cache` | `uxmpvpcore.battlelog.admin` | How full the battle log cache is |
| `/battlelog admin clear` | `uxmpvpcore.battlelog.admin` | Empties the battle log cache |
| `/battlelog admin debug` | `uxmpvpcore.battlelog.admin` | Prints the battle log cache to the console |
| `/battlelog admin database (page)`, `db` | `uxmpvpcore.battlelog.admin` | Lists battles read from the database instead of the cache |
| `/headdrop give <player> (receiver)`, `/hd` | `uxmpvpcore.headdrop.admin` | Gives an online player's head, to you or to the receiver. A full inventory drops it |
| `/headdrop reload` | `uxmpvpcore.headdrop.admin` | Reads `HeadDropSettings.yml` again |
| `/killmsgtest (text)` | `uxmpvpcore.killmessage.admin` | Shows you a sample kill message |
| `/event gui` | `uxmpvpcore.event.admin` | The event management menu |
| `/event start <event>` | `uxmpvpcore.event.admin` | Starts an event now |
| `/event stop (event)` | `uxmpvpcore.event.admin` | Stops an event |
| `/event reload`, `rl` | `uxmpvpcore.event.admin` | Reads `EventManager.yml` again |

The extensions add their own staff commands: [FFA](extensions/ffa.md#commands),
[BlockRegen](extensions/blockregen.md#commands).

## pvpcore

`/pvpcore reload <module>` stops one module and starts it again with its files read anew. Tab
completion offers the module names; they are listed on [Configuration](config/#modules). If the module
cannot start again, the message says why and the console has the details.

```
/pvpcore reload CombatTag
/pvpcore reload AdvancedStatistic
```

Only the module you name is reloaded. Changing `CombatTagSettings.yml` needs `CombatTag`, and
changing `BarrierPunishments.yml` needs `BarrierPunishments`, not `Barrier`. `Database.yml` needs a
restart.

## aps

Statistics you can `set`, `add` and `remove`:

| Stat | Meaning |
|---|---|
| `rating` | Rating |
| `kills`, `deaths` | Kills and deaths |
| `wins`, `losses` | Fights won and lost |
| `streak`, `beststreak` | The current and the best kill streak |
| `dailykills`, `dailydeaths` | Today's kills and deaths |

`reset` takes `all` (the default), `rating`, `kills`, `deaths`, `wins`, `losses`, `streak`,
`dailystats` or `combat`.

## resetseason

`/resetseason` asks no question: it starts at once.

1. The top 10 of the rating leaderboard are written to the console.
2. Every player's statistics are saved to `plugins/uxmPVPCore/backups/stats_backup_<date>.json`.
3. Every player's rating goes back to `startingRating`, and peak rating, lowest rating, rating gained
   and rating lost are reset.
4. The leaderboard caches are emptied.

Kills, deaths, streaks and battle logs stay. See
[Statistics and Rating](features/statistics.md#seasons).

## Renaming commands

Each module keeps its commands in a `commands.yml`: `configs/core/commands.yml`,
`configs/combattag/commands.yml`, `configs/statistic/commands.yml` and so on. Every command there has
a name, aliases, a permission and a description. Change the name or the aliases to rename a command,
or the permission to use a node of your own, then reload the module or restart.

The usage lines and the help list are not in `commands.yml` but in the module's message file, under
`commands`.

Related: [Permissions](permissions.md), [Configuration](config/)
