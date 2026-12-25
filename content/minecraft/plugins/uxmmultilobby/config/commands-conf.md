---
title: commands.conf
order: 603
description: The name, aliases and switch of every command and subcommand, and words per language.
icon: square-terminal
---

```hocon
commands {
  lobby {
    name    = "lobby"
    aliases = ["lobbies", "hub"]
    enabled = true
    subcommands {
      lang              { name = "lang" }
      lang-set          { name = "lang set" }
      lang-reset        { name = "lang reset" }
      lang-set-player   { name = "lang set-player" }
      lang-reset-player { name = "lang reset-player" }
    }
  }
  quicklobby {
    name    = "quicklobby"
    aliases = ["ql"]
    enabled = true
  }
  uxmmultilobby {
    name    = "uxmmultilobby"
    aliases = ["uxmml", "lobbyadmin"]
    enabled = true
    subcommands {
      reload  { name = "reload" }
      version { name = "version" }
      doctor  { name = "doctor" }
    }
  }
}
```

| Key | What it does |
|---|---|
| the block name | `lobby`, `quicklobby` or `uxmmultilobby`. It never changes |
| `name` | The label a player types |
| `aliases` | Other labels |
| `enabled` | `false` and the command is never registered |
| `localized-aliases` | Words for the readers of one language: `localized-aliases { tr = ["lobiler"] }` |
| `subcommands` | One block per subcommand; `enabled = false` takes that word out |

A change needs a restart. A renamed subcommand keeps its node.

## The help page

The `help` block names the word that opens a command's help page and sets how long a page is.

```hocon
help {
  name      = "help"
  aliases   = []
  page-size = 7
  localized-aliases { tr = ["yardım"] }
}
```

| Key | What it does |
|---|---|
| `name` | The word after a command that opens its help page |
| `aliases` | Other words that open it |
| `page-size` | Commands on one page, 1 to 50 |
| `localized-aliases` | Words for the readers of one language |

What the page says is in the [language files](messages.md), in every language: `command.help-entry` is the layout of a
line, `command.argument` names the arguments, and `command.description` says what each command does. A description is
keyed by the command's key, not its name: `command.description.uxmmultilobby.reload`, and `root` for the bare command.

## Words per language

A word in `localized-aliases` on a command works for anyone who types it, but only a player who reads that language
finds it in their command list. A word under a subcommand is offered to, and works for, the readers of that language
and the console only.

Related: [Commands](../commands/overview.md)
