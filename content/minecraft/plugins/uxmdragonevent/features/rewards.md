---
title: Rewards
order: 138
description: Who gets rewarded and when, rewards on time over and staff stop, and the three ways to write rewards, as fixed lists, random picks or chance rolls.
icon: gift
---

Rewards are in the `rewards` section of each event file, so every event can pay differently. The section holds
three styles, and `used-rewards` picks the one that is used:

```yaml
rewards:
  used-rewards: STATIC
  give-on-time-over: false
  give-on-staff-stop: false
  static: ...
  randomized: ...
  dynamic: ...
```

`used-rewards` takes `STATIC`, `RANDOMIZED` or `DYNAMIC`. The other two sections are not read, so you can prepare
a new table without turning it on.

## Who gets what

| Category | Given to | When |
|---|---|---|
| `each-last-hit` | The player who lands the killing blow on each life but the last | At once, at every rebirth |
| `final-last-hit` | The player who lands the killing blow on the last life | At once, when the dragon dies for the last time |
| `event-end.places.<place>` | The players ranked by damage at the end: `1`, `2`, `3` and as many places as you write | At the end, after they are back at the lobby spawn |
| `event-end.every-other-player` | Everyone else in the event at the end | Same |

| Rule | |
|---|---|
| Killing-blow rewards | Only for a player in the event. A dragon killed by `/kill` or a non-player cause gives none |
| A player with a place | Gets that place's reward, not `every-other-player` as well |
| More than one category | Possible: the final killing blow and first place, for example |
| The ranking | Every player in the event when it ends, also one who dealt no damage |
| A player who left or is offline at the end | Gets no end reward. Nothing is kept for later |
| Places nobody holds | With four players and five places written, place 5 is not given |

The ranking is by damage, not by killing blows. A player who sits in the event without fighting is still ranked:
with three players, the third is in third place even with 0 damage. If that matters, keep the place rewards for
bigger events, or set `same-ip-limit` so alt accounts cannot fill the places.

## When the event does not end with a kill

| End | Rewards for the ranking | Join prices |
|---|---|---|
| The dragon dies | Given | Kept |
| Time over | Only with `give-on-time-over: true` | Kept |
| `/dragon stop`, or a dragon that cannot spawn | Only with `give-on-staff-stop: true` | Given back when no rewards were given |
| `/dragon reload`, server stop | Never | Given back |

`give-on-time-over` is for events where reaching the last life is already a success, such as hardcore. The
`each-last-hit` rewards already given during the event are kept in every case.

<Callout type="warning" title="Rewards are money entering the economy">

Three events a day, each paying `every-other-player` 1000 to everyone who joined, puts a lot of money into the
economy every day. Set `event-price` against it, and prefer items, keys and ranks over money for the places: a
dragon head is a trophy, money is inflation.

</Callout>

## Writing a reward

Each reward is a list of lines:

```yaml
- 'eco give <player> 500'
- 'msg: <rainbow>Congrats, you were the last to hit the dragon!'
```

| Line | What happens |
|---|---|
| A command | Run from the console. Write it without the `/` |
| `msg: ` and a message | Sent to the player, in MiniMessage. The space after `msg:` is required |

`<player>` is the name of the player who receives the reward. The plugin's own placeholders, such as `<event>`,
and PlaceholderAPI placeholders for that player work too. All command lines run first, then every `msg:` line is
sent, whatever the order you wrote them in. The reward is given a moment after the player arrives at the lobby;
a player who logs out in that moment gets nothing. The console reports a command that throws an error, but not
one the server does not know: test a new command from the console first.

## STATIC: a fixed reward

```yaml
static:
  each-last-hit:
    - 'eco give <player> 500'
  final-last-hit:
    - 'eco give <player> 500'
  event-end:
    places:
      1:
        - 'give <player> dragon_egg 1'
        - 'give <player> dragon_head 3'
      2:
        - 'give <player> dragon_head 2'
      3:
        - 'give <player> dragon_head 1'
    every-other-player:
      - 'eco give <player> 1000'
```

Every category is one list, given in full every time.

## RANDOMIZED: one reward picked at random

```yaml
randomized:
  each-last-hit:
    reward_1:
      - 'eco give <player> 500'
    reward_2:
      - 'eco give <player> 250'
  event-end:
    places:
      1:
        reward_1:
          - 'give <player> dragon_egg 1'
        reward_2:
          - 'give <player> elytra 1'
```

Each category holds several rewards under names of your choice, and one of them is picked, each with the same
chance. To make one outcome more likely, add it more than once under different names.

A category written as a plain list instead of named rewards is reported in the console and gives nothing.

## DYNAMIC: rewards rolled by chance

```yaml
dynamic:
  each-last-hit:
    give-at-least-one-reward: true
    reward_1:
      chance: 70.0
      commands:
        - 'eco give <player> 500'
    reward_2:
      chance: 30.0
      commands:
        - 'eco give <player> 250'
```

| Key | Meaning |
|---|---|
| `chance` | A percentage, from `0.0` to `100.0`. A reward without it has a 1% chance |
| `commands` | The reward's lines, written as above |
| `give-at-least-one-reward` | Per category. When every roll fails, one reward of the category is picked at random instead of nothing. Off when not written |

The rewards are rolled one after another, in the order they are written, and the first one that succeeds is
given. The rest are not rolled, so a player gets at most one reward per category. The chances therefore do not
add up like shares. In the example above:

| Outcome | Chance |
|---|---|
| `reward_1` | 70% |
| `reward_2` | 30% of the remaining 30%, so 9% |
| Nothing | 21%, which `give-at-least-one-reward: true` turns into one of the two at random |

Write the rarest reward first and a common one last. To make sure something is always given, give the last reward
`chance: 100.0`.

## Rewards per difficulty

The bundled events all pay the same. A harder event deserves more:

| Event | An idea |
|---|---|
| `event-easy` | Money only, `give-on-time-over: true` so newer players are not left empty-handed |
| `event-normal` | The default table |
| `event-hard` | Better places, a crate key for everyone |
| `event-hardcore` | A dragon egg and a title for first place, `give-on-time-over: true` |

## The end message

The `end` and `end-without-kill-rewarded` messages in `messages.yml` list prizes in plain text. They do not read
the rewards, and they are the same for every event. When you change the rewards, change those messages too, or
they will advertise prizes nobody receives. See [Messages](../config/messages.md).
