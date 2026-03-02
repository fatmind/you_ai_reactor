---
name: using-aliyun-qwen-apis
description: Guides calling Aliyun Qwen (百炼) APIs in Node.js/TypeScript projects, covering text chat, TTS, ASR, and image generation. Includes region switching (Beijing/Singapore), streaming patterns, OpenAI-compatible SDK usage, and browser prerequisites like HTTPS for microphone access. Use when working with DashScope, Qwen, or Aliyun AI model APIs.
---

# Using Aliyun Qwen (百炼) APIs

Aliyun Qwen APIs are accessed via **DashScope** endpoints. There are two calling patterns:

| Pattern | APIs | SDK |
|---------|------|-----|
| **OpenAI-compatible** | Chat, ASR | `openai` npm package |
| **DashScope native** | TTS, Image Generation | Raw `fetch` |

## Environment Variables

```bash
DASHSCOPE_API_KEY=sk-xxx
# Beijing (default): https://dashscope.aliyuncs.com
# Singapore:         https://dashscope-intl.aliyuncs.com
DASHSCOPE_BASE_HOST=https://dashscope.aliyuncs.com
```

**Beijing and Singapore use different API Keys.** Get yours at: https://help.aliyun.com/zh/model-studio/get-api-key

## Two Endpoint Patterns

OpenAI-compatible (Chat / ASR):

```
${DASHSCOPE_BASE_HOST}/compatible-mode/v1
```

DashScope native (TTS / Image):

```
${DASHSCOPE_BASE_HOST}/api/v1/services/aigc/multimodal-generation/generation
```

## API Quick Reference

| API | Model | Protocol | Streaming | Details |
|-----|-------|----------|-----------|---------|
| Text Chat | `qwen-plus` | OpenAI SDK | Yes (`stream: true`) | [CHAT.md](CHAT.md) |
| TTS | `qwen3-tts-flash` | Raw fetch + SSE | Yes (`X-DashScope-SSE: enable`) | [TTS.md](TTS.md) |
| ASR | `qwen3-asr-flash` | OpenAI SDK | Optional | [ASR.md](ASR.md) |
| Image Gen | `qwen-image-max` | Raw fetch | No (synchronous) | [IMAGE.md](IMAGE.md) |

Model list: https://help.aliyun.com/zh/model-studio/getting-started/models

## Prerequisites for Web Audio

- **HTTPS required**: `navigator.mediaDevices.getUserMedia()` only works on `https://` or `localhost`. Non-HTTPS deployment will block microphone access.
- **MediaRecorder**: Use `recorder.start(3000)` for 3-second chunk intervals, enabling real-time partial ASR while recording.
- **AudioContext for TTS playback**: TTS returns base64 PCM (16-bit, 24kHz). Use `AudioContext` to decode and schedule chunks for gapless streaming playback.

## Dependency

```bash
npm install openai
```

Only the `openai` package is needed. TTS and Image Gen use raw `fetch` (no extra SDK).
