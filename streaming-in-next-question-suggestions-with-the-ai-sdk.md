# Streaming In 'Next Question Suggestions' With Vercel's AI SDK

> Source: https://www.aihero.dev/streaming-in-next-question-suggestions-with-the-ai-sdk
> Kind: post
> Updated: 2025-08-24T12:17:16.084Z
> Description: Stream AI-powered next question suggestions with the AI SDK.

One extremely common pattern for AI-powered apps is to provide suggested next questions for the user to ask. This lets users who are not familiar with these interfaces get started quickly.

Let's look at a basic implementation where when we initiate a conversation, it suggests next questions that stream in as the user requests them.

## High-Level Overview

The implementation involves a POST request to `/api/chat`, receiving UI messages from the body. These UI messages get converted into model messages before the main processing begins.

The flow consists of two streams combined into one parent stream:
1. The first stream for our initial response
2. The second stream for follow-up suggestions

To compose these streams together, we create a parent stream with `createUIMessageStream`, which exposes a writer:

```typescript
const stream = createUIMessageStream
```

We also provide default suggestions if there are no messages yet. When a user clicks a suggestion button, it populates the input field.

## Summary

This pattern allows us to stream suggestions to the frontend in the same API endpoint as the rest of our content, creating a seamless experience for users. The suggestions update in real-time as they become available, helping users navigate the conversation more easily.

The key components are:
- A unified stream combining initial response and suggestions
- Type-safe message parts for structured data
- Real-time streaming of suggestions to the frontend

This approach creates a more guided, user-friendly experience for AI conversations.
