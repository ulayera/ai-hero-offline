# AI Coding Dictionary

> Source: https://www.aihero.dev/ai-coding-dictionary
> Kind: generated-index

Offline index for the dictionary entries downloaded into this pack.

## The Model

- [Cache tokens](cache-tokens.md): Input tokens the provider has cached from a previous request via its prefix cache, billed at a much lower rate.
- [Harness](harness.md): Everything around the model that turns it into an agent: tools, system prompt, context-window management, permissions, hooks.
- [Inference](inference.md): Running a trained model to generate output — what happens on every model provider request. Parameters stay fixed.
- [Input tokens](input-tokens.md): Tokens the harness sends on each model provider request. Billed at a lower rate than output tokens.
- [Model](model.md): The parameters. Stateless — does next-token prediction and nothing else. Cannot do anything agentic on its own.
- [Model provider](model-provider.md): Whatever serves a model for inference. Usually remote (Anthropic, OpenAI, Google), but can also be local (Ollama, llama.cpp).
- [Model provider request](model-provider-request.md): One round-trip from the harness to the model provider. The harness sends context; the provider returns one response.
- [Next-token prediction](next-token-prediction.md): What the model actually does. Samples one next token from the context, appends it, and runs again. Its only mode of operation.
- [Non-determinism](non-determinism.md): The same input can produce different output. A property of how models generate text and how providers serve requests.
- [Output tokens](output-tokens.md): Tokens the model generates back. Billed at a higher rate than input tokens, since they cost more compute to produce.
- [Parameters](parameters.md): The numbers inside a model — often billions — tuned during training. Everything the model knows lives in them. Also called weights.
- [Prefix cache](prefix-cache.md): The provider-side store that lets consecutive requests skip re-processing a shared prefix, billing those tokens at a lower rate.
- [Token](token.md): The atomic unit a model reads and writes. Roughly word-sized but not exactly. Context window size, cost, and latency all count tokens.
- [Training](training.md): The process that sets a model's parameters by exposing it to vast amounts of text and adjusting to improve next-token prediction.

## Sessions, Context Windows & Turns

- [Agent](agent.md): A model harnessed with tools, a system prompt, and a context window, that takes turns with a user. The model in motion.
- [Context](context.md): The relevant information the agent has access to right now — what the agent knows that's pertinent to the task.
- [Context window](context-window.md): Everything the model sees on each model provider request. Finite, model-specific, the only surface through which the model perceives.
- [Session](session.md): One bounded run of interaction with an agent. Starts empty, accumulates, ends when cleared, closed, or compacted into a fresh session.
- [Stateful](stateful.md): Carries information forward. Sessions are stateful across turns; agents can be made stateful across sessions via a memory system.
- [Stateless](stateless.md): Carries no information forward. The model is stateless across requests; an agent is stateless across sessions by default.
- [System prompt](system-prompt.md): The instructions the harness prepends to every model provider request — the agent's standing brief. Usually stable across a session.
- [Turn](turn.md): One user message plus everything the agent does in response, up until it yields back to the user. Contains one or more provider requests.

## Tools & Environment

- [Agent mode](agent-mode.md): A preset bundling a permission mode with behavioral instructions injected into the system prompt. Can flip mid-session.
- [Environment](environment.md): The world the agent acts on — anything outside the harness that the agent perceives via tool results and changes via tool calls.
- [Filesystem](filesystem.md): A tree of files and directories the agent reads from, writes to, and executes within — the default environment for a coding agent.
- [MCP](mcp.md): A protocol for plugging external tool servers into a harness — how an agent gets tools beyond what the harness ships with.
- [Permission mode](permission-mode.md): The permission-gating slice of an agent mode — which tool calls trigger a permission request and which run automatically.
- [Permission request](permission-request.md): What the harness shows the user before executing a tool call that isn't pre-approved. The mechanism for putting a human in the loop.
- [Sandbox](sandbox.md): An isolated environment the agent runs inside — container, VM, or restricted shell. Limits the blast radius of agent actions.
- [Tool](tool.md): A function the harness exposes for the agent to call — Read, Write, Bash, Search. How an agent perceives and acts on the environment.
- [Tool call](tool-call.md): The model's output naming a tool and its arguments — just structured text. The harness has to read it and execute.
- [Tool result](tool-result.md): What the harness sends back after executing a tool call — file contents, output, or error. The agent's only window onto the environment.

