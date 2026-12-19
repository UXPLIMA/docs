---
title: Messages
order: 172
description: The eight languages, how messages.yml is written, the end messages for each way an event ends, and the messages worth changing first.
icon: languages
---

Every text players read in chat is in `languages/<language>/messages.yml`. The language is chosen in `config.yml`:

```yaml
language: en
```

| Code | Language |
|---|---|
| `en` | English |
| `tr` | Turkish |
| `es` | Spanish |
| `pt_br` | Brazilian Portuguese |
| `de` | German |
| `fr` | French |
| `ru` | Russian |
| `pl` | Polish |

All eight files are written at the first start. Only the selected one is read. Any other code uses `en`; a language
of your own goes into one of these files, for example by translating `languages/en/messages.yml`.

The texts of an event, such as its name, the dragon's name, titles and boss bars, are in the
[event file](../events/event-file.md), not here. The Discord messages are in `discord.yml`.

## How a message is written

```yaml
not-active: '<#FF6B6B>There is no active Dragon Event right now.'
start:
  - ''
  - ' <gradient:#FFB547:#FF5E3A><bold>⚔ Dragon Event Started</bold></gradient> <#4C566A>│ <event>'
  - '<description>'
```

| Rule | |
|---|---|
| Format | MiniMessage: `<red>`, `<#FF6B6B>`, `<bold>`, `<gradient:#a:#b>` |
| One line or a list | A list is sent as several lines |
| Empty | `''` sends nothing |
| Placeholders | The plugin's own, such as `<event>` and `<players>`, and PlaceholderAPI's `%name%` for the player reading it. See [Placeholders](../placeholders.md) |
| A message you deleted | Is filled back from the bundled file of the same language |

After an edit, `/dragon reload`. A file that cannot be read keeps the old messages and the console names the line.

## The end messages

Which messages players read at the end depends on how the event ended:

| End | Messages, in order |
|---|---|
| The dragon dies for the last time | `end` |
| Time over | `end-without-kill`, then `timed-out` |
| Time over with `give-on-time-over: true` | `end-without-kill-rewarded`, then `timed-out-rewarded` |
| `/dragon stop` | `end-without-kill`, then `force-stop` |
| `/dragon stop` with `give-on-staff-stop: true` | `end-without-kill-rewarded`, then `force-stop` |
| A dragon that cannot spawn | Counts as a staff stop, as the two rows above |
| `/dragon reload`, a server stop | `end-without-kill`, then `force-stop` |

All of them can show the ranking with `<top_name_1>` to `<top_name_10>` and `<top_damage_1>` to `<top_damage_10>`.
A place nobody holds shows `leaderboard-empty-entry`.

<Callout type="warning" title="The bundled end message lists prizes">

`end` and `end-without-kill-rewarded` name the prizes in plain text: a dragon egg and dragon heads. They do not read
the rewards, and they are the same for every event. When you change the rewards or give events different ones,
change these lines too, or remove the prize part.

</Callout>

`force-stop` says "a staff member ended" the event, also after a reload or a server stop. Write it more neutrally if
that matters to you.

## Messages worth changing first

| Message | Why |
|---|---|
| `start` | The line "Jump into the portal at spawn" fits the WorldGuard entrance. Say how players get in on your server |
| `end`, `end-without-kill-rewarded` | The prize text, see above |
| `force-stop` | Also shown after a reload or a restart |
| `no-arguments`, `no-arguments-admin` | The help of `/dragon`. Add your own lines, such as where the entrance is |
| `status-active`, `status-idle` | The block `%dragonevent_status%` shows, for a hologram at the entrance |
| `empty` | Shown by placeholders with nothing to show, `none` by default |

## Groups of messages

| Group | Messages |
|---|---|
| The event | `start`, `end`, `end-without-kill`, `end-without-kill-rewarded`, `timed-out`, `timed-out-rewarded`, `force-start`, `force-stop` |
| Joining | `not-active`, `can-not-join`, `already-playing`, `joined-with-price`, `joined-free`, `join-teleport-failed`, `join-price-refunded`, `not-enough-money`, `economy-not-available`, `join-no-perm`, `join-command-no-perm`, `join-via-portal`, `join-event-via-portal-or-command`, `same-ip-limit-reached` |
| Leaving | `left-event`, `not-playing`, `can-not-leave-event-world` |
| Flight | `fly-enabled`, `fly-disabled`, `fly-wrong-world`, `fly-no-perm` |
| Commands | `no-perm`, `no-arguments`, `no-arguments-admin`, `wrong-command`, `too-many-arguments`, `missing-arguments`, `on-cooldown`, `command-blocked` |
| Staff | `already-active`, `already-starting`, `starting`, `start-failed`, `unknown-event`, `reloaded`, `reload-failed`, `reload-while-starting`, `saved`, `refreshed`, `new-spawn`, `invalid-world`, `world-reset-stopped` |
| Staff notices | `spawn-not-set`, `dragon-spawn-not-set`, `old-world-not-removed`, `closed-top`, `data-file-unreadable`, `new-version-available`, `pre-release-version` |
| Attacks | `attack-unknown`, `attack-not-allowed`, `attack-target-not-playing`, `attack-invalid-duration`, `attack-forced`, `attack-not-started`, `attack-list` |
| The server's End | `vanilla-world-cleared`, `vanilla-world-event-soon` |
| The world editor | Every message starting with `editor-` |
| Display | `leaderboard-empty-entry`, `stats-of`, `empty`, `status-active`, `status-idle` |

Comments in the English file explain the less obvious messages.
