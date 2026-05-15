# Tool result

> Source: https://www.aihero.dev/ai-coding-dictionary/tool-result
> Kind: dictionary-entry
> Section: Tools & Environment
> Description: What the harness sends back after executing a tool call — file contents, output, or error. The agent's only window onto the environment.

What the [harness](harness.md) sends back after executing a [tool call](tool-call.md) — the file contents, the command output, the error. The [agent](agent.md)'s only window onto the [environment](environment.md). Travels back to the [model](model.md) in the *next* [model provider request](model-provider-request.md), where the model decides what to do with it. Tool call and tool result are two ends of the same exchange, both inside one [turn](turn.md).

*Usage:*

"It's reasoning about the file like it's empty."

"The tool result came back as a permission denial, not the contents. The model only saw the error string — it has no other window onto the file."