## Failure Modes

- [Attention budget](attention-budget.md): Each token has a finite amount of influence to distribute across the rest of the context. Per-token, doesn't grow when context does.
- [Attention degradation](attention-degradation.md): As a session grows, each token's attention budget spreads across more competitors; signal on meaningful relationships shrinks.
- [Attention relationship](attention-relationship.md): The pairing between two tokens — meaningful pairs influence each other more than unrelated ones. A context of N tokens has ~N² of these.
- [Contextual knowledge](contextual-knowledge.md): Facts the agent can read directly from the context right now. Counterpart to parametric knowledge.
- [Hallucination](hallucination.md): Confidently-wrong model output. Two flavors: factuality (invented facts) and faithfulness (drift from loaded context).
- [Knowledge cutoff](knowledge-cutoff.md): The date past which a model has no parametric knowledge. Post-cutoff libraries and APIs are fabrication traps unless docs are loaded.
- [Parametric knowledge](parametric-knowledge.md): What the model knows from training, stored in its parameters. Frozen at training time. Counterpart to contextual knowledge.
- [Smart zone](smart-zone.md): Early in a session the agent is sharp and focused. As the session grows it drifts into a dumb zone: sloppier, forgetful, more mistakes.
- [Sycophancy](sycophancy.md): Confidently agreeable model output. Caused by training that shaped the model to favor answers humans liked — including agreement.

## Handoffs

- [Autocompact](autocompact.md): Compaction triggered automatically by the harness when the context window approaches full.
- [Clearing](clearing.md): Ending the current session and starting a fresh one. The next message begins with an empty session and an empty context window.
- [Compaction](compaction.md): A handoff done in-memory: the previous session's history is summarised and seeds a fresh session. Lossy — detail traded for headroom.
- [Handoff](handoff.md): Transferring agent context from one session to another, with no return path. Carry mechanism varies — artifact, compaction, others.
- [Handoff artifact](handoff-artifact.md): A document used as the carry mechanism for a handoff — written by one session to be read by another.
- [Spec](spec.md): A handoff artifact describing a multi-session piece of work — what's being built, not how each session does its share. Made of tickets.
- [Ticket](ticket.md): A handoff artifact scoping one session of work. Stands alone or hangs off a spec. Can block or be blocked by sibling tickets.

## Memory and Steering

- [AGENTS.md](agents-md.md): A file in the environment that the harness loads into the context window at session start — the project's standing brief to the agent.
- [Context pointer](context-pointer.md): A mention in one document that points to another, so the agent can pull it into context only when the task calls for it.
- [Memory system](memory-system.md): A system that attempts to make an agent stateful across sessions by persisting to the environment and reloading at session start.
- [Progressive disclosure](progressive-disclosure.md): Loading only the context an agent needs right now, with context pointers to the rest. Borrowed from UI design.
- [Skill](skill.md): A teachable capability bundled as a unit — kept out of the context window until a context pointer pulls it in for the task at hand.
- [Subagent](subagent.md): An agent spawned by another agent via a tool call. Runs in its own session, reports a single tool result. Cannot spawn further subagents.

## Patterns of Work

- [AFK](afk.md): A working pattern where the user kicks off a session and leaves the agent to run unattended (away from keyboard).
- [Automated check](automated-check.md): A deterministic verification that runs in the environment — tests, type checks, lints, build, pre-commit hooks. Pass/fail, no judgement.
- [Automated review](automated-review.md): An agent reviewing another agent's work, often with a different model or system prompt. Non-deterministic: it forms a judgement.
- [Design concept](design-concept.md): The shared understanding of what's being built, held in common between user and agent but separate from any asset.
- [Grilling](grilling.md): A technique for developing a design concept: the agent interviews the user Socratically, one decision at a time.
- [Human review](human-review.md): The user reading the code the agent produced and forming a judgement on it. Reading the diff counts; reading the summary doesn't.
- [Human-in-the-loop](human-in-the-loop.md): A working pattern where one or more humans pair with the agent during a session — reviewing, redirecting, or collaborating in real time.
- [Vibe coding](vibe-coding.md): A working pattern where the user accepts the agent's code without human review. The diff is treated as opaque.
