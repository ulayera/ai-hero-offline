# Context window

> Source: https://www.aihero.dev/ai-coding-dictionary/context-window
> Kind: dictionary-entry
> Section: Sessions, Context Windows & Turns
> Description: Everything the model sees on each model provider request. Finite, model-specific, the only surface through which the model perceives.

Everything the [model](model.md) sees on each [model provider request](model-provider-request.md). Finite, model-specific, and the *only* surface through which the model perceives anything.

*Avoid:* "memory" — the context window is working state and doesn't persist across [sessions](session.md). [Memory](memory-system.md) is a separate concept layered on top.

*Usage:*

"Can I just paste the whole monorepo into the prompt?"

"The context window's 200k [tokens](token.md) — that's maybe a fifth of the repo. Pick the files the task touches, leave the rest behind a [tool call](tool-call.md)."
