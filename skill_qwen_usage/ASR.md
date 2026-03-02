# ASR (qwen3-asr-flash) — OpenAI-Compatible

## Setup

```typescript
import OpenAI from "openai";

const DASHSCOPE_HOST = process.env.DASHSCOPE_BASE_HOST!;

const openai = new OpenAI({
  apiKey: process.env.DASHSCOPE_API_KEY,
  baseURL: `${DASHSCOPE_HOST}/compatible-mode/v1`,
});
```

## Calling ASR with Audio Data

Input audio is passed as a **base64 data URI** in the `input_audio` field:

```typescript
const arrayBuffer = await audioFile.arrayBuffer();
const base64Str = Buffer.from(arrayBuffer).toString("base64");
const dataUri = `data:audio/webm;base64,${base64Str}`;

const completion = await openai.chat.completions.create({
  model: "qwen3-asr-flash",
  messages: [
    {
      role: "user",
      content: [
        {
          type: "input_audio",
          input_audio: {
            data: dataUri,   // base64 data URI or public URL
          },
        },
      ] as unknown as string,  // type workaround for OpenAI SDK
    },
  ],
  stream: false,
  // @ts-expect-error extra_body is a valid OpenAI SDK field for vendor-specific params
  extra_body: {
    asr_options: {
      language: "en",       // "en", "zh", etc.
      enable_itn: false,    // inverse text normalization
    },
  },
});

const text = completion.choices?.[0]?.message?.content || "";
```

## TypeScript Workarounds

Two type issues to know about:

1. **`content` field**: ASR uses `[{ type: "input_audio", ... }]` array format, but OpenAI SDK types expect `string`. Cast with `as unknown as string`.
2. **`extra_body`**: The OpenAI SDK supports `extra_body` at runtime for vendor-specific params, but it's not in the type definitions. Use `@ts-expect-error`.

## Audio Input Formats

Supported MIME types:

| Browser Format | Mapped MIME |
|---|---|
| `audio/webm` | `audio/webm` |
| `audio/wav` / `audio/wave` / `audio/x-wav` | `audio/wav` |
| `audio/mp3` / `audio/mpeg` | `audio/mpeg` |
| `audio/ogg` | `audio/ogg` |
| `audio/mp4` / `audio/m4a` | `audio/mp4` |

Max file size: **10MB**.

Input can also be a **public URL** instead of base64 data URI:

```typescript
input_audio: {
  data: "https://example.com/audio.mp3"
}
```

## Next.js API Route Example

```typescript
import { NextRequest } from "next/server";

export async function POST(req: NextRequest) {
  const formData = await req.formData();
  const audioFile = formData.get("audio") as File;

  const arrayBuffer = await audioFile.arrayBuffer();
  const base64Str = Buffer.from(arrayBuffer).toString("base64");
  const mime = audioFile.type || "audio/webm";
  const dataUri = `data:${mime};base64,${base64Str}`;

  const completion = await openai.chat.completions.create({
    model: "qwen3-asr-flash",
    messages: [
      {
        role: "user",
        content: [
          { type: "input_audio", input_audio: { data: dataUri } },
        ] as unknown as string,
      },
    ],
    stream: false,
    // @ts-expect-error extra_body
    extra_body: { asr_options: { language: "en", enable_itn: false } },
  });

  return Response.json({
    text: completion.choices?.[0]?.message?.content || "",
  });
}
```

## Frontend: Web Recording with Real-Time ASR

**HTTPS is required** — `navigator.mediaDevices.getUserMedia()` only works on `https://` or `localhost`.

```typescript
// Check HTTPS before attempting mic access
try {
  const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
  const recorder = new MediaRecorder(stream);
  const chunks: Blob[] = [];

  recorder.ondataavailable = async (e) => {
    if (e.data.size > 0) chunks.push(e.data);

    // Send partial audio for real-time transcription
    const partialBlob = new Blob([...chunks], { type: "audio/webm" });
    const formData = new FormData();
    formData.append("audio", partialBlob);

    const res = await fetch("/api/asr", { method: "POST", body: formData });
    const { text } = await res.json();
    // update UI with partial text
  };

  recorder.onstop = async () => {
    stream.getTracks().forEach((t) => t.stop());
    const fullBlob = new Blob(chunks, { type: "audio/webm" });
    const formData = new FormData();
    formData.append("audio", fullBlob);

    const res = await fetch("/api/asr", { method: "POST", body: formData });
    const { text } = await res.json();
    // final transcription result
  };

  // 3-second chunks for real-time partial ASR
  recorder.start(3000);
} catch (err) {
  const isInsecure = location.protocol === "http:" && location.hostname !== "localhost";
  alert(
    isInsecure
      ? "麦克风需要 HTTPS 才能使用，请用 https:// 访问本站。"
      : "无法访问麦克风，请检查浏览器权限设置。"
  );
}
```

**Key pattern**: Use `recorder.start(3000)` to fire `ondataavailable` every 3 seconds, enabling real-time partial transcription. Use a busy flag (`asrBusyRef`) to prevent overlapping ASR requests.

## Streaming ASR (Optional)

ASR also supports `stream: true`, returning chunked results via SSE:

```typescript
const completion = await openai.chat.completions.create({
  model: "qwen3-asr-flash",
  messages: [/* same as above */],
  stream: true,
  // @ts-expect-error
  extra_body: { asr_options: { language: "en", enable_itn: false } },
});

let fullContent = "";
for await (const chunk of completion) {
  if (chunk.choices?.[0]?.delta?.content) {
    fullContent += chunk.choices[0].delta.content;
  }
}
```

Streaming ASR response includes `annotations` with language and emotion info:

```json
{
  "choices": [{
    "delta": {
      "annotations": [{ "type": "audio_info", "language": "zh", "emotion": "neutral" }],
      "content": "欢迎"
    }
  }]
}
```

## Notes

- For real-time voice input, non-streaming ASR with 3-second chunked recording is simpler and works well in practice.
- `enable_itn: false` disables inverse text normalization (e.g., "three" stays as text, not converted to "3").
- `language` param: `"en"`, `"zh"`, or omit to auto-detect.
