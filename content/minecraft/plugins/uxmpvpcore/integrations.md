---
title: Integrations
order: 185
description: The plugins uxmPVPCore works with, and what each one adds.
icon: plug
---

uxmPVPCore finds the plugins below on its own when they are installed; nothing needs to be turned
on. The console names each hook it loads at start.

| Plugin | Required | Adds |
|---|---|---|
| PacketEvents | Yes | The glow on tagged players, the barrier's glass wall, catching elytra take-offs early |
| WorldGuard | No | [Safe zones](#safe-zones), the `combat-tag` and `beginner-protection` flags, and the [FFA](extensions/ffa.md) arena |
| GriefPrevention | No | Safe zones; needed by [BlockLocker](extensions/blocklocker.md) and [GP Expiration](extensions/gp-expiration.md) |
| uxmClaims | No | Safe zones |
| BetterTeams, TulparClan | No | [Teams](#teams) |
| PlaceholderAPI | No | [Placeholders](placeholders.md#placeholderapi) for other plugins, and PlaceholderAPI inside messages |
| Vault | No | Money rewards in [BlockRegen](extensions/blockregen.md#rewards) |
| BlockLocker | No | Needed by the [BlockLocker](extensions/blocklocker.md) extension |
| Floodgate | No | Recognises Bedrock players |

## Safe zones

A safe zone is a place where PvP is off. Each installed plugin is asked, and if any one says PvP is off,
the place is a safe zone:

| Plugin | Safe zone |
|---|---|
| WorldGuard | A region with `pvp` set to `deny` |
| GriefPrevention | Inside a claim |
| uxmClaims | Inside a claim |

Safe zones matter to the [barrier](features/barrier.md), which keeps tagged players out of them. To
leave one plugin out, put it in `disabledHooks` in [hooks.yml](config/core-and-hooks.md#hooksyml).

Hits inside a safe zone are stopped by the protection plugin itself, so they tag nobody.

## WorldGuard flags

| Flag | Set to `deny` |
|---|---|
| `combat-tag` | Players in the region are not tagged |
| `beginner-protection` | Beginner protection does not apply in the region |

```
/rg flag spawn combat-tag deny
/rg flag arena beginner-protection deny
```

## Teams

With BetterTeams or TulparClan, uxmPVPCore knows who is a teammate, an ally or an enemy. `provider`
in `TeamIntegration.yml` picks one, or `auto` takes the one installed.

| Uses | Effect |
|---|---|
| Glow | Teammates glow blue, allies light purple, enemies red, for each viewer |
| Statistics | Kills between teammates or allies count nothing |
| Head drops | Teammates and allies drop no heads for each other |

See [Statistics and Rating](features/statistics.md#teams) for the settings.

## Discord

The rating module posts kills to a Discord channel through a webhook; no Discord plugin is needed. See
[Discord log](features/statistics.md#discord-log).

## Commands of other plugins

Rank changes, event rewards, combat log punishments, FFA wins and BlockRegen rewards run console
commands, so any plugin with commands can give the rewards: economy, crates, LuckPerms groups, bans.

Related: [Installation](getting-started/installation.md#requirements), [Placeholders](placeholders.md)
