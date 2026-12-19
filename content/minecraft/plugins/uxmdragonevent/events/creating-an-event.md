---
title: Creating an event
order: 123
description: A new event from a copied file to its first scheduled run, with a worked example and how to tune the dragon's health.
icon: file-plus
---

This page builds a weekend event: a 12 minute fight with three dragon lives, a few attacks that do not break the
arena, and better rewards. The same steps work for any event.

## 1. Copy a file

Copy the bundled file closest to what you want and give it a new name:

```
plugins/uxmDragonEvent/events/event-normal.yml  ->  events/weekend-siege.yml
```

The file name is the event's name: `weekend-siege`. Use lower case letters, digits and dashes; the name is typed
exactly in commands and the schedule.

Always start from a whole file. A short file with only the keys you change works too, but a key you leave out
takes the bundled `default-event` value, and in the `attacks` section it takes no value at all. See
[Before you edit an event file](index.md#before-you-edit-an-event-file).

## 2. Name and description

```yaml
display-name: '<gold>Weekend Siege'
description:
  - '<gold>★★★☆ <white>Weekend <#7B8599>• <#C9D1DD>12 minutes'
  - '<#E5E9F0>Three lives, copies of the dragon and a black hole.'
  - '<#E5E9F0>Double rewards for the top three.'
```

The description appears in the start message and in `%dragonevent_status%`. Say how hard it is, how long it
takes and what to bring.

## 3. Length and lives

```yaml
settings:
  event-duration: 720

dragon:
  required-kills: 3
```

Give every life about the same time and keep a minute or two for players to arrive: the time runs from the
start, not from the first join. Three lives in 12 minutes is about three and a half minutes per life.

## 4. The dragon's health

```yaml
dragon:
  health: 200
  health-modifier:
    add-as-extra: true
    health-per-player: 600
```

With 15 players in the event the dragon has 200 + 600 x 15 = 9200 health, and the number follows the players
as they come and go. Raise the server's health limit above what you expect, see
[The dragon](../features/the-dragon.md#health).

To tune it, run the event and read the console after each life:

```
[uxmDragonEvent] events/weekend-siege.yml: life 1 lasted 142 s, at most 15 players
```

If a life lasted half of what you wanted, double `health-per-player`.

## 5. Attacks

```yaml
attacks:
  enabled: true
  block-protection-radius: 12
  void-rescue:
    enabled: true
    window: 10
  particle-density: 1.0
  particle-reduction-threshold: 20
  particles-per-player: 60
  crack-reduction-threshold: 50
  disable-in-pinata: true
  timeline-gap: 5
  timeline:
    - attack: mirror-dragons-normal
      life: 1
      at-health: 80
    - attack: black-hole-normal
      life: 2
      at-health: 60
    - attack: shadow-swarm-normal
      life: 3
      at-health: 50
    - attack: meteor-shower-easy
      at-remaining: 90
      every: 30
  pool:
    enabled: true
    global-cooldown: 20
    entries:
      void-beam-normal:
        weight: 30
        cooldown: 20
      wing-shockwave-normal:
        weight: 20
        cooldown: 20
      darkness-veil-normal:
        weight: 10
        cooldown: 60
        lives: [2, 3]
```

Write the whole section, as above. The names after `attack:` and under `entries:` are attack versions from the
`attacks` folder; `/dragon attack list` shows them all. `meteor-shower-easy` is used here because its meteors do
not break blocks. See [Timeline and pool](../attacks/timeline-and-pool.md).

## 6. Rewards

```yaml
rewards:
  used-rewards: STATIC
  static:
    each-last-hit:
      - 'eco give <player> 1000'
    final-last-hit:
      - 'eco give <player> 1000'
    event-end:
      places:
        1:
          - 'give <player> dragon_egg 1'
          - 'eco give <player> 5000'
        2:
          - 'eco give <player> 3000'
        3:
          - 'eco give <player> 2000'
      every-other-player:
        - 'eco give <player> 500'
```

The `end` message in `messages.yml` lists prizes as plain text and is the same for every event. Change it so it
fits all your events. See [Rewards](../features/rewards.md).

## 7. Load and test

```
/dragon reload
/dragon start weekend-siege
```

The console lists every mistake in the file: an unknown attack name, a wrong value, a timeline step without
`attack`. A step or entry with a mistake is skipped on its own; a value of the wrong kind outside `attacks`
skips the whole event, and `/dragon start weekend-siege` then answers `unknown-event`.

While it runs, try single attacks with `/dragon attack <attack>`, and watch
`%dragonevent_next_attacks%` on a scoreboard to see what the event plans next.

## 8. Schedule it

```yaml
auto-start:
  schedule:
    - day: [SATURDAY, SUNDAY]
      time: "18:00"
      event: weekend-siege
```

Run `/dragon reload` again. See [Scheduling](../features/scheduling.md).

## Checklist

| | |
|---|---|
| `display-name` and `description` changed | Otherwise players see the copied event's name |
| `event-duration` fits `required-kills` | About the same time per life, plus time to join |
| The health limit is high enough | The console warns when the dragon's health is capped |
| Every attack name exists | The console names unknown ones after `/dragon reload` |
| A timeline step for every life you want a story in | Lives without steps only get pool attacks |
| The end message fits | It is shared by all events |
| Your own map? | `custom-world` and `/dragon editworld <event>`, see [A custom event world](../getting-started/custom-world.md) |
