# Stateful

> Source: https://www.aihero.dev/ai-coding-dictionary/stateful
> Kind: dictionary-entry
> Section: Sessions, Context Windows & Turns
> Description: Carries information forward. Sessions are stateful across turns; agents can be made stateful across sessions via a memory system.

Carries information forward. A [session](session.md) is stateful across [turns](turn.md) — [context](context.md) accumulates as the session runs, which is why long sessions drift into the [dumb zone](smart-zone.md). An [agent](agent.md) can be made stateful across **sessions** by adding a [memory system](memory-system.md) that persists information into the [environment](environment.md) and reloads it at the start of future sessions. The [model](model.md) is never stateful; any apparent continuity is the [harness](harness.md) re-feeding context. Counterpart to [stateless](stateless.md).

*Usage:*

"It remembered my preferences from yesterday — does that mean the model learned them?"

"No, the agent's stateful because the harness wrote them to a memory file and reloaded them at session start. The model itself saw nothing of yesterday."
