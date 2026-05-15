# Context pointer

> Source: https://www.aihero.dev/ai-coding-dictionary/context-pointer
> Kind: dictionary-entry
> Section: Memory and Steering
> Description: A mention in one document that points to another, so the agent can pull it into context only when the task calls for it.

A mention in one document that points to another, so the [agent](agent.md) can pull it into the [context window](context-window.md) only when the task calls for it. The unit [progressive disclosure](progressive-disclosure.md) is built from.

*Avoid:* "reference" — too dry; doesn't convey that following it pulls more context in. "Portal" — too florid.

*Usage:*

"AGENTS.md is getting huge."

"Most of it should be context pointers, not content. Keep the always-on rules inline; turn the deploy runbook and the style guide into [skills](skill.md) and leave a context pointer behind."
