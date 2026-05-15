# Permission request

> Source: https://www.aihero.dev/ai-coding-dictionary/permission-request
> Kind: dictionary-entry
> Section: Tools & Environment
> Description: What the harness shows the user before executing a tool call that isn't pre-approved. The mechanism for putting a human in the loop.

What the [harness](harness.md) shows the user before executing a [tool call](tool-call.md) that isn't pre-approved. The [model](model.md) produces a tool call; instead of running it immediately, the harness pauses and asks. Approve and it runs; deny and the harness reports the denial back to the model as a [tool result](tool-result.md). The mechanism by which a harness puts a human in the [loop](human-in-the-loop.md) for risky or sensitive actions.

*Usage:*

"It's been blocked on a permission request for ten minutes — I was in a meeting."

"That's the cost of human-in-the-loop. Pre-approve the safe [tools](tool.md) so the request only fires on the actually-risky calls."
