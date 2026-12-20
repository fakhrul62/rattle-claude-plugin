# Rattle for Claude Code

A Claude Code plugin for writing and proving [Rattle](https://github.com/anthropics/rattle) programs, whose contracts and proofs are written in the AnTT proof assistant.

> Unofficial packaging, not made or endorsed by Anthropic. Rattle is a research preview: not maintained, not security audited, and not for production.

## What it holds

| Skill | From | What it does |
|---|---|---|
| `rattle` | [`skills/rattle`](https://github.com/anthropics/rattle/tree/main/skills/rattle) in anthropics/rattle, unchanged | Writing Rattle code, contracts, loop invariants and proofs, and reading proof errors |
| `antt` | [`skills/antt`](https://github.com/anthropics/rattle/tree/main/skills/antt), unchanged | Writing and fixing AnTT definitions and proofs |
| `rattle-workspace` | this plugin | Finding the Rattle checkout that the other two expect, and checking whether the compiler and `antt` are built |

Rattle's README suggests copying those two skills into your tool's skills folder. This plugin does that in one step, and keeps them up to date when you update it.

## Install

```
/plugin marketplace add fakhrul62/rattle-claude-plugin
/plugin install rattle@rattle-community
```

## Use

Open Claude Code inside a clone of `anthropics/rattle` (or set `RATTLE_HOME` to one) and ask for Rattle work as usual, for example "add a contract to this function and prove it". The skills load when the work calls for them.

The proofs only count once Rattle checks them, and that needs the compiler, which takes hours and 32 GiB of memory to build. [rattle-dev](https://github.com/fakhrul62/rattle-dev) has a container and a Codespaces setup for that.

## Updating the skills

`skills/rattle` and `skills/antt` are copies of upstream at its initial release (commit `3237c1496`). To refresh them:

```sh
git clone --depth 1 https://github.com/anthropics/rattle /tmp/rattle
rm -rf skills/rattle skills/antt && cp -r /tmp/rattle/skills/rattle /tmp/rattle/skills/antt skills/
```

## License

Apache 2.0. The `rattle` and `antt` skills are Copyright 2026 Anthropic PBC, under Apache 2.0; see [NOTICE](NOTICE).
