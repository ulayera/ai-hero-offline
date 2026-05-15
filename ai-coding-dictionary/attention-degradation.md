# Attention degradation

> Source: https://www.aihero.dev/ai-coding-dictionary/attention-degradation
> Kind: dictionary-entry
> Section: Failure Modes
> Description: As a session grows, each token's attention budget spreads across more competitors; signal on meaningful relationships shrinks.

As a [session](session.md) grows, each [token](token.md)'s [attention budget](attention-budget.md) is spread across more competitors. The signal on any one [meaningful relationship](attention-relationship.md) shrinks; noise from irrelevant [context](context.md) crowds in. Same [model](model.md), same [parameters](parameters.md) — just more mouths to feed from the same plate. Cause of the smart zone / dumb [zone effect](smart-zone.md).

*Usage:*

"It's deep in the dumb zone — inventing generics that aren't in the type file."

"Attention degradation. The type definitions are still in context, but the signal on them is buried under everything we've added since. [Clear](clearing.md) and reload."
