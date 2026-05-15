# Session

> Source: https://www.aihero.dev/ai-coding-dictionary/session
> Kind: dictionary-entry
> Section: Sessions, Context Windows & Turns
> Description: One bounded run of interaction with an agent. Starts empty, accumulates, ends when cleared, closed, or compacted into a fresh session.

One bounded run of interaction with an [agent](agent.md). Starts empty, accumulates messages, [tool results](tool-result.md), and files read, and ends when [cleared](clearing.md), closed, or [compacted](compaction.md) into a fresh session. The session is what *fills* the [context window](context-window.md): if the context window is the box, the session is the stuff slowly filling it up. Work too large for a single context window must be split across sessions.

*Usage:*

"How long can one session run before it falls apart?"

"Depends on the work — a focused refactor stays sharp longer than open-ended research. Once the session bloats, [hand off](handoff.md) or compact, don't push through."
