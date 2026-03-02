# Text Chat (qwen-plus) — OpenAI-Compatible, Streaming

## Setup

```typescript
import OpenAI from "openai";

const DASHSCOPE_HOST = process.env.DASHSCOPE_BASE_HOST!;

const openai = new OpenAI({
  apiKey: process.env.DASHSCOPE_API_KEY,
  baseURL: `${DASHSCOPE_HOST}/compatible-mode/v1`,
});
```

## Streaming Call

```typescript
const completion = await openai.chat.completions.create({
  model: "qwen-plus",
  messages: [
    { role: "system", content: "You are a helpful assistant." },
    { role: "user", content: "你是谁？" },
  ],
  stream: true,
});

for await (const chunk of completion) {
  const token = chunk.choices[0]?.delta?.content || "";
  if (token) {
    process.stdout.write(token);
  }
}
```

## Non-Streaming Call

```typescript
const completion = await openai.chat.completions.create({
  model: "qwen-plus",
  messages: [
    { role: "system", content: "You are a helpful assistant." },
    { role: "user", content: "你是谁？" },
  ],
});

console.log(completion.choices[0]?.message?.content);
```

## Streaming SSE in Next.js API Route

Wrap the OpenAI streaming response into a `ReadableStream` and return as SSE:

```typescript
import { NextRequest } from "next/server";

export async function POST(req: NextRequest) {
  const { messages } = await req.json();

  const completion = await openai.chat.completions.create({
    model: "qwen-plus",
    messages,
    stream: true,
  });

  const encoder = new TextEncoder();
  const stream = new ReadableStream({
    async start(controller) {
      let fullText = "";
      for await (const chunk of completion) {
        const token = chunk.choices[0]?.delta?.content || "";
        if (token) {
          fullText += token;
          controller.enqueue(
            encoder.encode(`data: ${JSON.stringify({ token })}\n\n`)
          );
        }
      }
      controller.enqueue(
        encoder.encode(`data: ${JSON.stringify({ done: true, full_text: fullText })}\n\n`)
      );
      controller.enqueue(encoder.encode(`data: [DONE]\n\n`));
      controller.close();
    },
  });

  return new Response(stream, {
    headers: {
      "Content-Type": "text/event-stream",
      "Cache-Control": "no-cache",
      Connection: "keep-alive",
    },
  });
}
```

## Frontend SSE Consumption

```typescript
const res = await fetch("/api/chat", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ messages }),
});

const reader = res.body!.getReader();
const decoder = new TextDecoder();
let buffer = "";

while (true) {
  const { done, value } = await reader.read();
  if (done) break;

  buffer += decoder.decode(value, { stream: true });
  const lines = buffer.split("\n");
  buffer = lines.pop() || "";

  for (const line of lines) {
    const trimmed = line.trim();
    if (!trimmed.startsWith("data:")) continue;
    const jsonStr = trimmed.slice(5).trim();
    if (!jsonStr || jsonStr === "[DONE]") continue;

    const parsed = JSON.parse(jsonStr);
    if (parsed.token) {
      // append token to UI
    }
    if (parsed.done) {
      // streaming complete
    }
  }
}
```

## Retry Pattern

Production code should retry on transient failures:

```typescript
let retries = 0;
const MAX_RETRIES = 2;

while (retries <= MAX_RETRIES) {
  try {
    const completion = await openai.chat.completions.create({
      model: "qwen-plus",
      messages,
      stream: true,
    });
    // process stream...
    break;
  } catch (error) {
    retries++;
    if (retries > MAX_RETRIES) throw error;
    await new Promise((r) => setTimeout(r, 1000 * retries));
  }
}
```

## Notes

- `qwen-plus` is a general-purpose model. For the full model list, see: https://help.aliyun.com/zh/model-studio/getting-started/models
- The OpenAI SDK's `stream: true` returns an async iterable — use `for await (const chunk of completion)`.
- The API is fully OpenAI-compatible: `role`, `content`, `system`/`user`/`assistant` all work as expected.
