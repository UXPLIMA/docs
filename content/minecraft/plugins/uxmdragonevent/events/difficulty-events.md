---
title: The difficulty events
order: 122
description: What happens in event-easy, event-normal, event-hard and event-hardcore, life by life, and the settings to tune each one.
icon: gauge
---

Four ready-made events in which the dragon uses special attacks. They only run when you schedule or start them:

```
/dragon start event-easy
```

Each one is a normal event file, so you can change anything in it, or copy it to make your own.

## Side by side

| | event-easy | event-normal | event-hard | event-hardcore |
|---|---|---|---|---|
| Name in game | The Trickster Dragon | Dragon of Mirrors | The Collapsing End | Wrath of the Void |
| Dragon | Vexgrim | Kryssar | Skarnoth | Nihlgoth |
| Length | 8 minutes | 10 minutes | 14 minutes | 15 minutes |
| Lives | 2 | 2 | 2 | 2 |
| Health | 200 + 450 per player | 200 + 750 per player | 200 + 900 per player | 200 + 1050 per player |
| Big moments per life | 3 | 4 | 5 | 6 |
| Rest after an attack (`timeline-gap`) | 6 s | 5 s | 4 s | 3 s |
| Pause between random attacks (`global-cooldown`) | 25 s | 15 s | 10 s | 5 s |
| Changes the arena's blocks | No | Meteor explosions only | Yes | Yes |
| Event boss bar | Green | Yellow | Red | Purple |

Everything else, such as the price, the rules and the rewards, is the same as in `default-event`: 500 to join,
damage on, items kept on death, dying takes the player out, `world-difficulty: EASY`.

| Event | What it is for |
|---|---|
| Easy | A show. The dragon turns invisible, swaps players around and drops eggs, and never breaks the arena. A fun first fight for everyone |
| Normal | Every mechanic once: copies of the dragon, eggs, a black hole, a shadow swarm. Bring armor and a bow |
| Hard | The arena changes: ground collapses, cages, corruption on the ground, smashed pillars. Stay together and keep moving |
| Hardcore | Every attack with barely a breather. Only for the best geared groups |

<Callout type="warning" title="Raise the server's health limit first">

The server caps the health of every creature, often at 1024 or 2048. Twenty players in `event-hard` ask for
200 + 900 x 20 = 18200 health. Without a higher limit the dragon gets the cap, the fight is over in a minute and
the console warns. Raise `attributes.overrides.minecraft:max_health.max` in `config/paper-global.yml` (Paper 26.4
and newer) or `settings.attribute.maxHealth.max` in `spigot.yml` (older versions), then restart.

</Callout>

## How they are built

Each dragon life has its own story: an opening surprise when it drops to about 90%, a signature attack in the
middle, and a climax. Every big moment comes by 35% of the dragon's health at the latest, so a strong group still
sees all of them. Between the big moments the pool throws in random attacks. In the last two minutes a meteor
shower comes back again and again.

The big moments are timeline steps tied to the dragon's health in one life (`life` and `at-health`); the random
attacks are pool entries. See [Timeline and pool](../attacks/timeline-and-pool.md).

## event-easy

| Life | At health | Attack |
|---|---|---|
| 1 | 90% | Phantom Dragon |
| 1 | 65% | Ender Shuffle |
| 1 | 35% | Hatching Eggs |
| 2 | 90% | Mirror Dragons |
| 2 | 65% | Darkness Veil |
| 2 | 35% | Shadow Swarm |
| Last 2 minutes | every 40 s | Meteor Shower |

| Random attack | Weight | Own cooldown | When |
|---|---|---|---|
| Void Beam | 30 | 30 s | Below 90% health |
| Meteor Shower | 20 | 40 s | Below 80%, not in the last 2 minutes |
| Darkness Veil | 10 | 90 s | Life 1, between 90% and 45% |
| Ender Shuffle | 10 | 75 s | Life 2, between 90% and 45% |
| Hatching Eggs | 8 | 90 s | Life 2, between 90% and 45% |

The easy meteors do not break blocks.

## event-normal

| Life | At health | Attack |
|---|---|---|
| 1 | 90% | Mirror Dragons |
| 1 | 65% | Ender Shuffle |
| 1 | 45% | Void Beam |
| 1 | 35% | Hatching Eggs |
| 2 | 90% | Phantom Dragon |
| 2 | 65% | Black Hole |
| 2 | 45% | Void Beam |
| 2 | 35% | Shadow Swarm |
| Last 2 minutes | every 30 s | Meteor Shower |

