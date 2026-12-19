---
title: Leaderboards and statistics
order: 139
description: The live damage ranking of the running event, the all-time leaderboards, player statistics and when each updates.
icon: trophy
---

There are two kinds of leaderboard, and they answer different questions.

| | The event ranking | All-time leaderboards |
|---|---|---|
| Ranks | Damage in the running event | Total damage, killing blows or wins, over all events |
| Who | Players in the event right now | Every player who ever took part |
| Decides | The place rewards and the end message | Nothing, it is for display |
| Updates | Every second | At an event end, `/dragon refresh` and `/dragon reload` |

## The event ranking

```
%dragonevent_top_name_1%      the name in first place
%dragonevent_top_damage_1%    their damage
```

| | |
|---|---|
| Who is in it | Every player in the event, also one with no damage yet |
| A player who leaves | Drops out. With `keep-stats-on-leave: true` they come back with their damage when they rejoin |
| A place nobody holds | Shows the `leaderboard-empty-entry` message, a grey dash by default, so a scoreboard with three lines keeps three lines when only two people joined |
| No event running | Every place shows that dash |

Damage counts only what the dragon really lost: the killing blow of a life counts the health that was left, not the
whole hit.

## All-time leaderboards

```
%dragonevent_leaderboard_<board>_<field>_<place>%
```

| Board | Ranks by |
|---|---|
| `damage` | Total damage dealt to event dragons |
| `kill` | Killing blows, one per dragon life |
| `win` | Events in which the player was in the event when the dragon died for the last time |

`<field>` is `name` or `value`, and `<place>` counts from 1:

```
%dragonevent_leaderboard_damage_name_1%
%dragonevent_leaderboard_damage_value_1%
%dragonevent_leaderboard_kill_name_3%
%dragonevent_leaderboard_win_value_1%
```

Damage is shown with up to two decimals, killing blows and wins as whole numbers. Deaths and losses are counted and
shown in `/dragon stats`, but not ranked: a death leaderboard would reward the wrong thing.

Every player who ever took part is on every board, also with a value of 0. Once five players have played,
`%dragonevent_leaderboard_kill_name_5%` shows a name even if that player has no kills.

A win goes to everyone in the event at the kill, also a player who did no damage. Use the damage board for a
"best fighter" hologram.

## Player statistics

| Statistic | Counts |
|---|---|
| Damage | All damage dealt to event dragons |
| Dragon kills | Killing blows, one for every life |
| Deaths | Deaths while in an event |
| Wins | Events ended by a kill while they were in it |
| Losses | Events that ran out of time while they were in it |

A player sees their own with `/dragon stats`. Events stopped by staff, a reload or a server stop count neither as
a win nor a loss. There are no placeholders for one player's own statistics.

## When they update

The all-time leaderboards are built from the statistics in memory, so a finished event shows on them right away.
They are rebuilt when an event ends, on `/dragon refresh`, on `/dragon reload` and when the server starts. After
editing `data/stats.yml` by hand, run `/dragon reload` and then the boards show the edit.

## Storage

`data/stats.yml` is the whole store: every statistic and every all-time leaderboard comes from that one file. There
is no database option. See [Data files](../config/data-files.md#datastatsyml).
