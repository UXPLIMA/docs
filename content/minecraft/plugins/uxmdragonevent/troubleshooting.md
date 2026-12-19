---
title: Troubleshooting
order: 195
description: What to check when the plugin will not start, an event will not run, players cannot join, attacks do not come or Discord stays quiet, with the console lines to look for.
icon: life-buoy
---

Start with the console: the plugin explains most problems there, in a line that names the file and the key. When it
says nothing, turn on debug messages for the part that misbehaves, see [Debug](config/settings.md#debug). Quick
answers to common questions are in the [FAQ](faq.md).

## The plugin does not start

| Console says | Fix |
|---|---|
| `License key is not set! Plugin will not start.` | Set `license-key` in `config.yml` to the key from your UXPLIMA purchase |
| A license validation error | Check the key, and that the server can reach `www.uxplima.com` |
| `Could not read the configuration:` and a file and line | A YAML mistake in `config.yml`, `discord.yml`, `items.yml` or `messages.yml`. Fix the line, often a missing quote or a tab |
| A library download error | The first start downloads libraries from Maven Central. Allow the connection, or copy `lib/` from a server that has it |
| An error about the Java version | Java 21 or newer, Java 25 for Minecraft 26.x |

## An event does not start

The messages below reach only online players with `dragonevent.notify`. Without it, or from the console, a failed
`/dragon start` gives no reply: read the console.

| Sign | Console or message | Fix |
|---|---|---|
| Staff are told `spawn-not-set` | | Run `/dragon setlobbyspawn` |
| `/dragon start x` answers `unknown-event` | `events/x.yml: ..., the event is skipped` | The file has a value of the wrong kind; the line says which. Or the name is spelled differently: names match the file name exactly |
| A custom map event does not start | `Event 'x' uses a custom world without a dragon spawn, it is not started.` | `/dragon editworld x` and set the dragon spawn |
| A VANILLA event does not start | `Event 'x' is not started.` and `... is not loaded` or `... is not an End world, VANILLA events can not start` | `settings.end-world-name` must name a loaded End world |
| Staff are told `start-failed` | `The event world could not be created:` | The line says why, often a custom map with the wrong folder layout, see [A custom event world](getting-started/custom-world.md#1-the-folder-layout) |
| The start waits, then fails | `The event world reset did not finish in 30 seconds` | The map is too big to copy in time. Trim it |
| Staff are told `old-world-not-removed` | | The world of the old version could not be deleted. Stop the server, delete it by hand |
| The event starts and ends at once | `Ending the event because dragon cannot be spawned.` | Check the dragon spawn and the console lines above it. This end counts as a staff stop: rewards only with `give-on-staff-stop: true`, otherwise prices are given back |
| `/dragon start` answers `already-starting` | | The world is still being made. Wait a few seconds |

## Automatic starts

| Sign | Fix |
|---|---|
| Events start hours early or late | `auto-start.timezone` is `GMT+3` by default. Set your own, such as `Europe/Berlin` |
| An entry never runs | Read the console after `/dragon reload`: an unknown day, a bad time or an unknown event skips the entry with a line naming it |
| `Auto-start of event 'x' at 20:00 is skipped, another event is running.` | Events overlap. Space them, or shorten `event-duration` |
| No more starts this month | `max-per-month` is reached. See [Data files](config/data-files.md#autostart_datayml) |
| One start is missing after a restart or lag | A start more than a minute late is skipped, and missed starts are not made up |

## Players cannot join

| Players are told | Cause and fix |
|---|---|
| Nothing, the entrance does nothing | No entrance is set up. Without WorldGuard the console says `WorldGuard is not installed, the event portal region ... does not work.` Turn on the command or the portals, see [How players get in](getting-started/setup.md#3-how-players-get-in) |
| `not-active` | No event runs |
| `can-not-join` | The event world or its spawn is not ready. Check the console for world errors |
| `join-no-perm` | The event has `permission-required: true`. Give `dragonevent.joinevent` |
| `join-command-no-perm` | `join-command.require-permission: true`. Give `dragonevent.joincommand` or set it to `false` |
| `join-via-portal` | `/dragon join` is off. See [Setup](getting-started/setup.md#the-command) |
| `economy-not-available` | The event has a price but Vault or an economy plugin is missing. Install them, or set `price-required: false` in the event files |
| `not-enough-money` | The player cannot pay `event-price` |
| `same-ip-limit-reached` | Another player from the same address is in the event |
| `editor-can-not-join` | The player is in the world editor |
| `on-cooldown` | They used the command a few seconds ago, also a failed try. See [Commands](commands.md) |

When walking into the region does nothing:

- `lobby-world-name` must be the world the region is in, and `worldguard-region-name` the region's exact name.
- With `all-end-portals-leads-to-event: true` the region is not used; only portals are.
- In portal mode, `world-list` names the world the portal stands in, such as `world` for a stronghold portal. The
  server must allow the dimension: `allow-end` in `bukkit.yml` for end portals.

A player sent to the lobby spawn again and again is standing in the entrance: the lobby spawn is inside the region.

## During the event

| Problem | Cause and fix |
|---|---|
| No command works for players | `disable-all-commands: true` refuses every command and ignores the list. See [Blocks, items and commands](features/player-rules.md#commands) |
| A listed command is still refused | The global and the event rules both apply. Check both, and write entries with `/` |
| Players cannot use `/spawn` or `/home` | Players in the event cannot teleport to another world. They use `/dragon leave` |
| The dragon has far less health than expected | `Dragon health ... is above the server's max health limit`. Raise the setting the line names and restart. See [The dragon](features/the-dragon.md#the-servers-health-limit) |
| Lives are over in seconds | Raise `health-per-player`, and read the `life N lasted` console lines |
| Staff hits do nothing | Only players in the event hurt the dragon |
| The dragon flies off to land somewhere | The map is closed above x 0, z 0. See [Worlds](features/worlds.md#the-platform-and-the-spawn) |
| Players arrive inside blocks | A player spawn set slightly off. Fix it with the editor |
| Strangers in the End cannot fight each other | During a VANILLA event the damage rules cover everyone in the event world |
| Players fly and dominate | Flight from `dragonevent.fly` or `auto-flight`. See [Flight](features/joining.md#flight) |

## Attacks

| Problem | Cause and fix |
|---|---|
| `/dragon attack x` answers `attack-not-allowed` | The running event has `attacks.enabled: false`, the dragon is a pinata with `attacks.disable-in-pinata: true`, or the attack changes blocks and the event fights in the server's own End |
| `attack-unknown` | No attack file has that version. `/dragon attack list` shows them |
| Attacks are on but none comes | The `attacks` section is incomplete: what is left out inside it has no default, so there is no timeline and no pool. Copy the whole section from a difficulty event |
| An attack never hits staff | Players who can fly, creative included, are not targets unless they hold an admin command permission |
| Block-changing attacks never run | The event fights in the server's End: `custom-world.type is VANILLA, so these attacks ... will not run` |
| Phantom Dragon never runs | The running event's `dragon.custom-model.model-plugin` is not `DEFAULT` |
| Wing Shockwave rarely runs | It only runs while the dragon is low. Give it a lower weight, or rely on the timeline |
| Attacks seem weaker than their `damage` | The bundled events run on `world-difficulty: EASY`: half plus 1. Armor reduces it too |
| A step of the timeline is skipped | Read the console after `/dragon reload`: `events/x.yml: attacks.timeline[2]: unknown attack 'y'...` |

Turn on the `ATTACK` debug category to see why each attack did or did not run.

## After the event

| Problem | Cause and fix |
|---|---|
| Nobody got end rewards | Rewards come with a kill. Time over, `/dragon stop` and reloads give none unless the event file says so |
| One player got no reward | They were offline or had left the event when it ended. `Skipped reward for x - they left before the end was over.` |
| An AFK player got a place | The ranking holds everyone in the event. See [Rewards](features/rewards.md#who-gets-what) |
| A reward command did nothing | Run it from the console with a real name to see the error. Write it without `/`. The `REWARD` debug category names placeholders that were not filled |
| The end message lists wrong prizes | It is plain text in `messages.yml`. See [Messages](config/messages.md#the-end-messages) |
| A reload said "A staff member ended the event" | That is `force-stop`, used for reloads and restarts too |
| Entry prices came back | The event was stopped, reloaded or the server stopped without rewards. See [Joining](features/joining.md#the-entry-price) |

## Files

| Console says | Fix |
|---|---|
| `... could not be read, it is not written until it is fixed and /dragon reload runs` | A YAML mistake in a data file. Fix it and reload |
| `events/x.yml was missing and is written again with the default settings.` | Only for `default-event.yml`, which must exist |
| `Could not reload ... The old settings of that file stay in use.` | A mistake in the file you just edited. The console line above says where |
| A file named `stats.yml.edited-<time>` appeared | You edited the file without `/dragon reload`. Your version is in that file |
| `items.yml: 'x' is not an item, ... uses PAPER.` | A wrong material name |

## Placeholders

Placeholders that show as raw text in another plugin: check the expansion with
`/papi parse me %dragonevent_players%`, which should answer a number. Without PlaceholderAPI only the plugin's own
texts fill placeholders. The schedule placeholders show `none` while `auto-start.enabled` is `false`.

## Discord

| Console says | Fix |
|---|---|
| `Could not connect the Discord bot` | A wrong token, or the server cannot reach Discord. Fix the token, then `/dragon reload bot` |
| `Discord did not take the start embed` and a reason | Usually a missing permission: **View Channel**, **Send Messages**, **Embed Links** |
| Nothing | Turn on the `DISCORD` debug category: it says whether the bot logged in, found the channel, and why a message was not sent |

No countdown before an event started with `/dragon start` is expected: the countdown is only for automatic starts.

## Still stuck

Open a ticket in the UXPLIMA Discord with the plugin version, the server version, the console from startup, and the
files you changed. Remove the license key and the Discord token before you share a file.
