---
title: Joining and leaving
order: 133
description: The checks a player passes on the way in, the entry price and refunds, leaving, coming back, death, the void and flight.
icon: door-open
---

How players get to the entrance is on [Setting up the event](../getting-started/setup.md#3-how-players-get-in).
This page is about what happens once they use it.

## The checks on the way in

A player who uses the entrance or `/dragon join` is let in only if every check passes, in this order:

| Check | Message when it fails |
|---|---|
| They are not in the world editor | `editor-can-not-join` |
| An event runs and is not ending | `not-active` |
| The event world and its spawn are ready | `can-not-join` |
| The event has `permission-required: false`, or they have `dragonevent.joinevent` | `join-no-perm` |
| They are not in the event already | `already-playing` |
| The same-IP limit is not reached | `same-ip-limit-reached` |
| The economy works, if there is a price | `economy-not-available` |
| They can pay the price | `not-enough-money` |

A player turned away at a portal or the region is sent to the lobby spawn. Then they pay, are taken to the event
spawn, and are told `joined-with-price` or `joined-free`. Players can join at any time while the event runs.

If the teleport into the event fails, for example because another plugin blocks it, the player is told
`join-teleport-failed`, is not in the event and gets the price back.

## Who may join

```yaml
settings:
  permission-required: false
```

With `true`, only players with `dragonevent.joinevent` can join this event, whichever entrance they use. This is
set per event, so one event can be for a rank and the others for everyone. `dragonevent.joinevent` is given to
operators only by default.

## The entry price

```yaml
settings:
  price-required: true
  event-price: 500
  price-required-for-every-join: true
```

| Key | Effect |
|---|---|
| `price-required` | `true`: joining costs `event-price`, through Vault |
| `event-price` | The price, a whole number |
| `price-required-for-every-join` | `true`: every join costs, coming back after leaving included. `false`: only the first join of each event |

The plugin remembers what each player paid in this event, in total. It gives it back when:

| Situation | Given back |
|---|---|
| The teleport into the event fails | That join's price |
| The event is stopped by staff, reloaded, or the server stops, without rewards | Everything the player paid, also to players who are offline by then |
| The dragon dies, or the time runs out | Nothing |

Without Vault or an economy plugin, nobody can join an event with `price-required: true`: they are told
`economy-not-available`. Set it to `false` if you run no economy.

The entry price takes money out of the economy and the rewards put money back in. If the rewards pay more than
the price, as the bundled ones do, the event adds money overall.

## Same-IP limit

```yaml
settings:
  same-ip-limit: 0
```

In `config.yml`, for every event: how many players from one address may be in the event at once. `0` turns the
check off. Set it when the rewards are worth something, so one person cannot hold three places with three
accounts. `1` or `2` covers most homes, but players behind a shared connection are affected too.

## Leaving

| A player who | Leaves the event | Goes to |
|---|---|---|
| Runs `/dragon leave` | Yes, told `left-event` | The lobby spawn |
| Quits the server | Yes | Is put back with `auto-join-after-leaving`, see below |
| Dies | Only with `rejoin-on-respawn: false` | See [Death and the void](#death-and-the-void) |
| The event ends | Yes | The lobby spawn |

While in the event, a player cannot go to another world any other way: `/spawn`, `/home`, `/tpa` and other
plugins' teleports to another world are refused with `can-not-leave-event-world`. Teleports inside the event
world work.

## Coming back

```yaml
settings:
  keep-stats-on-leave: true
  auto-join-after-leaving: true
```

| Key | Effect |
|---|---|
| `keep-stats-on-leave` | A player who left and comes back to the same event carries on with the damage they had. `false`: they start from zero |
| `auto-join-after-leaving` | A player who quit the server is put back into the event when they log in while it still runs, without using the entrance |

`auto-join-after-leaving` covers quitting the server only. A player who used `/dragon leave`, or who quit while
on the death screen, comes back through the entrance. Coming back costs the price again with
`price-required-for-every-join: true`, also when the plugin puts a player back by itself.

Only players in the event when it ends are ranked and rewarded. A player who left and did not come back gets
nothing for the damage they did.

## Death and the void

```yaml
settings:
  rejoin-on-respawn: false
  keep-stats-on-respawn: true
```

| `rejoin-on-respawn` | A player who dies |
|---|---|
| `false` | Leaves the event. To fight on they come back through the entrance, and pay again with `price-required-for-every-join: true` |
| `true` | Stays in the event, respawns at the event spawn and fights on, without paying and without join or leave messages. While dead they still count for the ranking and the end |

With `rejoin-on-respawn: true` and `keep-stats-on-respawn: false`, a death resets the player's damage to zero.

Every death in an event adds to the player's death statistic. Whether they keep their items is up to
`end-rules.keepInventory`, and `end-rules.immediateRespawn: true` skips the death screen. See
[End rules](end-rules.md).

A fall into the void:

| Situation | What happens |
|---|---|
| An attack knocked them in, and the attack cannot kill | They are sent back to the event spawn, unhurt. See [void rescue](../attacks/safety-and-performance.md#void-rescue) |
| `rejoin-on-respawn: false` | They leave the event and are sent to the lobby spawn |
| `rejoin-on-respawn: true` and `end-rules.disableDamage: true` | They are sent back to the event spawn |
| `rejoin-on-respawn: true` | They die in the void and respawn in the event |

## Flight

```yaml
settings:
  auto-flight: false
```

| | |
|---|---|
| `auto-flight: true` | Players with `dragonevent.fly` can fly as soon as they arrive |
| `/dragon fly` | Players with `dragonevent.fly` turn flight on and off inside the event world |
| Flight from other plugins | Taken away on arrival, unless the player has `dragonevent.fly` or `dragonevent.fly.bypass` |
| Leaving the event | Flight is taken away, unless the player has `dragonevent.fly.bypass` |

A player who can fly is never picked as the target of an attack, because the attacks that move players could
drop them from the sky. Area damage, such as a meteor landing next to them, still hits.

<Callout type="note" title="Flight changes the fight">

A flying player reaches the dragon whenever they like and never falls, so the platform, the pillars and the
attacks stop mattering for them. If the ranking pays well, giving flight to a donor rank gives that rank the top
places.

</Callout>

## Watching without joining

Staff with `dragonevent.teleport.bypass`, `dragonevent.command.teleport` or `dragonevent.command.editworld` can
enter the event world without joining, for example with `/dragon teleport`. They cannot hurt the dragon, are not
ranked, are never attacked on purpose, and are sent to the lobby spawn when the event ends. The end rules about
damage and PvP apply to them too.

Anyone else who tries to teleport into the event world while it is in use is refused with
`join-event-via-portal-or-command`. A player who logs in inside the event world without being in the event, for
example after a crash, is sent to the lobby spawn.
