---
title: Placeholders
order: 180
description: The running event, its attacks, the live damage ranking, the all-time leaderboards and the schedule, and how to write each one where.
icon: braces
---

## Two ways to write them

Every placeholder below can be written two ways, depending on where you use it:

| Where | How | Example |
|---|---|---|
| The plugin's own files: messages, event files, attack files, `discord.yml`, the dragon's name, the boss bar, reward lines | `<name>` | `<current_health>` |
| Any other plugin: scoreboards, holograms, tab lists, chat | `%dragonevent_name%`, through PlaceholderAPI | `%dragonevent_current_health%` |

The `<name>` form needs no other plugin. The `%dragonevent_name%` form needs PlaceholderAPI, which registers the
plugin's expansion by itself.

Inside the plugin's own files, `%...%` is left for PlaceholderAPI, so placeholders of other plugins work there
too. At every start the plugin rewrites `%dragonevent_name%` to `<name>` inside its own files, and
`%player_name%` to `<player>` inside event files. Scoreboards and holograms of other plugins keep using
`%dragonevent_name%`.

Other plugins get coloured values with `&` colour codes. Hex colours become the nearest of the 16 chat colours,
and the receiving plugin must translate `&` codes, as most scoreboard and hologram plugins do.

## The event

| Placeholder | Value while an event runs | Value between events |
|---|---|---|
| `event` | The running event's `display-name` | The `display-name` of `default-event` |
| `description` | The running event's `description` | Empty |
| `status` | The `status-active` message | The `status-idle` message |
| `remaining_game` | Time left in the event, as `9:41` or `1:02:05` | `0:00` |
| `current_health` | The dragon's health right now, such as `1847.5` | The `dragon.health` of `default-event` |
| `health` | The same as `current_health` | The same as `current_health` |
| `rebirths` | The dragon's lives left, this one included | Empty |
| `rebirth_hearts` | One heart for every life left, such as `❣❣` | Empty |
| `required_kills` | How many lives the dragon started with | The `required-kills` of `default-event` |
| `players` | Players in the event, those waiting to respawn included | `0` |

`status` is the one to put on a hologram at spawn: between events it shows the next event and the time to it,
during an event its name, the time left, the players and the description. Its two looks are messages in
`messages.yml`, `status-active` and `status-idle`; see [Messages](config/messages.md).

`rebirths` counts down: with `required-kills: 2` it is `2` during the first life and `1` during the last.

## Attacks

Each attack has two names: `name`, plain text such as `Void Beam`, and `display-name`, coloured MiniMessage for
scoreboards. Placeholders ending in `_display` give the coloured one.

| Placeholder | Value |
|---|---|
| `current_attack`, `current_attack_display` | The attack running now. Empty between attacks |
| `current_attack_remaining` | Seconds left of the running attack, warning included. Empty between attacks |
| `last_attack`, `last_attack_display` | The attack that ran last |
| `next_attacks`, `next_attacks_display` | The next attacks the event has lined up, up to three, separated by commas |
| `next_attack_1` to `next_attack_3`, and the same with `_display` | One of the next attacks |

All of them are empty between events and in an event without attacks. The next attacks are a forecast: a
timeline step that becomes due, the dragon losing a life or a forced attack can change them. See
[Timeline and pool](attacks/timeline-and-pool.md).

## The damage ranking of the running event

| Placeholder | Value |
|---|---|
| `top_name_1`, `top_name_2`, ... | The player at that place, by damage dealt in this event |
| `top_damage_1`, `top_damage_2`, ... | Their damage, such as `512.75` |

Any place number works. A place nobody holds, and every place between events, shows the
`leaderboard-empty-entry` message, a grey dash by default. The ranking is updated every second.

The end messages use `<top_name_1>` to `<top_name_10>` and `<top_damage_1>` to `<top_damage_10>` to show the
final ranking.

## The all-time leaderboards

```
leaderboard_<board>_<name|value>_<place>
```

| Board | Ranks players by |
|---|---|
| `damage` | All damage ever dealt to event dragons |
| `kill` | Killing blows, one for every life of a dragon |
| `win` | Events they were in when the dragon died for the last time |

| Example | Value |
|---|---|
| `leaderboard_damage_name_1` | The name of the player with the most damage |
| `leaderboard_damage_value_1` | Their damage, with up to two decimals |
| `leaderboard_kill_name_3` | Third place by killing blows |
| `leaderboard_win_value_10` | The wins of tenth place, as a whole number |

An empty place shows `leaderboard-empty-entry`. The boards are rebuilt on start, after every event, on reload
and with `/dragon refresh`. See [Statistics and leaderboards](features/leaderboards.md).

## The schedule

| Placeholder | Value |
|---|---|
| `remaining` | Time until the next automatic start, in `settings.remaining-time-format` |
| `next` | The date and time of the next automatic start, in `settings.next-event-time-format` |
| `next_event` | The `display-name` of the event that starts next |
| `last` | The date and time of the last automatic start that really started an event |

When nothing is planned (the schedule is off, empty, or the month's limit is reached) these show the `empty`
message, `none` by default. Events started with `/dragon start` are not part of the schedule.

```yaml
settings:
  remaining-time-format: '<days> days <hours> hours <minutes> minutes <seconds> seconds'
  next-event-time-format: 'dd/MM HH:mm'
```

In `remaining-time-format`, a unit that is `0` is left out together with the text after it, up to the next
unit: 2 hours and 5 seconds read `2 hours 5 seconds`. Hours, minutes and seconds are what is left after the
larger units, so keep `<days>` in the format: without it, 26 hours read `2 hours`. `next-event-time-format` is a Java date pattern: `dd/MM
HH:mm` gives `24/12 20:00`, `EEEE HH:mm` gives `Thursday 20:00`. Both use the timezone of `auto-start.timezone`.
See [Scheduling](features/scheduling.md).

## Placeholders only some texts have

| Text | Extra placeholders |
|---|---|
| Reward lines | `<player>`, the player who gets the reward |
| `titles.respawn` | `<times>`, the lives the dragon has left |
| The `start` message | `<event>` and `<description>` |
| Attack `message` and `title` | `<target>`, `<target_count>`, `<attack>` |
| Attack reactions (`penalty`, `on-break`, `after-swap`) | `<player>`, `<attack>` |
| `COMMAND` attacks | `<target>`, `<target_x>`, `<target_y>`, `<target_z>`, `<dragon_x>`, `<dragon_y>`, `<dragon_z>`, `<world>` |
| The Discord `timer` embed | `<event>` and `<timestamp>` |
