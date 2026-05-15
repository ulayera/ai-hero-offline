# Non-determinism

> Source: https://www.aihero.dev/ai-coding-dictionary/non-determinism
> Kind: dictionary-entry
> Section: The Model
> Description: The same input can produce different output. A property of how models generate text and how providers serve requests.

The same input can produce different output. Run a [model](model.md) twice with identical [context](context.md) and you may get two different answers — sometimes a word, sometimes a completely different approach. Nothing in your code has to change for this to happen.

It's a property of how models generate text, and how [model providers](model-provider.md) serve [requests](model-provider-request.md). There's no setting you can flip to make it go away.

Expect a spread of results from an [agent](agent.md) on the same task. Some days the model will feel sharp; some days it'll feel like it's lost the plot. Same task, different rolls of the dice.

Be careful not to over-narrativize this. Humans are pattern-matching machines, and a string of bad runs can feel like proof that "the model got worse this week." Usually it's just the distribution.

*Usage:*

"Claude has been awful today. Did they ship a worse version?"

"Probably not — model output is non-deterministic. You're going to have good days and bad days on the same task. Try again tomorrow before you go looking for a cause."
