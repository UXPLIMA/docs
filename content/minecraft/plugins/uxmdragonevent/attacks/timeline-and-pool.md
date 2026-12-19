---
title: Timeline and pool
order: 153
description: How an event decides when which attack comes, with timeline steps tied to health, lives and time, a weighted pool of random attacks, and a worked example.
icon: list-ordered
---

The `attacks` section of an event file decides when the dragon attacks. Two lists work together:

| | Timeline | Pool |
|---|---|---|
| For | The big moments, the story of each life | Pressure between the big moments |
| Picks | Fixed: a step runs when its conditions are met | Random, by weight |
| Example | "At 65% health in life 1, a Black Hole" | "Every now and then a Void Beam, more often than a Darkness Veil" |

```yaml
attacks:
  enabled: true
  timeline-gap: 5
  timeline:
    - attack: mirror-dragons-normal
      life: 1
      at-health: 90
    - attack: meteor-shower-normal
      at-remaining: 120
      every: 30
  pool:
    enabled: true
    global-cooldown: 15
    entries:
      void-beam-normal:
        weight: 30
        cooldown: 20
        health-below: 90
```

Write the whole section: what you leave out inside `attacks` has no default, so a section with only
`enabled: true` runs no attacks.

## How the two work together

Once a second the event checks whether an attack should start:

1. While an attack runs, nothing else starts.
2. Within `timeline-gap` seconds after the last attack ended, no timeline step starts. If a step is waiting, nothing
   starts at all, so the step comes right after the gap. If none is waiting, the pool may pick.
3. Otherwise the first step of the timeline whose conditions are met runs, in the order of the list.
4. If no step is due, the pool picks, but only when `global-cooldown` seconds have passed since the last attack
   ended.

The timeline always goes before the pool. Attacks that cannot run now, such as Wing Shockwave while the dragon flies
high, are skipped and tried again on the next check.

## The timeline

```yaml
timeline-gap: 5
timeline:
  - attack: black-hole-normal
    life: 2
    at-health: 65
```

| Key | What it does |
|---|---|
| `attack` | The attack version. Required |
| `life` | Only in this life of the dragon, counted from 1. Without it, any life |
| `at-health` | When the dragon's health in the current life drops to this percentage or below, 1 to 100 |
| `at-remaining` | When this many seconds of the event are left, or fewer |
| `every` | Repeats every this many seconds, while the other conditions hold |
| `target`, `target-count` | Overrides the attack version's own for this step |

A step is due when all of its conditions hold. A step with none of `at-health`, `at-remaining` and `every` runs
once, as soon as it can.

| Step | Runs |
|---|---|
| With `at-health` | Once per life it applies to. With `life: 2`, once in life 2. Without `life`, once in every life |
| Without `at-health` and `every` | Once per event |
| With `every` | Again and again, `every` seconds apart. The first run comes when the other conditions first hold, if `every` seconds have passed since the dragon appeared |

A new life of the dragon cancels the running attack and makes every `at-health` step ready again for the new life.

If a step found nobody to attack, or was cut short before players saw it, it gets one more try later. A step with
`every` does not; it just comes again at its next time.

`timeline-gap` gives players a breather between two big moments. Without it, a dragon that drops from 70% to 40%
in one burst would fire three steps back to back.

## The pool

```yaml
pool:
  enabled: true
  global-cooldown: 15
  entries:
    void-beam-normal:
      weight: 30
      cooldown: 20
      health-below: 90
    darkness-veil-normal:
      weight: 10
      cooldown: 60
      lives: [2]
      health-below: 90
      health-above: 45
```

| Key | What it does |
|---|---|
| `enabled` | `false` turns the pool off; only the timeline runs |
| `global-cooldown` | Seconds after any attack before the pool picks again |
| `entries` | The attack versions the pool picks from, by name |

Each entry takes:

| Key | Default | What it does |
|---|---|---|
| `weight` | `1` | How likely it is picked, against the others. `0` turns the entry off |
| `cooldown` | `0` | Seconds before this entry can be picked again |
| `lives` | all | Only in these lives, such as `[1]` or `[2, 3]` |
| `health-below` | `100` | Only while the dragon's health is this percentage or lower |
| `health-above` | `0` | Only while the dragon's health is this percentage or higher |
| `remaining-above` | `0` | Only while more than this many seconds of the event are left. `0` means no limit |
| `target`, `target-count` | | Override the version's own |

Only entries whose conditions hold right now take part. The pool plans three different entries ahead, each picked
by weight from the entries not already planned. A higher weight comes sooner and more often, but weights are not
exact shares: with three entries or fewer, each is planned in turn.

The pool plans its next three picks ahead. `%dragonevent_next_attacks%` shows them, with the timeline steps that
are waiting before them. The plan is redone when the dragon starts a new life or conditions change.

## A worked example

`event-normal`, 10 minutes, two lives, `timeline-gap: 5`, `global-cooldown: 15`:

| Moment | What happens |
|---|---|
| The event starts | The dragon has full health. No step is due: the pool needs entries with `health-below: 90`, so nothing runs yet |
| Life 1 at 90% | Step: Mirror Dragons. The pool's Void Beam, Wing Shockwave and Phantom Dragon become possible |
| 15 seconds after it ends | The pool picks, for example a Void Beam |
| Life 1 at 65% | Step: Ender Shuffle, after the 5 second gap if an attack just ended |
| Life 1 at 45% and 35% | Steps: Void Beam, then Hatching Eggs |
| The dragon dies the first time | Life 2 starts. The running attack is cancelled |
| Life 2 at 90%, 65%, 45%, 35% | Steps: Phantom Dragon, Black Hole, Void Beam, Shadow Swarm. The pool adds Darkness Veil, Ender Shuffle and Hatching Eggs in this life |
| 2 minutes left | Step: Meteor Shower, again every 30 seconds until the end. The pool's own Meteor Shower stops, it has `remaining-above: 120` |

## Designing your own

| Tip | Why |
|---|---|
| Put every big moment at 35% health or above | A strong group takes the last third fast; a step at 10% may never come |
| One signature attack per life | Players remember "the life with the black hole" |
| Give rare, heavy attacks a long `cooldown` and a low `weight` | So they stay special |
| Use `health-below: 90` on pool entries | The opening seconds stay calm while players arrive |
| A finale with `at-remaining` and `every` | Raises the pressure when time runs out |
| Watch `%dragonevent_next_attacks%` on a test scoreboard | Shows what the event plans next |

To find a mistake, turn on the `ATTACK` debug category: the console then says why each attack did or did not run.
See [Settings](../config/settings.md#debug).
