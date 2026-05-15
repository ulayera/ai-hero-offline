# Stateless

> Source: https://www.aihero.dev/ai-coding-dictionary/stateless
> Kind: dictionary-entry
> Section: Sessions, Context Windows & Turns
> Description: Carries no information forward. The model is stateless across requests; an agent is stateless across sessions by default.

Carries no information forward. The [model](model.md) is stateless across [model provider requests](model-provider-request.md) — each request resends the full [context window](context-window.md), because the model has no way to see anything else. An [agent](agent.md) is stateless across [sessions](session.md) by default: a new session starts empty, with no trace of prior ones. Counterpart to [stateful](stateful.md).

*Usage:*

"Why does it forget the convention every time I [clear](clearing.md)?"

"The model's stateless — the new session starts empty. If you want it carried, write it to [AGENTS.md](agents-md.md) or a memory file the [harness](harness.md) loads at session start."
