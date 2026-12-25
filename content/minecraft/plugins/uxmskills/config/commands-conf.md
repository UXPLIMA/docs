---
title: commands.conf
order: 606
description: Names, aliases, switches, the skill shortcuts and words per language.
icon: terminal
---

| Key | Name | Aliases |
|---|---|---|
| `skills` | `skills` | `skill`, `sk` |
| `uxmskills` | `uxmskills` | `skillsadmin` |
| `skillsedit` | `skillsedit` | `seedit` |
| `shortcuts` | one per skill | |

Each command has `name`, `aliases`, `enabled` and `subcommands`. Two ways to switch a branch off:

```hocon
subcommands { doctor { enabled = false } }   # the word leaves the command tree
subcommands { doctor = false }               # the word stays and the command refuses it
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
keyed by the command's key, not its name: `command.description.uxmskills.reload`, and `root` for the bare command.

## Words per language

`localized-aliases { tr = ["beceri"] }` adds words for readers of one language. A word on a command works for anyone
who types it; only a player reading that language finds it among their commands. A change needs a restart; the
shortcut family is built again from the skill files every time.

Related: [Commands](../commands/overview.md#skill-shortcuts)
