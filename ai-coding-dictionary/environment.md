# Environment

> Source: https://www.aihero.dev/ai-coding-dictionary/environment
> Kind: dictionary-entry
> Section: Tools & Environment
> Description: The world the agent acts on — anything outside the harness that the agent perceives via tool results and changes via tool calls.

The world the [agent](agent.md) acts on — anything outside the [harness](harness.md) that the agent perceives through [tool results](tool-result.md) and changes through [tool calls](tool-call.md). The harness *runs* the agent; the environment is what the agent *works in*. A file like [`AGENTS.md`](agents-md.md) lives in the environment; the harness is what loads it into the [context window](context-window.md). A [filesystem](filesystem.md) is the most common kind of environment, but not the only one (a database, a remote API, a browser session can all be environments).

*Avoid:* using "environment" for the runtime or the harness itself — the harness is the wrapper, the environment is the workspace.

*Usage:*

"The agent can't see the staging DB schema."

"Wire it into the environment — give it a `psql` [tool](tool.md) scoped to read-only on staging. The harness is fine, it just has nothing to act on."
