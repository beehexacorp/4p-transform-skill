---
name: 4p-simple-transform
description: Same as /4p-transform (4P Transform by Phan Vu Giap). The Claude Code command name of the plugin.
disable-model-invocation: true
argument-hint: "[the change you want to think through]"
---

Run the 4p-transform skill of this plugin. Its files sit two folders above this skill's base directory, in `skills/4p-transform/`: read `SKILL.md` there and follow it exactly, with `references/framework.md` in the same folder as the framework.

The change to think through is the text the user typed after the command. If there is none, ask the user in one line what change they want to think through.
