---
title: commands.conf
order: 606
description: The name, aliases and switch of every command and subcommand, and words per language.
icon: square-terminal
---

| Key | Ships as | Subcommand keys |
|---|---|---|
| `enchants` | `/enchants`, `/enchantments`, `/ce` | `groups`, `info`, `list`, `limit`, `descriptions`, `lang`, `lang-set`, `lang-reset`, `lang-set-player`, `lang-reset-player` |
| `uxmenchants` | `/uxmenchants`, `/uxme`, `/enchantsadmin` | `version`, `doctor`, `reload`, `editor`, `apply`, `remove`, `give`, `giverandom`, `export`, `strip`, `import` |

A word under a word is keyed with a hyphen and written with a space in its `name`: `lang-set { name = "lang set" }`.

| Key | What it does |
|---|---|
| `name` | The label typed |
| `aliases` | Other labels |
| `enabled` | `false` and the command is never registered |
| `localized-aliases` | Words for the readers of one language: `localized-aliases { tr = ["buyu"] }` |
| `subcommands` | One block per subcommand; `enabled = false` takes that word out |

A change needs a restart: the server builds its command tree once. A renamed subcommand keeps its node. The operator
command of every UXM plugin answers to `<player command>admin` as well, which is why `/enchantsadmin` is an alias.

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
keyed by the command's key, not its name: `command.description.uxmenchants.reload`, and `root` for the bare command.

## Words per language

A word in `localized-aliases` on a command works for anyone who types it, but only a player who reads that language
finds it in their command list. A word under a subcommand is offered to, and works for, the readers of that language
and the console only. The tag is a language (`tr`) or a language and a country (`pt-BR`).

Related: [Commands](../commands/overview.md)
