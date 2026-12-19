---
title: Scheduling
order: 132
description: The weekly schedule with an event per entry, its timezone, the monthly limit, skipped starts and how players see the next event.
icon: calendar-clock
---

Events can start by themselves at fixed times. The schedule is in `config.yml` and shared by all events; each
entry names the event it starts.

```yaml
auto-start:
  enabled: true
  max-per-month: 100
  timezone: 'GMT+3'
  vanilla-world-warning-minutes: [5, 1]
  schedule:
    - day: EVERYDAY
      time: "01:15"
      event: default-event
    - day: EVERYDAY
      time: "12:05"
      event: default-event
    - day: EVERYDAY
      time: "20:00"
      event: default-event
```

| Key | Effect |
|---|---|
| `enabled` | `false` turns every automatic start off. `/dragon start` still works |
| `max-per-month` | The most automatic starts in one calendar month |
| `timezone` | The timezone of the times below |
| `vanilla-world-warning-minutes` | Minutes before the automatic start of a VANILLA event when players in that End are warned |
| `schedule` | The list of starts |

## Schedule entries

| Key | Takes | Example |
|---|---|---|
| `day` | One day, a list of days, or `EVERYDAY` | `FRIDAY`, `[SATURDAY, SUNDAY]`, `EVERYDAY` |
| `time` | `"HH:mm"` or `"HH:mm:ss"`, 24 hour clock, in quotes | `"20:00"`, `"07:30:00"` |
| `event` | A file name in `events/` without `.yml`. Without it: `default-event` | `event-hard` |

Day names are `MONDAY` to `SUNDAY`. An entry with an unknown day, a wrong time or an event that does not exist is
skipped, and the console names it:

```
config.yml: auto-start.schedule[2]: unknown event 'event-hrad', the entry is skipped
```

### Examples

A normal event every evening and a hard one at the weekend:

```yaml
schedule:
  - day: EVERYDAY
    time: "20:00"
    event: default-event
  - day: [SATURDAY, SUNDAY]
    time: "17:00"
    event: event-hard
```

A different difficulty every weekday:

```yaml
schedule:
  - day: MONDAY
    time: "19:00"
    event: event-easy
  - day: WEDNESDAY
    time: "19:00"
    event: event-normal
  - day: FRIDAY
    time: "21:00"
    event: event-hardcore
```

Only one event runs at a time: of two entries at the same time on the same day, only one starts.

## The timezone

```yaml
auto-start:
  timezone: 'Europe/Berlin'
```

Takes a region name such as `Europe/Istanbul` or `America/New_York`, or an offset such as `GMT+3` or `UTC`.
Region names follow summer time, offsets do not.

<Callout type="warning" title="The bundled timezone is GMT+3">

Unless you change it, every time in the schedule is read as GMT+3. A server in Europe or America then starts its
events hours early or late. An empty or invalid value uses the server's own timezone, with a console warning for
an invalid one.

</Callout>

## When a start does not happen

| Situation | What happens |
|---|---|
| Another event runs or is starting | The start is skipped with a console warning. It does not wait |
| The event could not start, for example no lobby spawn | Console warning. It does not count toward `max-per-month` |
| The server was off or frozen at the time | A start more than one minute late is skipped. Missed starts are not made up |
| `max-per-month` is reached | No more automatic starts until the first day of next month |

Only starts that really started an event count toward `max-per-month`. The count and the last start are kept in
`autostart_data.yml`, so they survive restarts. Events started with `/dragon start` never count.

## Telling players when

| Placeholder | Shows |
|---|---|
| `%dragonevent_remaining%` | Time until the next automatic start, such as `2 hours 15 minutes 4 seconds` |
| `%dragonevent_next%` | Date and time of the next start, such as `24/12 20:00` |
| `%dragonevent_next_event%` | The `display-name` of the event that starts next |
| `%dragonevent_last%` | Date and time of the last automatic start |
| `%dragonevent_status%` | Between events: the next event and the time to it, in one block for a hologram |

When nothing is planned they show `none`, the `empty` message. The formats are in `config.yml`:

```yaml
settings:
  remaining-time-format: '<days> days <hours> hours <minutes> minutes <seconds> seconds'
  next-event-time-format: 'dd/MM HH:mm'
```

In `remaining-time-format` a unit that is `0` is left out together with the text after it. Hours, minutes and
seconds are what is left after the larger units: without `<days>`, a start 26 hours away reads `2 hours`, so keep
`<days>` in the format. `next-event-time-format` is a Java date pattern: `HH:mm` for the
time only, `EEEE HH:mm` for the weekday and time.

## Discord countdown

With the Discord bot on, the `timer` message is posted before each automatic start, at the minutes in
`notify-times` of `discord.yml` (30, 15, 5 and 1 by default). It is not posted while an event runs, and events
started by hand get none. See [Discord announcements](discord.md).

## VANILLA events

An event that uses the server's own End (`custom-world.type: VANILLA`) sends everyone in that End to the lobby
spawn when it starts. Before an automatic start of such an event, players in that End are told
`vanilla-world-event-soon` at the minutes in `vanilla-world-warning-minutes`. See
[the server's own End](worlds.md#the-servers-own-end).
