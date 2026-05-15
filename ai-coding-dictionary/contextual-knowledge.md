# Contextual knowledge

> Source: https://www.aihero.dev/ai-coding-dictionary/contextual-knowledge
> Kind: dictionary-entry
> Section: Failure Modes
> Description: Facts the agent can read directly from the context right now. Counterpart to parametric knowledge.

Facts the [agent](agent.md) can read directly from the [context](context.md) right now — the user's task, files the agent has read in, [tool results](tool-result.md), [AGENTS.md](agents-md.md) content loaded at [session](session.md) start. Counterpart to [parametric knowledge](parametric-knowledge.md): parametric is *recalled* from the parameters; contextual is *read* from the [window](context-window.md). [Hallucinations](hallucination.md) are much less common when the agent works from contextual knowledge — the answer is right in front of it, not dredged up from a blurred memory.

*Reach for this term* only when contrasting with parametric knowledge; otherwise just say **context**.

*Avoid:* "working memory" — contextual knowledge is what's in the window *now*; a [memory system](memory-system.md) is what gets cross-session content into it. Different scales, don't conflate.

*Usage:*

"Why does it nail the API when I paste the docs and fabricate it when I don't?"

"With the docs in, it's contextual knowledge — reading off the page. Without, it's parametric and the rare endpoints blur."
