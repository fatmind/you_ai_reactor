# TTS (qwen3-tts-flash) — DashScope Native, SSE Streaming

TTS **does not** use OpenAI SDK. It uses DashScope native protocol with SSE streaming.

## Endpoint

```
POST ${DASHSCOPE_BASE_HOST}/api/v1/services/aigc/multimodal-generation/generation
```

## Server-Side Call (Node.js)

```typescript
const DASHSCOPE_HOST = process.env.DASHSCOPE_BASE_HOST!;
const DASHSCOPE_TTS_URL =
  `${DASHSCOPE_HOST}/api/v1/services/aigc/multimodal-generation/generation`;

const ttsResponse = await fetch(DASHSCOPE_TTS_URL, {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Authorization: `Bearer ${process.env.DASHSCOPE_API_KEY}`,
    "X-DashScope-SSE": "enable",   // REQUIRED for streaming
  },
  body: JSON.stringify({
    model: "qwen3-tts-flash",
    input: {
      text: "Hello, how are you today?",
      voice: "Cherry",              // voice preset
      language_type: "English",     // or "Chinese"
    },
  }),
});
```

**Key header**: `"X-DashScope-SSE": "enable"` — without this, the response will not stream.

## SSE Response Format

Each SSE event's `data` field contains JSON like:

```json
{
  "output": {
    "audio": {
      "data": "<base64-encoded-PCM>"
    },
    "finish_reason": null
  }
}
```

Final event has `"finish_reason": "stop"` and optionally `"audio": { "url": "..." }`.

## Parsing SSE and Forwarding to Client (Next.js)

```typescript
import { NextRequest } from "next/server";

export async function POST(req: NextRequest) {
  const { text, voice = "Cherry", language = "English" } = await req.json();

  const ttsResponse = await fetch(DASHSCOPE_TTS_URL, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${process.env.DASHSCOPE_API_KEY}`,
      "X-DashScope-SSE": "enable",
    },
    body: JSON.stringify({
      model: "qwen3-tts-flash",
      input: { text: text.trim(), voice, language_type: language },
    }),
  });

  const encoder = new TextEncoder();
  const reader = ttsResponse.body!.getReader();
  const decoder = new TextDecoder();

  const stream = new ReadableStream({
    async start(controller) {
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

          try {
            const parsed = JSON.parse(jsonStr);
            const audioData = parsed?.output?.audio?.data;
            const finishReason = parsed?.output?.finish_reason;

            if (audioData) {
              controller.enqueue(
                encoder.encode(`data: ${JSON.stringify({ audio_data: audioData })}\n\n`)
              );
            }
            if (finishReason === "stop") {
              controller.enqueue(
                encoder.encode(`data: ${JSON.stringify({ done: true })}\n\n`)
              );
            }
          } catch { /* skip unparseable */ }
        }
      }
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

## Frontend: Streaming PCM Playback via AudioContext

TTS returns **base64-encoded raw PCM** (16-bit signed, little-endian, 24kHz mono). Use `AudioContext` to decode and play chunks as they arrive:

```typescript
const SAMPLE_RATE = 24000;
const ctx = new AudioContext({ sampleRate: SAMPLE_RATE });
let nextTime = 0;

const res = await fetch("/api/tts", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ text: "Hello world" }),
});

const reader = res.body!.getReader();
const decoder = new TextDecoder();
let sseBuffer = "";

while (true) {
  const { done, value } = await reader.read();
  if (done) break;

  sseBuffer += decoder.decode(value, { stream: true });
  const lines = sseBuffer.split("\n");
  sseBuffer = lines.pop() || "";

  for (const line of lines) {
    const trimmed = line.trim();
    if (!trimmed.startsWith("data:")) continue;
    const jsonStr = trimmed.slice(5).trim();
    if (!jsonStr || jsonStr === "[DONE]") continue;

    const parsed = JSON.parse(jsonStr);
    if (parsed.audio_data && ctx.state !== "closed") {
      // Decode base64 → Uint8Array
      const raw = atob(parsed.audio_data);
      const pcm = new Uint8Array(raw.length);
      for (let i = 0; i < raw.length; i++) pcm[i] = raw.charCodeAt(i);

      // Convert 16-bit PCM to Float32 AudioBuffer
      const numSamples = pcm.length / 2;
      const buf = ctx.createBuffer(1, numSamples, SAMPLE_RATE);
      const ch = buf.getChannelData(0);
      const dv = new DataView(pcm.buffer, pcm.byteOffset, pcm.byteLength);
      for (let i = 0; i < numSamples; i++) {
        ch[i] = dv.getInt16(i * 2, true) / 32768;
      }

      // Schedule for gapless playback
      const src = ctx.createBufferSource();
      src.buffer = buf;
      src.connect(ctx.destination);
      const t = Math.max(ctx.currentTime, nextTime);
      src.start(t);
      nextTime = t + buf.duration;
    }
  }
}
```

## curl Example

```bash
curl -X POST "${DASHSCOPE_BASE_HOST}/api/v1/services/aigc/multimodal-generation/generation" \
  -H "Authorization: Bearer $DASHSCOPE_API_KEY" \
  -H "Content-Type: application/json" \
  -H "X-DashScope-SSE: enable" \
  -d '{
    "model": "qwen3-tts-flash",
    "input": {
      "text": "Hello, welcome to Aliyun.",
      "voice": "Cherry",
      "language_type": "English"
    }
  }'
```

## Notes

- Audio format: **16-bit signed PCM, little-endian, 24kHz, mono**.
- `voice` presets include: `Cherry`, `Serena`, etc. See DashScope docs for full list.
- `language_type`: `"Chinese"` or `"English"`.
- DashScope SSE lines may include `id:` and `event:` prefixes — skip those, only parse `data:` lines.
- Production tip: cache complete PCM as WAV blob per turn-id to avoid repeated API calls.
