---
title: Discord announcements
order: 141
description: The built-in Discord bot, its countdown, start and end messages, what an embed takes, placeholders and what to check when nothing is posted.
icon: message-circle
---

The plugin can post to Discord by itself: a countdown before an automatic start, a message when an event starts,
and one when it ends. The bot is built in; no second plugin is needed.

It is set up in `discord.yml` and off by default.

```yaml
enabled: false
token: ''
channel-id: ''
notify-times:
  - 30
  - 15
  - 5
  - 1
embeds:
  timer: ...
  start: ...
  end: ...
```

## Setting up the bot

1. Create an application in the [Discord Developer Portal](https://discord.com/developers/applications), add a
   bot to it, and copy the bot's token into `token`.
2. Invite the bot to your Discord server.
3. Copy the id of the channel it should post in into `channel-id`. A text channel, an announcement channel or a
   thread all work.
4. Give the bot **View Channel**, **Send Messages** and **Embed Links** in that channel.
5. Set `enabled: true` and run `/dragon reload bot`.

`/dragon reload` reads `discord.yml` again, so a new channel or new texts work after it. It does not reconnect the
bot: after changing the token or `enabled`, use `/dragon reload bot`. To turn Discord off, set `enabled: false` and
run `/dragon reload bot`; a plain reload keeps posting the start and end messages.

Keep the token secret: anyone with it controls the bot. If it leaks, reset it in the Developer Portal.

## The three messages

| Key | Sent |
|---|---|
| `timer` | Before an automatic start, once for each entry in `notify-times`, while no event runs |
| `start` | When any event starts, automatic or by `/dragon start` |
| `end` | When any event ends, for every reason: a kill, time over, a staff stop, a reload or a server stop |

`notify-times` are minutes before the start. Events started with `/dragon start` get no countdown.

The three messages are shared by all events. Write them so they fit every event you schedule: the bundled ones say
"500 Coins to enter", "2 Dragons" and "Rewards Distributed!", which is wrong for an event with another price, more
lives, or one that ended without a kill.

## What an embed takes

```yaml
embeds:
  start:
    message: '<@&123456789012345678>'
    title: "Dragon Event Is Now LIVE!"
    url: "https://example.com"
    description: "The Ender Dragon has woken up!"
    color: "00e5ff"
    thumbnail: "https://example.com/thumb.png"
    image: "https://example.com/banner.png"
    author:
      name: "Dragon Event"
      url: "https://example.com"
      icon-url: "https://example.com/icon.png"
    footer:
      text: "Powered by uxmDragonEvent"
      icon-url: "https://example.com/icon.png"
    fields:
      status:
        name: "Event Status"
        value: "ACTIVE"
        inline: true
```

| Key | Notes |
|---|---|
| `message` | Plain text sent with the embed, where a role ping goes. Placeholders are not filled here |
| `title`, `url` | The title, and the link it opens |
| `description` | The main text. Discord's own formatting works: `**bold**`, `\n` for a new line |
| `color` | Hex, with or without `#`, such as `"00e5ff"` |
| `thumbnail`, `image` | The small picture at the top right, and the large one at the bottom |
| `author` | A section with `name`, `url` and `icon-url`, or just a name: `author: "Dragon Event"` |
| `footer` | A section with `text` and `icon-url`, or just the text |
| `timestamp` | A fixed date shown beside the footer, such as `2026-12-24T20:00:00+03:00` |
| `fields` | Any number of fields under names of your choice. `inline: true` puts up to three side by side |

Every link and picture must start with `https://`, `http://` or `attachment:`. Anything else is left out without a
warning. A key you do not want can be removed. An embed needs at least a title, a description or a field.

## Placeholders

Every text but `message` takes the plugin's own placeholders, such as `<event>`, `<players>` or `<top_name_1>`, and
PlaceholderAPI placeholders. Values with colours arrive as `&` codes, which Discord shows as text: `<event>` in the
`start` and `end` embeds shows `&bClassic Dragon Hunt` for a coloured `display-name`, and an empty place shows the
coloured dash of `leaderboard-empty-entry`. Use these placeholders only with plain names, or write the event name as
text. The `timer` embed's `<event>` is always plain. The `end` embed can name the winner:

```yaml
fields:
  winner:
    name: "Top Slayer"
    value: "<top_name_1> with <top_damage_1> damage"
```

The `timer` embed also takes `<event>`, the name of the event about to start, and `<timestamp>`, the start time in
Discord's format:

```yaml
title: "<event> starts soon!"
description: "Starts <t:<timestamp>:R>, at <t:<timestamp>:t>"
```

`<t:...:R>` shows a live countdown and `<t:...:t>` the start time, both in each reader's own timezone, so an
international community reads one message correctly.

## Pinging a role

```yaml
message: '<@&123456789012345678>'
```

Use the role's id. The bundled files have `<@&roleid>`, which pings nobody: replace it or remove the line. Make the
role mentionable in Discord, or give the bot **Mention @everyone, @here and All Roles**.

Ping on `start` and at most once in the countdown: a role pinged five times per event is muted within a week.

## When nothing is posted

| Check | |
|---|---|
| The console at startup or after `/dragon reload bot` | `Could not connect the Discord bot` means a wrong token or no internet |
| The console after an event | `Discord did not take the start embed` names Discord's reason, often a missing permission |
| No line at all | Turn on debug for the `DISCORD` category: it says whether the bot logged in, whether it found the channel and why a message was not sent |

```yaml
debug: true
debug-categories:
  - DISCORD
```

Run `/dragon reload`, start an event and read the console. See
[Troubleshooting](../troubleshooting.md#discord).

## Announcing without the bot

If you already run a Discord bridge plugin, leave this off and use `commands.start` and `commands.end` in the event
files to trigger whatever that plugin uses. See [Presentation](presentation.md#start-and-end-commands).
