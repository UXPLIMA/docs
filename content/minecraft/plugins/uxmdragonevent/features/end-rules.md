---
title: End rules
order: 136
description: The rules in each event file that decide what kind of fight happens in the event world, who they cover and the ones worth thinking about.
icon: scale
---

While an event runs, the plugin changes how the event world behaves. The rules are in the `end-rules` section of
each event file, so a hard event can allow what a relaxed one does not. Each rule is independent.

```yaml
end-rules:
  disablePvP: true
  disableDamage: false
  disableCrystalDamage: true
  keepInventory: true
  announceAdvancements: false
  showDeathMessages: false
  immediateRespawn: true
  generateStructures: false
  disableDragonEgg: true
  disablePickups: false
  disableBlockBreak: false
  disableItemDrop: false
  disableBrokenBlockDrops: false
  disableBlockPlace: false
  disableBreathPickup: false
  disablePotions: false
  disableElytra: false
  disableDragonDestroy: false
  disableCrystalDestroy: false
  disableEndermanGrief: false
```

## What the defaults mean

The bundled events make a **co-operative fight with a real risk**: players cannot hurt each other, but the dragon
and its attacks can hurt and kill them. They keep their items when they die, so a death costs time and the entry
price, not their gear.

## The rules

| Rule | When `true` | Covers |
|---|---|---|
| `disablePvP` | Players cannot hurt each other, arrows and other projectiles included | Everyone in the event world |
| `disableDamage` | Players take no damage at all: not from the dragon, attacks, falls or the void | Everyone in the event world |
| `disableCrystalDamage` | End crystal explosions do not hurt players | Everyone in the event world |
| `keepInventory` | Players keep their items and levels when they die | The event world |
| `announceAdvancements` | Advancements are announced in chat. `false` hides them | The event world |
| `showDeathMessages` | Death messages are shown. `false` hides them | The event world |
| `immediateRespawn` | Players skip the death screen | The event world |
| `generateStructures` | End cities generate in land the plugin generates. `false` keeps them out | The event world |
| `disableDragonEgg` | No dragon egg forms | The event world |
| `disablePickups` | Players cannot pick items up | Players in the event |
| `disableItemDrop` | Players cannot drop items | Players in the event |
| `disableBlockBreak` | Players cannot break blocks | Players in the event |
| `disableBrokenBlockDrops` | Blocks players break drop nothing | Players in the event |
| `disableBlockPlace` | Players cannot place blocks or empty any bucket | Players in the event |
| `disableBreathPickup` | Players cannot use glass bottles, so dragon's breath cannot be collected | Players in the event |
| `disablePotions` | Players cannot drink or throw potions | Players in the event |
| `disableElytra` | Players cannot glide with an elytra | Players in the event |
| `disableDragonDestroy` | The dragon does not break the blocks it flies through | The event world |
| `disableCrystalDestroy` | End crystal explosions do not break blocks | The event world |
| `disableEndermanGrief` | Endermen do not pick up or place blocks | The event world |

`announceAdvancements`, `showDeathMessages`, `immediateRespawn` and `generateStructures` read the other way round
from the `disable` rules: they are on when `true`.

"Everyone in the event world" includes staff watching without joining. The rules apply only while an event runs, except `disableDragonEgg`, which also applies between events in the
world the plugin uses for events.

## In the server's own End

An event with `custom-world.type: VANILLA` fights in your real End. The rules for players and the world above
apply there while the event runs. The game rules (`keepInventory`, `announceAdvancements`, `showDeathMessages`,
`immediateRespawn`) and `world-difficulty` are only set there with `apply-end-rules-to-vanilla-world: true` in
`config.yml`, and they stay after the event. See [the server's own End](worlds.md#the-servers-own-end).

## Rules worth thinking about

| Rule | Think about |
|---|---|
| `disableDragonEgg: true` | Three events a day would put three eggs a day into the economy, and the egg stops being a trophy within a week. Give it as a first-place reward instead, as the bundled rewards do |
| `disableDamage: true` | Nobody can die, so attacks become a show and the dragon's `damage-modifier` does nothing. Good for a relaxed event, not for the difficulty events |
| `keepInventory: false` | A death drops everything in the End, often over the void. Players will leave their best gear at home, or not come at all |
| `disablePvP: false` | Players can kill each other for a place in the ranking. A different event, turn it on deliberately |
| `disableBlockPlace` | Left off, players build up to reach the dragon, which is part of the vanilla fight. To stop only some blocks, use the [block list](player-rules.md) instead |
| `disableElytra: false` | Gives anyone with an elytra the flight that is otherwise a permission. Set it to `true` unless your arena allows for that |
| `disableDragonDestroy: false` | Lets the dragon carve up the arena. Harmless in a world made new before every event; not harmless in a VANILLA event, whose End is kept |
| `immediateRespawn: false` | Players see the death screen. With `rejoin-on-respawn: true` they come back after pressing respawn |

Damage, dying and the void are also on [Joining and leaving](joining.md#death-and-the-void). Blocks, items and
commands players may use are on [Blocks, items and commands](player-rules.md).

<Callout type="note" title="Attacks follow these rules too">

`disableDamage: true` keeps attacks from hurting anyone, and attacks never break blocks you protect with
`block-protection-radius`. The block-changing attacks still change the arena with `disableBlockBreak: true`,
because that rule is about players.

</Callout>
