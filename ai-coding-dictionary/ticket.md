# Ticket

> Source: https://www.aihero.dev/ai-coding-dictionary/ticket
> Kind: dictionary-entry
> Section: Handoffs
> Description: A handoff artifact scoping one session of work. Stands alone or hangs off a spec. Can block or be blocked by sibling tickets.

A [handoff artifact](handoff-artifact.md) scoping one [session](session.md) of work. Stands alone, or hangs off a [spec](spec.md) as one of its children. Tickets can block or be blocked by sibling tickets, so the order of work falls out of their dependency graph rather than a linear plan.

*Usage:*

"Where do I start on the migration spec?"

"Look at the ticket graph — the schema change blocks the backfill, the backfill blocks the API switch. Pick a leaf and run a session on it."
