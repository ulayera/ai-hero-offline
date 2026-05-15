# Sandbox

> Source: https://www.aihero.dev/ai-coding-dictionary/sandbox
> Kind: dictionary-entry
> Section: Tools & Environment
> Description: An isolated environment the agent runs inside — container, VM, or restricted shell. Limits the blast radius of agent actions.

An isolated [environment](environment.md) the [agent](agent.md) runs inside — a container, VM, ephemeral [filesystem](filesystem.md), or restricted-permission shell. Limits the blast radius of agent actions: even if the agent runs destructive commands or fetches something malicious, the damage is contained. The safety substrate that makes [AFK](afk.md) practical.

*Usage:*

"I want to let it run [bypass-permissions](agent-mode.md) overnight but I'm not ready for that."

"Put it in a sandbox — fresh container, no credentials mounted, no network out. Worst case it nukes its own filesystem and you discard the container."
