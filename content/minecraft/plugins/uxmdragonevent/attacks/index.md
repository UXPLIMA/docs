---
title: Dragon attacks
order: 150
description: What the dragon's special attacks are, the 15 types at a glance, how to turn them on for an event and how to try one.
icon: zap
---

In an event with attacks, the dragon does more than fly and breathe. It fires beams, rains meteors, opens black
holes, hides among copies of itself, cages players, breaks the ground and more. Every attack is warned before it
hits: a red line, a circle on the ground, a title, a sound. Players who watch and move can dodge.

The four [difficulty events](../events/difficulty-events.md) use them. `default-event` has them off.

## How it fits together

| Part | Where | What it is |
|---|---|---|
| Attack type | Built into the plugin | What an attack does: `VOID_BEAM`, `METEOR_SHOWER` and so on |
| Attack version | A file in `attacks/` | One setup of a type, with a name such as `void-beam-hard`: its damage, size, timing and texts |
| Timeline | The event's `attacks` section | The big moments: which version comes at which health, life or time left |
| Pool | The event's `attacks` section | The random attacks between the big moments, with weights and cooldowns |

An event names the versions it uses; several events can use the same version.

## The 15 types

| Type | In short | Changes blocks |
|---|---|---|
| [Void Beam](attack-types.md#void-beam) | A beam fires where each target stood | No |
| [Meteor Shower](attack-types.md#meteor-shower) | Meteors fall on marks under the targets | With `explode-blocks: true` |
| [Black Hole](attack-types.md#black-hole) | A vortex pulls players in | No |
| [Wing Shockwave](attack-types.md#wing-shockwave) | A ring throws players away, only when the dragon is low | No |
| [Shadow Swarm](attack-types.md#shadow-swarm) | Waves of minions, the dragon cannot be hurt meanwhile | No |
| [Darkness Veil](attack-types.md#darkness-veil) | Darkness on the targets | No |
| [Mirror Dragons](attack-types.md#mirror-dragons) | Copies of the dragon fly around, a hit on a copy punishes | No |
| [Phantom Dragon](attack-types.md#phantom-dragon) | The dragon turns invisible | No |
| [Hatching Eggs](attack-types.md#hatching-eggs) | Eggs to break before they hatch | No |
| [Ender Shuffle](attack-types.md#ender-shuffle) | Players swap places | No |
| [Ground Collapse](attack-types.md#ground-collapse) | The ground under the targets caves in | Yes |
| [Ender Prison](attack-types.md#ender-prison) | A cage around each target | Yes |
| [Void Corruption](attack-types.md#void-corruption) | Corrupted ground hurts players standing on it | Yes |
| [Pillar Smash](attack-types.md#pillar-smash) | The dragon smashes the pillars and throws the debris | Yes |
| [Command](attack-types.md#command) | Runs your console commands, for skills of other plugins | No |

Attacks that change blocks never run in an event that fights in the server's own End.

## Turning attacks on

```yaml
attacks:
  enabled: true
```

In the event file. The section also holds the timeline and the pool; copy the whole section from a difficulty
event, because what you leave out inside it has no default. See [Timeline and pool](timeline-and-pool.md).

## Trying an attack

```
/dragon attack list
/dragon attack void-beam-hard
```

The first lists every version. The second runs one now in the running event, skipping the timeline, the pool and
their waits. It needs an event whose `attacks.enabled` is `true` and whose dragon is not a pinata. A running attack
is cancelled first. Join the event yourself to see it: players who can fly, creative mode included, are never
picked as targets unless they hold an admin command permission, so staff can test.

## The pages

| Page | Covers |
|---|---|
| [Attack files](attack-files.md) | The `attacks` folder, the keys every attack has, targets, reactions, your own versions |
| [Attack types](attack-types.md) | Every type, its options and the bundled versions |
| [Timeline and pool](timeline-and-pool.md) | Deciding when which attack comes |
| [Safety and performance](safety-and-performance.md) | What keeps attacks fair, and what keeps them light on the server |
