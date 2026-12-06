# 4P Transform skill for Claude, Codex and Antigravity

[4P Transform](https://4ptransform.org) by [Phan Vu Giap](https://phanvugiap.com/): think a change through with
Problem (Why), Product (What), People (Who) and Protocol (How). The AI assistant asks about each P in turn, with Protocol at
the centre. It ends with a filled one-page canvas and one sentence
that answers the core question:

> Which specific Product empowers People to overcome a critical Problem through a clear Protocol?

## Requirements

One of:

- [Claude Code](https://claude.com/claude-code) (plugin)
- OpenAI Codex (plugin)
- Google Antigravity CLI (`agy`, plugin)
- Any other agent that reads Agent Skills (`SKILL.md` folders)

The skill is plain instructions (no scripts), so it needs no extra API keys or setup.

## Installation

**Claude Code**

```
/plugin marketplace add beehexacorp/4p-transform-skill
/plugin install 4p-transform@4ptransform.org
```

**OpenAI Codex**

```
codex plugin marketplace add beehexacorp/4p-transform-skill
```

Then install it with `codex plugin add 4p-transform@4ptransform-org` (or from `/plugins` inside Codex) and start a
new session.

**Google Antigravity CLI**

```
agy plugin install https://github.com/beehexacorp/4p-transform-skill
```

**Any agent that reads Agent Skills**

Copy the folder `skills/4p-transform/` (with its `references/` folder) into your agent's skills folder, for example
`.agents/skills/` in your project.

## Usage

| Tool | Command |
|---|---|
| Claude Code | `/4p-simple-transform:4p-simple-transform We want to move our sales team from spreadsheets to a CRM` (or `/4p-simple-transform:4p-transform`) |
| Codex | `$4p-transform:4p-transform We want to move our sales team from spreadsheets to a CRM` |
| Antigravity CLI | `/4p-transform We want to move our sales team from spreadsheets to a CRM` |

You can also just say that you want to think a change through with 4P Transform. Start from whichever P you know
best. The assistant asks one or two questions at a time and tells you which parts of the core question you still
can't answer.

## What it is not

Not a method for choosing software or vendors, not a sales tool for any product, and not a replacement for expert
advice in law, finance or a specific industry.

## Keeping it current

`skills/4p-transform/references/framework.md` is generated from the 4ptransform.org site (`llms.txt`). It is updated
from there after each framework version; don't edit it by hand.

## More from Beehexa

Part of Beehexa's open-source work:
[4P Transform skill on beehexa.com](https://www.beehexa.com/resources/open-source/4p-transform-skill/)

## License

4P Transform © 2026 Phan Vu Giap, licensed under
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). See `LICENSE`.
