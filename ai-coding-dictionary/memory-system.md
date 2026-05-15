# Memory system

> Source: https://www.aihero.dev/ai-coding-dictionary/memory-system
> Kind: dictionary-entry
> Section: Memory and Steering
> Description: A system that attempts to make an agent stateful across sessions by persisting to the environment and reloading at session start.

A system that attempts to make an [agent](agent.md) [stateful](stateful.md) across [sessions](session.md). Persists information into the [environment](environment.md) during a session and reloads it into the [context window](context-window.md) at the start of future ones, so the agent carries continuity beyond the user [clearing](clearing.md) the session.

*Usage:*

"I keep having to re-tell it I'm on Postgres, not MySQL."

"Wire up a memory system — write what it learns to the [filesystem](filesystem.md) on the first [turn](turn.md), reload it at session start. The [model](model.md) itself is [stateless](stateless.md); the memory layer fakes continuity."
