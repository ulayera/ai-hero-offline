# Automated review

> Source: https://www.aihero.dev/ai-coding-dictionary/automated-review
> Kind: dictionary-entry
> Section: Patterns of Work
> Description: An agent reviewing another agent's work, often with a different model or system prompt. Non-deterministic: it forms a judgement.

An [agent](agent.md) reviewing another agent's work, often with a different [model](model.md) or [system prompt](system-prompt.md). Non-deterministic: it forms a judgement. Runs anywhere — pre-merge on a PR, post-hoc on commit history, mid-session as a [subagent](subagent.md). An LLM-as-judge in CI is automated review, not an [automated check](automated-check.md); what the assertion *does* decides the category, not where it runs.

*Avoid:* "AI review" / "agent review" — too vague to distinguish from the working agent itself.

*Usage:*

"We're getting too many bad PRs from the [AFK](afk.md) runs."

"Add an automated review step before merge — different model, separate system prompt, scoped to security and contract changes."
