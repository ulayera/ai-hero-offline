# Subagent

> Source: https://www.aihero.dev/ai-coding-dictionary/subagent
> Kind: dictionary-entry
> Section: Memory and Steering
> Description: An agent spawned by another agent via a tool call. Runs in its own session, reports a single tool result. Cannot spawn further subagents.

An [agent](agent.md) spawned by another agent via a [tool call](tool-call.md). Runs in its own [session](session.md) with its own [context window](context-window.md), and reports a single [tool result](tool-result.md) back. Distinct from a [handoff](handoff.md) — the parent specifically expects a return; a handoff has no return path. **Cannot spawn further subagents** — the tree is one level deep. Subagents exist to isolate [context](context.md), not to compose hierarchies.

*Usage:*

"The grep results are blowing out my context."

"Spawn a subagent to do the search — it'll burn its own context window on the noise and report back the two file paths you actually need."
