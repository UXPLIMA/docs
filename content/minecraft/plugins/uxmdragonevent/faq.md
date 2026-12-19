---
title: FAQ
order: 190
description: Short answers to the questions admins ask most, from joining and the schedule to rewards, worlds and attacks, each with a link to the full explanation.
icon: circle-help
---

Short answers, each with a link to the page that explains it. When something is broken rather than unclear, see
[Troubleshooting](troubleshooting.md).

## Setup

### Players cannot join at all. Why?

A fresh install has no working entrance without WorldGuard: the region needs WorldGuard, and the end portals and
`/dragon join` are off by default. Turn on one of them. See
[How players get in](getting-started/setup.md#3-how-players-get-in).

### Do I need WorldGuard, Vault or PlaceholderAPI?

No. WorldGuard is only for the region entrance, Vault and an economy plugin only for entry prices, PlaceholderAPI
only to show placeholders in other plugins. Without Vault, set `price-required: false` in the event files, or
nobody can join. See [Installation](getting-started/installation.md).

### Do I need Multiverse or another world plugin?

No. The plugin makes, loads and deletes its event worlds itself. See [Worlds](features/worlds.md).

### My events start at the wrong hour.

The bundled `auto-start.timezone` is `GMT+3`. Set yours, such as `Europe/London`. See
[Scheduling](features/scheduling.md#the-timezone).

### Can I run different events on different days?

Yes. Each schedule entry names its event. See [Scheduling](features/scheduling.md#schedule-entries).

### Can two events run at the same time?

No. One event runs at a time; a scheduled start during another event is skipped.

### Can I add my own language?

Not as a new code. Translate one of the eight files, for example `languages/en/messages.yml`, and keep that code in
`config.yml`. See [Messages](config/messages.md).

## Events

### How do I make my own event?

Copy a bundled event file under a new name and change it. See [Creating an event](events/creating-an-event.md).

### I changed a setting but the event ignores it.

The key is probably misspelled: unknown keys are ignored without a warning, and the bundled value is used. Compare
the spelling with [The event file](events/event-file.md).

### My new event shows "Classic Dragon Hunt".

Its `display-name` is missing, so the bundled one is used. Every key you leave out takes the bundled
`default-event` value. See [Before you edit an event file](events/index.md#before-you-edit-an-event-file).

### I deleted a bundled event file. Will it come back?

Only `default-event.yml` comes back. The difficulty event files stay deleted. Attack files do come back.

### Does the time start when the first player joins?

No, at the start of the event. Leave a minute or two in `event-duration` for players to arrive.

### `%dragonevent_event%` shows the wrong event between events.

Between events it shows `default-event`'s name. Use `%dragonevent_next_event%` for the next one. See
[Placeholders](placeholders.md).

## The fight

### The dragon dies far too fast.

The server caps creature health, often at 1024 or 2048. The console tells you which setting to raise. Then tune
`health-per-player` with the `life N lasted` console lines. See [The dragon](features/the-dragon.md#health).

### Why does the dragon have more health with more players?

`health-per-player` adds health for every player in the event, not everyone online. The health percentage stays the
same when players come and go. See [Health](features/the-dragon.md#health).

### The dragon flies off my map to land somewhere.

It lands on the highest block at x 0, z 0. Centre your arena there and keep the sky above that spot open. See
[A custom event world](getting-started/custom-world.md#before-you-start).

### Do players lose their items when they die?

Not with the bundled `keepInventory: true`. Without `rejoin-on-respawn`, dying takes them out of the event; they come
back through the entrance. See [Death and the void](features/joining.md#death-and-the-void).

### Players cannot use `/spawn`, `/home` or `/tpa` in the event.

Players in the event cannot teleport to another world. They leave with `/dragon leave`. See
[Leaving](features/joining.md#leaving).

### I allowed `/msg` but it is still blocked.

The bundled `config.yml` has `disable-all-commands: true`, which refuses every command whatever the list says. The
global rule and the event's rule also both apply. See [Commands](features/player-rules.md#commands).

### Why can strangers in my End not fight each other during an event?

During a VANILLA event, the PvP and damage rules cover everyone in the event world, not only players in the event.
See [End rules](features/end-rules.md#the-rules).

### Can players fly in the event?

Only with `dragonevent.fly`. Flight decides the fight, and flying players are not attack targets unless they are staff with an admin command
permission. See
[Flight](features/joining.md#flight).

## Rewards and the ranking

### The time ran out. Do players get rewards or their money back?

Neither, by default. Set `give-on-time-over: true` to reward the ranking anyway. Entry prices come back only when
staff stop the event, a reload or a server stop ends it, without rewards, or when a player's teleport into the
event fails. See [Rewards](features/rewards.md).

### A player who did nothing got third place.

The ranking holds every player in the event when it ends, even with 0 damage. With three players, the third is
third. See [Who gets what](features/rewards.md#who-gets-what).

### I disconnected right before the end. Where is my reward?

Players who left or are offline at the end get no end reward, and nothing is kept for later.

### Players are charged again after reconnecting.

With `price-required-for-every-join: true`, every join costs, also the automatic one after logging back in. Set it to
`false` to charge once per event.

### Dynamic rewards almost never pay out.

`chance` is a percentage, and a reward without it has a 1% chance. The rewards are also rolled one after another,
and the first success wins. See [DYNAMIC](features/rewards.md#dynamic-rewards-rolled-by-chance).

### The end message lists prizes nobody gets.

It is plain text in `messages.yml`, the same for every event. Change it with your rewards. See
[Messages](config/messages.md#the-end-messages).

### A restart said "A staff member ended the event".

Reloads and server stops use the `force-stop` message. Change its text if you like.

### Is there a placeholder for my own kills or wins?

No. Players see their own statistics with `/dragon stats`. The all-time boards have placeholders. See
[Leaderboards](features/leaderboards.md).

## Worlds and the editor

### How do I use my own map?

Put it in `custom-worlds/`, turn on `custom-world` in the event and set its spawns with `/dragon editworld`. See
[A custom event world](getting-started/custom-world.md).

### Does the event change my map?

No. Each event fights in a fresh copy. Your map changes only when you use Save World in the editor, and the old
one is kept in `backups/worlds/`.

### Why is there an obsidian platform in my map?

Every start builds a 5 by 5 obsidian platform at x 0, y 50, z -30 in the event world, in a copy of your map too.
Keep that spot free.

### My event uses the wrong spawns.

An event without its own spawns uses those of `default-event`. Set its spawns with `/dragon editworld <event>`.

### Can I edit my map while an event runs?

Yes for a custom map: the running event has its own copy, and your changes apply from the next event. Not for
the server's own End.

### Can I fight in my real End?

Yes, with `custom-world.type: VANILLA`. It is never reset, so changes stay, and block-changing attacks do not run.
See [The server's own End](features/worlds.md#the-servers-own-end).

### After a VANILLA event, players cannot summon the dragon in our End.

While the server's End is the event world, the plugin removes other dragons there, also between events, until an
event in another world starts or you `/dragon reload` with a `default-event` that does not use VANILLA.

## Attacks

### How do I turn attacks on?

Copy the whole `attacks` section from a difficulty event into your event. A section with only `enabled: true` runs
no attacks, because what you leave out inside it has no default. See [Timeline and pool](attacks/timeline-and-pool.md).

### `/dragon attack` says not allowed.

The running event needs `attacks.enabled: true`, which `default-event` does not have. Attacks are also refused for
a pinata dragon with `attacks.disable-in-pinata: true`, and block-changing attacks in an event that fights in the
server's own End.

### Attacks never hit me while I test.

Players who can fly, in creative mode for example, are not targets unless they hold an admin command permission.
Test in survival, or with a staff permission.

### Attack damage seems lower than set.

`damage` is the damage on `NORMAL` difficulty. The bundled events use `EASY`, which gives half plus 1, and armor
reduces it further. See [Damage](attacks/attack-files.md#damage).

### Will attacks destroy my arena?

Only Ground Collapse, Ender Prison, Void Corruption, Pillar Smash and exploding meteors change blocks, and never near
the spawns. The world is made fresh before the next event. In the server's own End the block-changing attacks do not run, and meteors fall without exploding. See
[Safety and performance](attacks/safety-and-performance.md).

### Can an attack kill a player?

Not with `can-kill: false`, which all bundled versions have: an attack stops at half a heart and saves players it
knocks into the void. Creatures and the dragon itself can still kill.

### Can I make the dragon use a skill of another plugin?

Yes, with a `COMMAND` attack. See [Command](attacks/attack-types.md#command).

### Which model plugin does each event use?

The one in `default-event.yml`, for every event. The `model-id` comes from each event. See
[Custom models](features/the-dragon.md#custom-models).
