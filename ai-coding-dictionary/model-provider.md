# Model provider

> Source: https://www.aihero.dev/ai-coding-dictionary/model-provider
> Kind: dictionary-entry
> Section: The Model
> Description: Whatever serves a model for inference. Usually remote (Anthropic, OpenAI, Google), but can also be local (Ollama, llama.cpp).

Whatever serves a [model](model.md) for [inference](inference.md). Usually a remote service (Anthropic, OpenAI, Google), but can also be local — Ollama, LM Studio, llama.cpp running on your own machine. The [harness](harness.md) doesn't run the model itself; it asks a provider to.

*Usage:*

"Can we run this offline for the air-gapped client?"

"Swap the model provider to a local one — Ollama or llama.cpp on their box. The harness doesn't care, it just hits a different endpoint."
