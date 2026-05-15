# Inference

> Source: https://www.aihero.dev/ai-coding-dictionary/inference
> Kind: dictionary-entry
> Section: The Model
> Description: Running a trained model to generate output — what happens on every model provider request. Parameters stay fixed.

Running a trained [model](model.md) to generate output — what happens on every [model provider request](model-provider-request.md). [Parameters](parameters.md) stay fixed; the model just does [next-token prediction](next-token-prediction.md) over the [context](context.md) it's given. Cheap relative to [training](training.md), but billed per [token](token.md) and the dominant cost of using a model.

*Usage:*

"Why does the bill scale with usage instead of being a flat license?"

"You're paying for inference — every model provider request runs the model on the provider's hardware. Training already happened, but inference costs accrue per request, and a single [turn](turn.md) can expand into many requests when [tools](tool.md) are called."
