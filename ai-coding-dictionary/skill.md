# Skill

> Source: https://www.aihero.dev/ai-coding-dictionary/skill
> Kind: dictionary-entry
> Section: Memory and Steering
> Description: A teachable capability bundled as a unit — kept out of the context window until a context pointer pulls it in for the task at hand.

A teachable capability bundled as a unit — instructions and resources for doing one task well, kept in the [environment](environment.md) until a [context pointer](context-pointer.md) pulls it into the [context window](context-window.md) for the task at hand. The unit of [progressive disclosure](progressive-disclosure.md) in a [harness](harness.md).

*Avoid:* "[tool](tool.md)" — a tool is what the [agent](agent.md) *calls*; a skill is instructions it *reads*.

*Usage:*

"Where should I put the deploy runbook?"

"As a skill — the agent loads it only when the task involves deploys. In [AGENTS.md](agents-md.md) it'd burn [tokens](token.md) on every [turn](turn.md) for something we use weekly."
