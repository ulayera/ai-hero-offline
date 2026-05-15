# Attention budget

> Source: https://www.aihero.dev/ai-coding-dictionary/attention-budget
> Kind: dictionary-entry
> Section: Failure Modes
> Description: Each token has a finite amount of influence to distribute across the rest of the context. Per-token, doesn't grow when context does.

Each [token](token.md) has a finite amount of influence to distribute across the rest of the [context](context.md). Heavy influence on [one relationship](attention-relationship.md) leaves less for others. The budget is per-token and doesn't grow when the context does, which is why long [sessions](session.md) dilute.

*Usage:*

"Why does it keep ignoring the schema I pasted at the top?"

"We're well into the [dumb zone](smart-zone.md) — every token's attention budget is fixed, but the context kept growing. The signal on the schema is now competing with thousands of newer tokens."
