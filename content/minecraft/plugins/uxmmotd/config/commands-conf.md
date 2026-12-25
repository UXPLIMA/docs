---
title: commands.conf
order: 602
description: The name, aliases and switch of the command and each word under it.
icon: square-terminal
---

```hocon
commands {
  uxmmotd {
    name    = "uxmmotd"
    aliases = ["motd"]
    enabled = true
    subcommands {
      reload             { name = "reload" }
      version            { name = "version" }
      maintenance        { name = "maintenance" }
      maintenance-on     { name = "maintenance on" }
      maintenance-off    { name = "maintenance off" }
      maintenance-status { name = "maintenance status" }
      doctor             { name = "doctor" }
    }
  }
}
```

| Key | What it does |
|---|---|
| `name` | The label typed |
| `aliases` | Other labels |
| `enabled` | `false` and the command is never registered |
| `localized-aliases` | Words for the readers of one language |
| `subcommands` | One block per word; `enabled = false` takes that word out |

A word under a word is written with a hyphen on the left and a space on the right: `maintenance-on` is the key under
which `maintenance on` is named. A change needs a restart. A renamed word keeps its node.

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
keyed by the command's key, not its name: `command.description.uxmmotd.reload`, and `root` for the bare command.

Related: [Commands](../commands/overview.md)
