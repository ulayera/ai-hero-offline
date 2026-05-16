# Representing Data As Tokens

> Source: https://www.aihero.dev/workshops/ai-sdk-v6-crash-course/representing-data-as-tokens~d4l18

[Video](videos/representing-data-as-tokens~d4l18.mp4)

In this lesson, we'll explore how different data formats affect token efficiency when working with LLMs. Understanding token usage is crucial for optimizing your prompts and context windows.

## Comparing Different Data Formats

I want to demonstrate how you can pass different types of data to your LLMs and compare their token efficiency. Let's examine our starting point:

```typescript
const DATA = [
  {
    url: 'https://aihero.dev',
    title: 'AI Hero',
  },
  {
    url: 'https://totaltypescript.com',
    title: 'Total TypeScript',
  },
  {
    url: 'https://mattpocock.com',
    title: 'Matt Pocock',
  },
  {
    url: 'https://twitter.com/mattpocockuk',
    title: 'Twitter',
  },
];
```

We have an array of URLs, each with a URL and a title. We might be passing these to an LLM for citations or similar purposes.

We're creating three different representations of the same data:

1. XML format
2. JSON format
3. Markdown list format

```typescript
const asXML = DATA.map(
  (item) => `<item url="${item.url}" title="${item.title}"></item>`,
).join('\n');
```

```typescript
const asJSON = JSON.stringify(DATA, null, 2);
```

```typescript
const asMarkdown = DATA.map(
  (item) => `- [${item.title}](${item.url})`,
).join('\n');
```

## Token Comparison Results

When we run this code, we log the token count for each format:

```typescript
console.log('Markdown tokens:', tokenize(asMarkdown).length);
console.log(asMarkdown);
console.log('--------------------------------');
console.log('XML tokens:', tokenize(asXML).length);
console.log(asXML);
console.log('--------------------------------');
console.log('JSON tokens:', tokenize(asJSON).length);
console.log(asJSON);
```

The results show some interesting differences:

| Format | Token Count |
| --- | --- |
| Markdown | 53 tokens |
| XML | 77 tokens |
| JSON | 103 tokens |

It's important not to draw overly general conclusions from this specific example. It's not always true that JSON is always larger, XML is always medium-sized, or Markdown is always the most efficient.

However, thinking about these representations in terms of token count is extremely valuable for optimization.

A significant aspect of context engineering involves getting retrieved data into your LLM efficiently.

Generally speaking, the fewer tokens you spend on getting that data into your context window, the better you're doing.

## Steps To Complete

- Run the existing code to observe the token counts for each format.
- Modify the markdown representation to include titles.
- Make the XML representation more verbose.
- Experiment with the JSON formatting.
