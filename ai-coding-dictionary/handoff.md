# Handoff

> Source: https://www.aihero.dev/ai-coding-dictionary/handoff
> Kind: dictionary-entry
> Section: Handoffs
> Description: Transferring agent context from one session to another, with no return path. Carry mechanism varies — artifact, compaction, others.

Transferring [agent](agent.md) [context](context.md) from one [session](session.md) to another, with no return path. The carry mechanism varies — a written [handoff artifact](handoff-artifact.md), an in-memory summary ([compaction](compaction.md)), and others. Distinct from [clearing](clearing.md) (no transfer at all). Reasons vary: switching roles (planner → implementer), kicking off an [AFK](afk.md) run, fanning out to parallel sessions, or freeing up [context window](context-window.md) room.

*Usage:*

"Planning session is getting heavy — should I just keep going?"

"Do a handoff. Write the decisions to a doc, clear, start the implementation in a fresh session reading from it."
