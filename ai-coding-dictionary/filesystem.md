# Filesystem

> Source: https://www.aihero.dev/ai-coding-dictionary/filesystem
> Kind: dictionary-entry
> Section: Tools & Environment
> Description: A tree of files and directories the agent reads from, writes to, and executes within — the default environment for a coding agent.

A tree of files and directories the [agent](agent.md) reads from, writes to, and executes within — the default kind of [environment](environment.md) for a coding agent. [AGENTS.md](agents-md.md), [skills](skill.md), source code, build scripts, and [tool](tool.md) configs all live in a filesystem. When a [harness](harness.md) "starts in your project," it's pointing the agent at a filesystem.

*Usage:*

"Why isn't it picking up my AGENTS.md?"

"It's running against a different filesystem — the [sandbox](sandbox.md) mounted the parent dir, not the project root. Repoint the harness."
