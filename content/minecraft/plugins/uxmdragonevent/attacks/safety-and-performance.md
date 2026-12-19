---
title: Safety and performance
order: 154
description: What keeps attacks fair, from can-kill and void rescue to protected blocks, and the settings that keep their particles and block changes light for big events.
icon: shield-check
---

Attacks are meant to be dodged, not to wipe out a group or the server. This page lists what protects players, the
arena and the server, and the settings for each.

## Protecting players

| Protection | What it does | Set by |
|---|---|---|
| `can-kill: false` | An attack never takes a player below half a heart | Each attack version |
| Void rescue | A player an attack knocks into the void is sent back to the event spawn, unhurt | `attacks.void-rescue` |
| Fall shield | After an Ender Shuffle, the first fall damage within 10 seconds is cancelled | Ender Shuffle with `can-kill: false` |
| Safe collapses | Ground Collapse with `can-kill: false` only caves in where solid blocks are below, so no hole reaches the void | Ground Collapse |
| Safe swaps | Ender Shuffle never sends anyone to a place over the void; the first player spawn is used instead | Always |
| Warnings | Every attack shows where it will hit before it does | `telegraph` |
| Flying players | Are not targets, so the attacks that move players do not drop them from the sky. Staff with an admin command permission are the exception | Always |
| `disableDamage` | Attacks hurt nobody | `end-rules.disableDamage` |

All bundled versions have `can-kill: false`. Other damage still kills: the dragon's own hits, falls a player takes on
their own, and the creatures an attack leaves behind.

### Void rescue

```yaml
attacks:
  void-rescue:
    enabled: true
    window: 10
```

| Key | What it does |
|---|---|
| `enabled` | Turns the rescue on |
| `window` | Seconds after an attack's hit in which a fall into the void counts as caused by it |

A player who walks off the edge on their own is not rescued. The rule for them is on
[Joining and leaving](../features/joining.md#death-and-the-void).

## Protecting the arena

| Protection | What it does |
|---|---|
| `block-protection-radius` | No attack changes a block within this many blocks of a player spawn or the dragon spawn, measured across the ground at any height. `12` by default |
| Untouchable blocks | Bedrock, barriers, end portals and their frames, end gateways, the dragon egg, and blocks like chests and signs are never changed |
| No drops | Blocks attacks break or throw never drop items. Blocks they place drop nothing either, unless `block-drops: true` |
| No pistons | Blocks attacks placed cannot be pushed by pistons |
| No explosion damage to players | Explosions of attacks break blocks but hurt nobody; the attack's own `damage` does |
| Never in the server's End | Block-changing attacks do not run in a VANILLA event, and meteors there do not explode |
| A fresh world | The generated world and the copy of your map are made again before the next event, so every change is gone |

Keep spots players arrive at and the dragon spawn inside the protection, and your arena's important builds too, or
set a bigger radius.

## Attack creatures

| | |
|---|---|
| Minions, copies, eggs | Removed when their attack ends |
| Creatures hatched from eggs | Stay until the event ends |
| After a crash | Creatures left behind by a running attack are removed when the server starts again |
| Their drops | None. They never change blocks either: no silverfish in stone, no enderman taking blocks |
| The dragon | Is never hurt by an attack or its creatures |

## Performance

Attacks draw many particles, and a hundred players watching a meteor shower each receive every particle near them.
These settings in the event's `attacks` section keep that in check:

```yaml
attacks:
  particle-density: 1.0
  particle-reduction-threshold: 20
  particles-per-player: 60
  crack-reduction-threshold: 50
```

| Key | What it does |
|---|---|
| `particle-density` | Multiplies every attack's particles. `0.5` halves them |
| `particle-reduction-threshold` | Above this many targets, each effect draws fewer particles, so the total stays about the same. `0` turns it off |
| `particles-per-player` | Most attack particles one player receives in a tick. Over it, every effect thins out evenly. `0` means no limit |
| `crack-reduction-threshold` | Above this many targets, Ground Collapse shows fewer cracks for each. `0` turns it off |

| Built in | |
|---|---|
| Block changes | At most 48 per tick, spread over the following ticks. A large Ground Collapse takes a moment to finish |
| Falling blocks | Ground Collapse stops at `max-falling-blocks`; blocks over it vanish without falling |
| Minions | Shadow Swarm stops at `max-minions` |
| Eggs | Hatching Eggs stops at `max-eggs` |

For an event with many players, lower `particle-density` to `0.6` or `0.7` and keep `particles-per-player` on. If
you want to see how much Ground Collapse sends, turn on the `PERFORMANCE` debug category: it reports the crack
updates of each collapse. See [Settings](../config/settings.md#debug).
