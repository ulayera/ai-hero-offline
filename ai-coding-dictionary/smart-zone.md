# Smart zone

> Source: https://www.aihero.dev/ai-coding-dictionary/smart-zone
> Kind: dictionary-entry
> Section: Failure Modes
> Description: Early in a session the agent is sharp and focused. As the session grows it drifts into a dumb zone: sloppier, forgetful, more mistakes.

Early in a [session](session.md) the [agent](agent.md) is in a "smart zone" — sharp, focused, recall is good. As the session grows it drifts into a "dumb zone": sloppier, forgetful, more mistakes — and more **faithfulness [hallucinations](hallucination.md). Same [model](model.md), same [harness](harness.md) — just more [context](context.md). The felt effect of [attention degradation](attention-degradation.md). On frontier models, the dumb zone commonly begins around 100,000 tokens - though this is debated. [Clear](clearing.md) or [compact](compaction.md) when the session bloats; don't push through.

*Usage:*

"It nailed the first three components and just butchered the fourth."

"You're out of the smart zone — same model, just deep into the dumb zone now. Compact and reload the plan, the next component will land."
