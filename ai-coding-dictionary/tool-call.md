# Tool call

> Source: https://www.aihero.dev/ai-coding-dictionary/tool-call
> Kind: dictionary-entry
> Section: Tools & Environment
> Description: The model's output naming a tool and its arguments — just structured text. The harness has to read it and execute.

The [model](model.md)'s output naming a [tool](tool.md) and its arguments — just structured text. It doesn't do anything on its own; the [harness](harness.md) has to read it and execute. Produced by the model in one [model provider request](model-provider-request.md).

*Usage:*

"It said it ran the tests but the file timestamps haven't changed."

"Look at the transcript — did it actually emit a tool call, or just describe running them? The model produces the call, but if the harness didn't execute it, nothing happened."
