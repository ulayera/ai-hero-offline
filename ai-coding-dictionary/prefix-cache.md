# Prefix cache

> Source: https://www.aihero.dev/ai-coding-dictionary/prefix-cache
> Kind: dictionary-entry
> Section: The Model
> Description: The provider-side store that lets consecutive requests skip re-processing a shared prefix, billing those tokens at a lower rate.

The [provider](model-provider.md)-side store that lets consecutive [model provider requests](model-provider-request.md) skip re-processing a shared prefix. When the start of a request matches the start of a recent one — same [system prompt](system-prompt.md), same history up to some point — the provider reuses its prior work and bills those [tokens](token.md) as [cache tokens](cache-tokens.md) at a much lower rate.

Anything that changes the prefix (reordering files, rewriting the system prompt mid-[session](session.md), injecting a timestamp near the top) invalidates the cache from that point on, and the rest of the request bills at full [input token](input-tokens.md) rate.

*Usage:*

"Why did the bill spike halfway through the session?"

"[Harness](harness.md) started injecting the current time into the system prompt every [turn](turn.md). Prefix cache breaks at the first changed token, so every request after that billed at full rate."