| Random attack | Weight | Own cooldown | When |
|---|---|---|---|
| Void Beam | 30 | 20 s | Below 90% |
| Wing Shockwave | 20 | 20 s | Below 90%, while the dragon is low |
| Meteor Shower | 20 | 30 s | Below 80%, not in the last 2 minutes |
| Darkness Veil | 10 | 60 s | Life 2, between 90% and 45% |
| Ender Shuffle | 8 | 60 s | Life 2, between 90% and 45% |
| Hatching Eggs | 6 | 90 s | Life 2, between 90% and 45% |
| Phantom Dragon | 6 | 90 s | Life 1, between 90% and 45% |
| Black Hole | 6 | 60 s | Life 1, between 60% and 45% |

## event-hard

| Life | At health | Attack |
|---|---|---|
| 1 | 92% | Mirror Dragons |
| 1 | 75% | Ground Collapse |
| 1 | 58% | Ender Shuffle |
| 1 | 45% | Void Beam |
| 1 | 35% | Ender Prison |
| 2 | 92% | Phantom Dragon |
| 2 | 75% | Void Corruption |
| 2 | 58% | Hatching Eggs |
| 2 | 45% | Void Beam |
| 2 | 35% | Shadow Swarm |
| Last 2 minutes | every 25 s | Meteor Shower |

| Random attack | Weight | Own cooldown | When |
|---|---|---|---|
| Void Beam | 30 | 15 s | Below 90% |
| Meteor Shower | 25 | 20 s | Below 90%, not in the last 2 minutes |
| Wing Shockwave | 20 | 15 s | Below 90%, while the dragon is low |
| Ender Shuffle | 12 | 45 s | Life 2, between 90% and 45% |
| Black Hole | 10 | 40 s | Between 60% and 45% |
| Pillar Smash | 8 | 60 s | Below 90% |
| Hatching Eggs | 6 | 75 s | Life 1, between 90% and 45% |
| Phantom Dragon | 6 | 75 s | Life 1, between 90% and 45% |

## event-hardcore

| Life | At health | Attack |
|---|---|---|
| 1 | 95% | Mirror Dragons |
| 1 | 82% | Void Corruption |
| 1 | 70% | Ender Shuffle |
| 1 | 57% | Black Hole |
| 1 | 45% | Void Beam |
| 1 | 35% | Ender Prison |
| 2 | 95% | Phantom Dragon |
| 2 | 82% | Ground Collapse |
| 2 | 70% | Hatching Eggs |
| 2 | 57% | Darkness Veil |
| 2 | 45% | Void Beam |
| 2 | 35% | Shadow Swarm |
| Last 2 minutes | every 20 s | Meteor Shower |

| Random attack | Weight | Own cooldown | When |
|---|---|---|---|
| Void Beam | 30 | 8 s | Below 93% |
| Meteor Shower | 25 | 12 s | Below 93%, not in the last 2 minutes |
| Wing Shockwave | 20 | 10 s | Below 93%, while the dragon is low |
| Ender Prison | 15 | 25 s | Life 2, between 93% and 45% |
| Ground Collapse | 10 | 30 s | Life 1, below 93% |
| Ender Shuffle | 10 | 40 s | Life 2, between 93% and 45% |
| Black Hole | 8 | 40 s | Life 2, between 50% and 45% |
| Pillar Smash | 8 | 45 s | Life 2, below 93% |
| Phantom Dragon | 6 | 60 s | Life 1, between 93% and 45% |
| Hatching Eggs | 6 | 60 s | Life 1, between 93% and 45% |

## Making one easier or harder

| To | Change |
|---|---|
| Give players more time | `settings.event-duration`. Keep about as much time per life as the bundled file, plus a minute or two to join |
| Make the dragon tougher or weaker | `dragon.health-modifier.health-per-player`. The console tells you how long each life lasted, see [Health](../features/the-dragon.md#health) |
| Give more rest | Raise `timeline-gap` and `pool.global-cooldown` |
| Fewer random attacks | Raise the entries' `cooldown`, or set `pool.enabled: false` for the big moments only |
| Softer or harder hits | `world-difficulty`. An attack's `damage` is its damage on `NORMAL`; on `EASY`, which these events use, it is half of that plus 1, on `HARD` one and a half times. Or change the `damage` of the attack versions |
| Keep the arena intact | Remove the block-changing attacks (Ground Collapse, Ender Prison, Void Corruption, Pillar Smash) and use meteor versions with `explode-blocks: false` |
| A third life | `dragon.required-kills: 3`, and add steps with `life: 3` to the timeline. Without them the third life only gets pool attacks and the last-minutes meteors |

The attack versions these events use (`void-beam-hard`, `meteor-shower-easy` and so on) are in the `attacks`
folder. Change a version there and every event that uses it changes. To change one event only, make a new
version with its own name and use that. See [Attack files](../attacks/attack-files.md).
