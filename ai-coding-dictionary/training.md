# Training

> Source: https://www.aihero.dev/ai-coding-dictionary/training
> Kind: dictionary-entry
> Section: The Model
> Description: The process that sets a model's parameters by exposing it to vast amounts of text and adjusting to improve next-token prediction.

The process that sets a [model](model.md)'s [parameters](parameters.md), by exposing it to vast amounts of text and adjusting parameters to improve [next-token prediction](next-token-prediction.md). A one-time, expensive process done by the [model provider](model-provider.md). Encompasses both pre-training (the bulk run) and post-training (later refinements like instruction-following and safety); the distinction doesn't matter at this glossary's level.

*Usage:*

"Can we get it to know our internal API?"

"Not via training — that's a months-long process by the model provider. Load the API docs into [context](context.md) instead, that's the lever you actually have."
