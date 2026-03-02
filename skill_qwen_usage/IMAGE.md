# Image Generation (qwen-image-max) — DashScope Native, Synchronous

Image generation uses DashScope native protocol, **not** OpenAI SDK. The call is synchronous (no streaming).

## Endpoint

```
POST ${DASHSCOPE_BASE_HOST}/api/v1/services/aigc/multimodal-generation/generation
```

Same endpoint as TTS, but without the `X-DashScope-SSE` header.

## Request

```typescript
const DASHSCOPE_HOST = process.env.DASHSCOPE_BASE_HOST!;
const DASHSCOPE_IMAGE_URL =
  `${DASHSCOPE_HOST}/api/v1/services/aigc/multimodal-generation/generation`;

const requestBody = {
  model: "qwen-image-max",
  input: {
    messages: [
      {
        role: "user",
        content: [{ text: "A cute cat sitting on a windowsill, watercolor style" }],
      },
    ],
  },
  parameters: {
    negative_prompt: "low resolution, bad quality, malformed limbs, oversaturated, blurry text",
    size: "1024*1024",        // width*height, see supported sizes below
    n: 1,                     // number of images
    prompt_extend: true,      // let the model enhance the prompt
    watermark: false,
  },
};

const response = await fetch(DASHSCOPE_IMAGE_URL, {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Authorization: `Bearer ${process.env.DASHSCOPE_API_KEY}`,
  },
  body: JSON.stringify(requestBody),
});

const data = await response.json();
```

## Response Format

The image URL is nested in the response:

```typescript
// Primary location
const imageUrl = data?.output?.choices?.[0]?.message?.content?.[0]?.image;

// Fallback location (older response format)
const fallback = data?.output?.results?.[0]?.url;

const finalUrl = imageUrl || fallback;
```

Response example:

```json
{
  "output": {
    "choices": [
      {
        "message": {
          "content": [
            {
              "image": "https://dashscope-result-bj.oss-cn-beijing.aliyuncs.com/xxx.png"
            }
          ]
        }
      }
    ]
  },
  "usage": {
    "image_count": 1
  },
  "request_id": "xxx"
}
```

## Important: OSS URL Expiration

The returned image URL is a temporary **Aliyun OSS signed URL** with ~24h TTL. For persistent storage, download it immediately:

```typescript
async function downloadImage(remoteUrl: string, filename: string): Promise<string> {
  const res = await fetch(remoteUrl);
  const buffer = Buffer.from(await res.arrayBuffer());
  const localPath = path.join(process.cwd(), "public", "images", filename);
  await fs.writeFile(localPath, buffer);
  return `/images/${filename}`;
}
```

## Supported Image Sizes

| Size | Aspect Ratio |
|------|-------------|
| `1664*928` (default) | 16:9 |
| `1472*1104` | 4:3 |
| `1328*1328` | 1:1 |
| `1104*1472` | 3:4 |
| `928*1664` | 9:16 |

Format is `width*height`（asterisk separator, not `x`）.

## curl Example

```bash
curl -X POST "${DASHSCOPE_BASE_HOST}/api/v1/services/aigc/multimodal-generation/generation" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $DASHSCOPE_API_KEY" \
  -d '{
    "model": "qwen-image-max",
    "input": {
      "messages": [
        {
          "role": "user",
          "content": [
            { "text": "A cute cat sitting on a windowsill, watercolor style" }
          ]
        }
      ]
    },
    "parameters": {
      "negative_prompt": "low resolution, bad quality",
      "size": "1024*1024",
      "n": 1,
      "prompt_extend": true,
      "watermark": false
    }
  }'
```

## Two-Step Pattern: Chat + Image

A common pattern is to first use `qwen-plus` to generate an image prompt from context (e.g., conversation), then pass it to the image API:

```typescript
// Step 1: Generate prompt via qwen-plus
const completion = await openai.chat.completions.create({
  model: "qwen-plus",
  messages: [
    {
      role: "system",
      content: "Based on the following conversation, generate a concise image description for a children's illustration. Output ONLY the description, nothing else.",
    },
    { role: "user", content: conversationText },
  ],
});
const imagePrompt = completion.choices[0]?.message?.content?.trim() || "";

// Step 2: Generate image
const imageUrl = await callQwenImageAPI(imagePrompt);
```

## Notes

- This is a **synchronous** call — it takes several seconds (typically 5-15s) to return.
- For web apps, fire-and-forget with background processing and polling is recommended.
- `negative_prompt` significantly affects quality — include common defects to avoid.
- `prompt_extend: true` lets the model enrich your prompt for better results.
