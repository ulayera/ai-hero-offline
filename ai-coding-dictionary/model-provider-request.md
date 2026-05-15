# Model provider request

> Source: https://www.aihero.dev/ai-coding-dictionary/model-provider-request
> Kind: dictionary-entry
> Section: The Model
> Description: One round-trip from the harness to the model provider. The harness sends context; the provider returns one response.

One round-trip from the [harness](harness.md) to the [model provider](model-provider.md). The harness sends the current [context](context.md); the provider returns one response (a [tool call](tool-call.md) or a final answer). A single user message can spawn many model provider requests if the [agent](agent.md) calls [tools](tool.md) — each [tool result](tool-result.md) triggers another request.

*Usage:*

"One question burned forty thousand [tokens](token.md)?"

"Look at the tool calls — twelve grep, eight read, four edits. Each tool result spawns another model provider request, and the whole [session](session.md) prefix re-sends every time."
