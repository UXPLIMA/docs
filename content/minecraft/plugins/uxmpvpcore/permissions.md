---
title: Permissions
order: 180
description: Every permission node, what players need, the bypass nodes and why ops escape most combat rules.
icon: key-round
---

uxmPVPCore declares none of its permissions to the server. So every node below, the player ones
included, belongs to ops and to nobody else until a permission plugin grants it. There is no
wildcard parent such as `uxmpvpcore.*` from the plugin; grant the nodes one by one, or use the
wildcard support of your permission plugin.

<Callout type="warning" title="Ops bypass the combat rules">

Because ops hold every node, they also hold every bypass node: for an op, commands, teleports,
flying, picking up and dropping items, item cooldowns and logging out are not stopped, and ops do not
glow. Test the combat rules with an account that is not op, or deny the bypass nodes to ops in your
permission plugin.

</Callout>

## What players need

A normal player group needs these to use the plugin's commands. Fighting itself needs no permission.

| Permission | Allows |
|---|---|
| `uxmpvpcore.statistic.use` | `/stats` and `/top` |
| `uxmpvpcore.statistic.others` | `/stats <player>` for an online player |
| `uxmpvpcore.statistic.offline` | `/stats <player>` for an offline player |
| `uxmpvpcore.battlelog.use` | `/battlelog`, and the view and share buttons in chat |
| `uxmpvpcore.combattag.use` | `/combattags` |
| `uxmpvpcore.beginnerguard.use` | `/beginner` and `/beginner cancel` |
| `uxmpvpcore.killmessage.use` | `/killmsgtoggle` |
| `uxmpvpcore.broadcast.use` | `/pvpbroadcasttoggle` |
| `uxmpvpcore.event.use` | `/event`, `/event list`, `/event next` |
| `uxmpvpcore.ffa.use` | `/ffa`, `/ffa join`, `/ffa leave` (FFA extension) |
| `uxmpvpcore.griefprevention.use` | `/expiredclaims` (GP Expiration extension) |

## Staff

| Permission | Allows |
|---|---|
| `uxmpvpcore.admin` | `/pvpcore` and `/pvpcore reload`. It does not include the other staff nodes |
| `uxmpvpcore.combattag.admin` | `/combattag untag` and `/combattag list`, and removing tags from the menu |
| `uxmpvpcore.beginnerguard.admin` | `/beginner give` |
| `uxmpvpcore.statistic.admin` | `/aps`, `/resetseason` and `/top cache` |
| `uxmpvpcore.battlelog.admin` | `/battlelog admin` |
| `uxmpvpcore.headdrop.admin` | `/headdrop` |
| `uxmpvpcore.killmessage.admin` | `/killmsgtest` |
| `uxmpvpcore.event.admin` | `/event gui`, `start`, `stop`, `reload` |
| `uxmpvpcore.ffa.admin` | `/ffa admin` (FFA extension) |
| `uxmpvpcore.blockregen.admin` | `/blockregen` (BlockRegen extension) |

## Bypass nodes

Each bypass is set in its module's file, and some work only when that file turns them on.

| Permission | Lets the player | Checked | File |
|---|---|---|---|
| `uxmpvpcore.bypass.combattag` | Never be tagged | Only with `useTagBypassPermission: true` (off) | `combattag/CombatTagSettings.yml` |
| `uxmpvpcore.bypass.glow` | Not glow while tagged | Always | `utils/Glow.yml` |
| `uxmpvpcore.bypass.teleport-prevent` | Teleport while tagged | With `useBypassPermission: true` (on) | `combattag/TeleportPrevent.yml` |
| `uxmpvpcore.bypass.fly` | Fly and glide while tagged | With `useBypassPermission: true` (on) | `combattag/FlyPrevent.yml` |
| `uxmpvpcore.bypass.commandPrevent` | Use every command while tagged | Always | `combattag/CommandPrevent.yml` |
| `uxmpvpcore.bypass.itemprevent` | Pick up and drop items while tagged | With `useBypassPermission: true` (on) | `combattag/ItemPrevent.yml` |
| `uxmpvpcore.bypass.buildprevent` | Build while tagged | Only with `useBypassPermission: true` (off) | `combattag/BuildPrevent.yml` |
| `uxmpvpcore.bypass.combatlog` | Log out while tagged without punishment | With `useBypassPermission: true` (on) | `combattag/CombatLogConfig.yml` |
| `uxmpvpcore.bypass.barrier` | Enter safe zones while tagged | Only with `useBypassPermission: true` (off) | `combattag/BarrierSettings.yml` |
| `uxmpvpcore.itemcooldown.bypass` | Use items with no cooldown | Always | `ItemCooldowns.yml` |
| `uxmpvpcore.blocklocker.bypass` | Ignore the BlockLocker rules of the extension | Only with `useBypassPermission: true` (off) | `extensions/BlockLocker.yml` |

Every node name can be changed in its file: the bypass ones are settings such as `bypassPermission`,
and the command ones are in each module's `commands.yml`. See
[Commands](commands.md#renaming-commands).

## Rank commands

Ranks of the rating system do not use permission nodes. A rank runs the commands you list for it
when a player reaches it, for example to give a LuckPerms group. See
[Statistics and Rating](features/statistics.md#ranks).

Related: [Commands](commands.md)
