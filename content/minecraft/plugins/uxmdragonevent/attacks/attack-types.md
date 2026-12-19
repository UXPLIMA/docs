---
title: Attack types
order: 152
description: Every attack type, what players see and must do, its options with their defaults, and the values of the bundled versions.
icon: swords
---

Each type below lists what players see, what they must do, its own options, and the values of the bundled
versions. The keys every attack has, such as `damage`, `telegraph` and `target`, are on
[Attack files](attack-files.md#keys-every-attack-has). All bundled versions have `can-kill: false`.

| Type | Changes blocks | Hits | Condition |
|---|---|---|---|
| Void Beam | No | Anyone in the event standing in a beam | |
| Meteor Shower | With `explode-blocks: true` | Anyone in the event near a landing meteor | |
| Black Hole | No | Targets near its centre | |
| Wing Shockwave | No | Targets the ring passes | The dragon sits on the portal or flies at most 8 blocks above the ground |
| Shadow Swarm | No | Players the minions reach | |
| Darkness Veil | No | The targets | |
| Mirror Dragons | No | Players who hit a copy | |
| Phantom Dragon | No | Nobody | Does not run with a model plugin |
| Hatching Eggs | No | The creatures do | |
| Ender Shuffle | No | Nobody | Needs two players in the event |
| Ground Collapse | Yes | Fall damage | |
| Ender Prison | Yes | Nobody | |
| Void Corruption | Yes | Players on corrupted blocks | |
| Pillar Smash | Yes | Anyone in the event near landing debris | Needs a pillar near a target |
| Command | No | What your commands do | |

## Void Beam

The dragon aims a red line at each target, then fires a beam at where they stood. The beam turns after them while
it fires. Blocks between the dragon and a player stop it. Players move out of the line or hide behind blocks.

| Option | Default | What it does |
|---|---|---|
| `width` | | Players within this many blocks of the beam are hit |
| `follow-targets` | `true` | The beam turns after its target while it fires |
| `follow-speed` | `4` | Blocks per second it turns after its target. A sprinting player runs about 5.6 |

Damage is dealt every half second while a player is in a beam, once even when they stand in several.

| Version | damage | telegraph | duration | width | follow-speed |
|---|---|---|---|---|---|
| `void-beam-easy` | 2 | 3 | 1.5 | 1.5 | 3 |
| `void-beam-normal` | 3 | 2 | 2 | 1.5 | 4 |
| `void-beam-hard` | 4 | 2 | 2 | 1.5 | 5 |
| `void-beam-hardcore` | 5 | 1 | 3 | 2 | 6 |

## Meteor Shower

A mark appears on the ground under each target, then meteors fall on the marks. Players run out of the marks.

| Option | Default | What it does |
|---|---|---|
| `radius` | | Size of a mark: meteors land up to half of it from its middle and hurt this far around where they land. The warning circle shows 1.5 times this |
| `meteors-per-target` | `3` | Meteors per mark |
| `explode-blocks` | `true` | Each meteor explodes like TNT where it lands, without fire or drops |
| `explosion-power` | `4` | Explosion power, TNT is 4 |
| `follow-targets` | `true` | The marks and the meteors move after their target |
| `follow-speed` | `4` | Blocks per second they move after the target |

`damage` is the damage where a meteor lands, less further away and none at `radius`. The explosion itself hurts
nobody. Explosions never happen near the spawns, and in the server's own End the meteors only hurt.

| Version | damage | telegraph | meteors-per-target | explode-blocks | explosion-power | follow-speed |
|---|---|---|---|---|---|---|
| `meteor-shower-easy` | 5 | 3 | 2 | `false` | 3 | 3 |
| `meteor-shower-normal` | 8 | 2.5 | 3 | `true` | 3.5 | 4 |
| `meteor-shower-hard` | 9 | 2.5 | 3 | `true` | 4.5 | 5 |
| `meteor-shower-hardcore` | 10 | 1.5 | 5 | `true` | 5.5 | 6 |

All have `radius: 4`.

## Black Hole

A vortex opens above the dragon's spawn and pulls players around it towards its centre. Players near the centre take
damage every second. Sprinting away escapes a weak pull.

| Option | What it does |
|---|---|
| `radius` | Players this many blocks from the centre are pulled |
| `inner-radius` | Players this many blocks from the centre take damage |
| `pull-strength` | How hard players at the edge are pulled, every tenth of a second. `0.1` makes walking away hard, `0.3` drags players to the centre |
| `center-pull-multiplier` | The pull grows towards the centre, up to `pull-strength` times this |

| Version | damage | duration | pull-strength |
|---|---|---|---|
| `black-hole-normal` | 2 | 6 | 0.1 |
| `black-hole-hard` | 2 | 6 | 0.12 |
| `black-hole-hardcore` | 3 | 8 | 0.14 |

All have `radius: 12`, `inner-radius: 3`, `center-pull-multiplier: 3`.

## Wing Shockwave

A ring spreads from the dragon and throws the players it passes away and up. It only runs while the dragon sits on
the portal or flies at most 8 blocks above the ground, except when forced with `/dragon attack`.

| Option | What it does |
|---|---|
| `radius` | How far the ring reaches |
| `knockback` | How hard players are thrown away |
| `knockup` | How hard players are thrown up |

`duration` is the time the ring needs to reach `radius`.

| Version | damage | radius | knockback | knockup |
|---|---|---|---|---|
| `wing-shockwave-normal` | 4 | 14 | 1.6 | 0.6 |
| `wing-shockwave-hard` | 5 | 14 | 1.6 | 0.6 |
| `wing-shockwave-hardcore` | 6 | 14 | 2.0 | 0.6 |

## Shadow Swarm

Waves of minions spawn around the targets. With `dragon-invulnerable: true` the dragon cannot be hurt while they
are out, so players fight the swarm first. The minions vanish when the attack ends.

| Option | Default | What it does |
|---|---|---|
| `waves` | | Number of waves, spread over `duration` |
| `per-wave` | `2` | Minions per target in each wave |
| `max-minions` | | Most minions of the whole attack. `0` means no limit |
| `max-damage-multiplier` | | When the limit leaves minions out, the others hit harder by the same share, at most this many times |
| `minion-type` | `ENDERMITE` | `ENDERMITE` or `ENDERMAN`. Any other value becomes `ENDERMITE` |
| `minion-health` | `0` | The minions' health. `0` keeps their normal health |
| `dragon-invulnerable` | | `true`: hits on the dragon do nothing while the swarm is out |
| `bar-color` | | The event boss bar's colour during the attack |

| Version | duration | waves | per-wave | max-minions | minion-type |
|---|---|---|---|---|---|
| `shadow-swarm-easy` | 10 | 2 | 1 | 80 | `ENDERMITE` |
| `shadow-swarm-normal` | 15 | 3 | 2 | 150 | `ENDERMITE` |
| `shadow-swarm-hard` | 15 | 3 | 3 | 150 | `ENDERMITE` |
| `shadow-swarm-hardcore` | 15 | 4 | 3 | 150 | `ENDERMAN` |

## Darkness Veil

The targets get the Darkness effect for `duration`. The fight goes on in the dark.

| Option | What it does |
|---|---|
| `blindness` | `true` also blinds the targets |

`damage` is dealt once when the darkness starts.

| Version | duration | blindness |
|---|---|---|
| `darkness-veil-easy` | 5 | `false` |
| `darkness-veil-normal` | 8 | `false` |
| `darkness-veil-hardcore` | 8 | `true` |

## Mirror Dragons

Copies of the dragon appear on a circle around the dragon spawn and fly around on their own. They look alike;
players have to find the real one. A hit on a copy gives the `penalty` and never hurts the dragon. When the attack
ends the copies explode where they are.

| Option | Default | What it does |
|---|---|---|
| `count` | `3` | How many copies |
| `vanilla-behaviour` | | `true`: the copies dive, shoot and land like a vanilla dragon. `false`: they only circle |
| `vanilla-damage` | | `true`: what the copies do hurts players like the event's dragon |
| `immortal` | | `true`: hits never break a copy |
| `hits-to-shatter` | | Hits that break a copy when `immortal` is `false` |
| `max-distance` | | Blocks from the dragon spawn a copy may fly before it is brought back, at least 50 |
| `penalty` | | A [reaction](attack-files.md#reactions) for the player who hits a copy, plus `cooldown` (seconds before the same player is punished again, default 1.5) and `knockback` (push away from the copy, default 0) |

| Version | duration | count | vanilla-behaviour | penalty |
|---|---|---|---|---|
| `mirror-dragons-easy` | 12 | 2 | `false` | Slowness, knockback 0.6 |
| `mirror-dragons-normal` | 18 | 3 | `false` | Blindness and Slowness II, knockback 1.0 |
| `mirror-dragons-hard` | 20 | 4 | `false` | Blindness and Slowness III, knockback 1.4 |
| `mirror-dragons-hardcore` | 15 | 5 | `true` | Blindness, Slowness III and Weakness, knockback 1.8 |

All are `immortal: true`, `vanilla-damage: false`, `max-distance: 100`.

## Phantom Dragon

The dragon turns invisible: only a trail of smoke along its body and its glowing eyes show where it is, and its
wing beats are heard. Players cannot hit it in melee while it is hidden; arrows and tridents still hit.

| Option | What it does |
|---|---|
| `flap-sound` | Seconds between the wing sounds, at least 0.05 |

With a model the dragon would stay visible, so this attack does not run when the running event's own
`dragon.custom-model.model-plugin` is not `DEFAULT`. The model itself comes from `default-event`, see
[Custom models](../features/the-dragon.md#custom-models): keep the setting the same in every event, or this check
and the dragon you see disagree.

| Version | duration |
|---|---|
| `phantom-dragon-easy` | 8 |
| `phantom-dragon-normal` | 10 |
| `phantom-dragon-hard` | 14 |
| `phantom-dragon-hardcore` | 12 |

## Hatching Eggs

The dragon lays shaking eggs around the targets. A player who breaks one gets the `on-break` reaction. Every egg
still there when `duration` ends hatches a creature from the `hatch` list. Eggs land only on solid ground, never
over the void or on obsidian, bedrock or iron bars, and drop nothing. A bad spot is tried again a few blocks away,
so an egg can land a little beyond `egg-radius`, and on a small island fewer eggs may appear.

| Option | Default | What it does |
|---|---|---|
| `eggs-per-target` | | Eggs laid around every target |
| `max-eggs` | `12` | Most eggs of the whole attack |
| `egg-radius` | | Eggs land within this many blocks of the middle of the targets |
| `egg-spacing` | | No egg has more than one other egg closer than this |
| `hits-to-break` | | Hits a player needs to break an egg |
| `hatch` | `ENDERMITE` | Creatures an unbroken egg can hatch, one picked at random. Names of the game |
| `on-break` | | A [reaction](attack-files.md#reactions) for the player who breaks an egg |

The creatures stay until the event ends.

| Version | duration | eggs-per-target | hits-to-break | hatch |
|---|---|---|---|---|
| `hatching-eggs-easy` | 10 | 1 | 1 | Endermite |
| `hatching-eggs-normal` | 8 | 1 | 1 | Endermite, silverfish |
| `hatching-eggs-hard` | 7 | 2 | 2 | Endermite, silverfish, vex |
| `hatching-eggs-hardcore` | 6 | 2 | 2 | Endermite, vex, phantom |

## Ender Shuffle

The targets swap places with each other; nobody keeps their place. A single target swaps with another player in
the event. A place over the void is replaced by the event's first
player spawn, or the world spawn, so nobody is sent into the void. With `can-kill: false`, the first fall damage a swapped player takes in the
next 10 seconds is cancelled.

| Option | Default | What it does |
|---|---|---|
| `rounds` | | How many times the targets swap, at least 1, spread over `duration` |
| `swap-facing` | | `true`: a player also takes the facing of the player whose place they take |
| `after-swap` | | A [reaction](attack-files.md#reactions) for every swapped player |

| Version | duration | rounds | swap-facing | after-swap |
|---|---|---|---|---|
| `ender-shuffle-easy` | 4 | 1 | `false` | Nothing |
| `ender-shuffle-normal` | 4 | 1 | `false` | Nausea |
| `ender-shuffle-hard` | 6 | 2 | `false` | Nausea, Slowness |
| `ender-shuffle-hardcore` | 8 | 3 | `true` | Nausea, Slowness II |

## Ground Collapse

The ground under each target cracks, then caves in. With `can-kill: false` only ground with solid blocks below it
caves in, so no hole reaches the void.

| Option | Default | What it does |
|---|---|---|
| `radius` | | Size of the area that caves in |
| `depth` | | How many blocks deep it caves in |
| `max-falling-blocks` | | Most falling blocks of the whole attack. Blocks over it vanish without falling. `0` means no limit |
| `follow-targets` | `true` | The cracking ground moves after its target until it caves in |
| `follow-speed` | `4` | Blocks per second it moves after the target |
| `crack-ratio` | `1.0` | Share of the area's blocks that crack during the warning |

| Version | radius | depth | follow-speed | crack-ratio |
|---|---|---|---|---|
| `ground-collapse-hard` | 3 | 3 | 5 | 0.8 |
| `ground-collapse-hardcore` | 4 | 4 | 6 | 0.7 |

## Ender Prison

A cage is built around each target. Players break out or use an ender pearl.

| Option | What it does |
|---|---|
| `cage-block` | The block of the cage |
| `remove-after` | `true`: the cage disappears after `duration` |

| Version | duration | cage-block |
|---|---|---|
| `ender-prison-hard` | 8 | Obsidian |
| `ender-prison-hardcore` | 10 | Obsidian |

## Void Corruption

Dark corruption spreads over the ground near the targets. Players standing on corrupted blocks take `damage` every
second.

| Option | Default | What it does |
|---|---|---|
| `seeds` | | Number of spots it starts from, spread over the targets |
| `radius` | | Size of each spot |
| `corruption-block` | | The block it turns the ground into |
| `hurts-after-end` | `true` | `true`: the blocks keep hurting until the event ends. `false`: only while it spreads |

`duration` is the time the corruption needs to reach its full size.

| Version | damage | radius | hurts-after-end |
|---|---|---|---|
| `void-corruption-hard` | 2 | 4 | `false` |
| `void-corruption-hardcore` | 3 | 5 | `true` |

Both use crying obsidian and 3 seeds.

## Pillar Smash

The dragon smashes the top of every obsidian pillar that has a target close to it, and throws the debris at the
nearest of them. Every smash breaks the pillar further down. Only its obsidian is thrown; the ground around it is
never touched. A pillar that is down to the ground is not picked again.

| Option | What it does |
|---|---|
| `height` | Blocks broken off the top of the pillar |
| `target-range` | A pillar is smashed when a target is within this many blocks of its outer edge |
| `search-radius` | Blocks around the dragon spawn searched for pillars |
| `debris-spread` | The debris lands this many blocks around its target at most |

`damage` hits every player in the event within 2.5 blocks of where a piece of debris lands, at most once every half second.

| Version | damage | height |
|---|---|---|
| `pillar-smash-hard` | 6 | 6 |
| `pillar-smash-hardcore` | 8 | 8 |

## Command

Runs console commands when the warning ends, for example a skill of another plugin. No event uses it until you add
it to one.

```yaml
command-example:
  type: COMMAND
  speed: 0.8
  target: ALL
  display-name: '<#FF7A7A>Command Example'
  per-target: true
  commands:
    - 'say The dragon is coming for <target>!'
```

| Option | Default | What it does |
|---|---|---|
| `commands` | | Console commands, without `/` |
| `per-target` | `true` | `true`: the commands run once for every target. `false`: once, with all target names in `<target>` |

| Placeholder | Is |
|---|---|
| `<target>` | The target's name, or all names with `per-target: false` |
| `<target_x>`, `<target_y>`, `<target_z>` | The target's position, the first target's with `per-target: false` |
| `<dragon_x>`, `<dragon_y>`, `<dragon_z>` | The dragon's position |
| `<world>` | The event world's name |

The commands do not run when none of the targets is still in the event.
