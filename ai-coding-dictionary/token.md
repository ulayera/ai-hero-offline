# Token

> Source: https://www.aihero.dev/ai-coding-dictionary/token
> Kind: dictionary-entry
> Section: The Model
> Description: The atomic unit a model reads and writes. Roughly word-sized but not exactly. Context window size, cost, and latency all count tokens.

The atomic unit a [model](model.md) reads and writes. Roughly word-sized but not exactly — common words are one token, rare or long ones split into several. [Context window](context-window.md) size, cost, and latency are all counted in tokens.

*Avoid:* "word" — token boundaries don't match word boundaries, and tokens-per-second / tokens-per-dollar are the units that actually matter.

*Usage:*

"How big is this prompt going to be?"

"Run it through the tokenizer — the schema's compact but the JSON keys are weird, so they'll split into more tokens than you think."
