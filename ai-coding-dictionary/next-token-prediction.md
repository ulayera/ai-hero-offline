# Next-token prediction

> Source: https://www.aihero.dev/ai-coding-dictionary/next-token-prediction
> Kind: dictionary-entry
> Section: The Model
> Description: What the model actually does. Samples one next token from the context, appends it, and runs again. Its only mode of operation.

What the [model](model.md) actually does. Given a [context](context.md), it samples one next [token](token.md), appends it, and runs again. Every output — a sentence, a [tool call](tool-call.md), a thousand-line file — is built one token at a time. The model has no other mode of operation.

*Usage:*

"How does the [agent](agent.md) 'decide' to call a tool?"

"It doesn't — it's next-token prediction all the way down. The tool call is just a structured string the [harness](harness.md) parses out of the output stream."
