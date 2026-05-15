# Tool

> Source: https://www.aihero.dev/ai-coding-dictionary/tool
> Kind: dictionary-entry
> Section: Tools & Environment
> Description: A function the harness exposes for the agent to call — Read, Write, Bash, Search. How an agent perceives and acts on the environment.

A function the [harness](harness.md) exposes for the [agent](agent.md) to call — Read, Write, Bash, Search. Tools are how an agent perceives and acts on the [environment](environment.md): it can't see the environment except through [tool results](tool-result.md), and can't change it except through [tool calls](tool-call.md). Each tool call costs an extra [model provider request](model-provider-request.md), since the result has to go back to the model before it can decide what to do next.

*Usage:*

"Can the agent query staging directly?"

"Add a `psql` tool to the harness, scoped read-only on staging. Without a tool for it, the agent's blind to anything outside the [filesystem](filesystem.md)."
