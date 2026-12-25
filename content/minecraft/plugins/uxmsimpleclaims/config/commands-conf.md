---
title: commands.conf
order: 603
description: Command and branch words, aliases and the Turkish words.
icon: terminal
---

```hocon
commands {
  claim {
    name    = "claim"
    aliases = ["claims"]
    localized-aliases { tr = ["arazi"] }
    enabled = true
    subcommands {
      here { name = "here", localized-aliases { tr = ["burasi"] } }
    }
  }
  claimadmin {
    name    = "claimadmin"
    aliases = ["uxmsimpleclaims"]
    localized-aliases { tr = ["araziyonetim"] }
  }
}
```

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
keyed by the command's key, not its name: `command.description.claimadmin.reload`, and `root` for the bare command.

## Words per language

Every branch has a Turkish word; they are listed on the [command pages](../commands/overview.md). A word on a command
works for anyone who types it; only a player reading that language finds it among their commands. A word under
`subcommands` is shown to, and works for, readers of that language and the console. The key on the left never changes.
A change needs a restart.

Related: [Commands](../commands/overview.md)
