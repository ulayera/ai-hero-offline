# Cache tokens

> Source: https://www.aihero.dev/ai-coding-dictionary/cache-tokens
> Kind: dictionary-entry
> Section: The Model
> Description: Input tokens the provider has cached from a previous request via its prefix cache, billed at a much lower rate.

[Input tokens](input-tokens.md) the [provider](model-provider.md) has cached from a previous [model provider request](model-provider-request.md) so it doesn't have to re-process them. When consecutive requests share a prefix, the provider reuses the work via its [prefix cache](prefix-cache.md) and bills the cached portion at a much lower rate. The lever that makes long [sessions](session.md) affordable — without it, every [turn](turn.md) re-pays for the whole history.

*Usage:*

"Cost on long sessions is brutal — eight bucks for a refactor."

"Check the cache tokens. If the [harness](harness.md) is reordering the [system prompt](system-prompt.md) or files between turns, the prefix breaks and you re-pay full input rate every request."
