---
name: chat
description: >-
  Write correct Sarvam AI chat-completion code (Sarvam-105B and Token Factory
  open-weight models on `/v2/chat/completions`) — OpenAI-compatible API,
  streaming, reasoning mode, and the content=None gotcha. Use this skill when
  building chatbots, Q&A, agents, or Indic LLM features in Python or JS/TS.
  For a live completion in chat via MCP, use sarvam-mcp instead.
license: Apache-2.0
metadata:
  author: sarvam-ai
  version: "3.8"
---

# Chat Completions — Sarvam AI

> Live in-chat completion → [sarvam-mcp](../sarvam-mcp) (`sarvam_tools_llm_complete`). This skill = **SDK code**.

> Only need a yes/no, a label, or a score (routing, triage, moderation) and don't want to parse a chat reply? Use [prism](../prism/SKILL.md) (`sarvam-prism`, `client.decisions.create`). It is a different endpoint (`/v2/systemone`) — `sarvam-prism` is rejected by `chat.completions`.

> [!IMPORTANT]
> Auth: `api-subscription-key` header — NOT `Authorization: Bearer`. Base URL: `https://api.sarvam.ai/v1`

## Models

| Model | Context | Access | Best For |
|-------|---------|--------|----------|
| `sarvam-105b` | 128K | Serverless (`/v1` & `/v2`) | Complex Indic reasoning, coding, agentic workflows |
| `sarvam-105b-conversations` | 32K | Serverless (`/v1` & `/v2`) | Real-time chat, voice agents (reasoning off only) |
| `glm5.3` | 1M | Serverless (`/v2`) | Coding, long-horizon agents (reasoning always on) |
| `glm5.3-flash` | 1M | Serverless (`/v2`) | Fast reasoning with image input |
| `gemma4` | 256K | Serverless (`/v2`) | Text + image, low-latency answers (reasoning off by default) |
| `deepseekv4.1-flash-1017` | 1M | Serverless (`/v2`) | Long documents, text + image, cost-sensitive reasoning |
| `deepseekv4.1-flash-1017-interactive` | 1M | Serverless (`/v2`) | High-throughput (>200 tok/s) variant |
| `qwen38-27b` | 256K | Serverless (`/v2`) | Mid-size reasoning with image input and tool calling |
| `deepseekv4-pro` | 1M | Provisioned Throughput (`/v2`) | Enabled per organisation (contact support) |
| `kimi-k3.1-pro` | 1M | Provisioned Throughput (`/v2`) | Text + image + video; enabled per organisation (contact support) |

`sarvam-30b` and `sarvam-m` are **deprecated** and return `400` — migrate to `sarvam-105b` or `sarvam-105b-conversations`. Fixed-context variants (`sarvam-105b-32k`, `sarvam-30b-16k`) are retired.

Open-weight models on `/v2/chat/completions` are **GA** via `client.chat.completions_v2(...)` (Python), `client.chat.completionsV2(...)` (JS), or the OpenAI SDK pointed at `https://api.sarvam.ai/v2`. Stateless `POST /v2/responses` and serverless text embeddings (`POST /v2/embeddings`, `embeddinggemma-2`) share the same `/v2` base URL and API key.

## Quick Start (Python)

```python
from sarvamai import SarvamAI
client = SarvamAI()

response = client.chat.completions(
    model="sarvam-105b-conversations",
    messages=[{"role": "user", "content": "भारत की राजधानी क्या है?"}]
)
print(response.choices[0].message.content)
```

### Streaming (Python)

```python
for chunk in client.chat.completions(
    model="sarvam-105b-conversations",
    messages=[{"role": "user", "content": "Write a poem about India"}],
    stream=True
):
    if not chunk.choices:
        continue
    # A reasoning-only chunk can arrive before the first answer token.
    content = chunk.choices[0].delta.content
    if content:
        print(content, end="", flush=True)
```

## Quick Start (JavaScript/TypeScript)

```typescript
import { SarvamAIClient } from "sarvamai";

const client = new SarvamAIClient({ apiSubscriptionKey: process.env.SARVAM_API_KEY });

const response = await client.chat.completions({
    model: "sarvam-105b-conversations",
    messages: [{ role: "user", content: "भारत की राजधानी क्या है?" }]
});
console.log(response.choices[0].message.content);
```

### Streaming (JavaScript/TypeScript)

```typescript
const stream = await client.chat.completions({
    model: "sarvam-105b-conversations",
    messages: [{ role: "user", content: "Write a poem about India" }],
    stream: true
});

for await (const chunk of stream) {
    const content = chunk.choices[0]?.delta?.content;
    if (content) process.stdout.write(content);
}
```

### OpenAI-Compatible (both languages)

```python
from openai import OpenAI
import os
client = OpenAI(api_key=os.environ["SARVAM_API_KEY"], base_url="https://api.sarvam.ai/v1")
response = client.chat.completions.create(model="sarvam-105b-conversations", messages=[...])
```

## Gotchas

| Gotcha | Detail |
|--------|--------|
| **Authentication** | A missing or invalid key can return `403`. Check the [error code](https://docs.sarvam.ai/api/getting-started/errors-troubleshooting) and the `api-subscription-key` header before retrying. Handling only `401` misses this case. |
| **Streaming** | A chunk may have no choices or contain only `delta.reasoning_content`. Display only `delta.content` as the answer. |
| **SDK method** | Python: `client.chat.completions(...)`, JS: `client.chat.completions({...})` — no `.create()` in either. OpenAI SDK uses `.create()` as usual. |
| **JS constructor** | `new SarvamAIClient({ apiSubscriptionKey: process.env.SARVAM_API_KEY })` in Node.js. Keep the key on the server. |
| **`content` can be `None`** | Models produce `reasoning_content` before `content`. If `max_tokens` is too low, reasoning consumes the budget, `finish_reason` is `"length"`, and `content` is `None`. Omit `max_tokens`, set 500+, or disable reasoning with `reasoning_effort=None`. Check `finish_reason` before retrying with a larger budget. Verified live: this is real and a little flaky — the same short prompt at `max_tokens=500` returned `content=None` once and `content="OK"` on retry, with reasoning eating 251 of the 500 tokens that time. Don't treat 500 as a guarantee; check `reasoning_content`/`finish_reason` regardless. |
| **reasoning_effort** | Thinking is **on by default** at `"low"`. Values: `"low"\|"medium"\|"high"`, or `None` to disable reasoning entirely. NOT `thinking=True`. Reasoning tokens count toward completion tokens and billing. |
| **`sarvam-30b` now hard-errors, not just "deprecated"** | Verified live: calling it returns `400 invalid_request_error` — `"Model 'sarvam-30b' has been deprecated. Please use one of the available models instead: sarvam-105b, sarvam-105b-conversations."` It's not a soft warning; existing code on `sarvam-30b` is already broken. Migrate to `sarvam-105b` or `sarvam-105b-conversations`. |
| **`n > 1` rejected** | `n` must be `1` (or omitted) on both `/v1` and `/v2`; `n > 1` returns `400 invalid_request_error`. |
| **Open-weight models (`/v2`)** | Use `client.chat.completions_v2(...)` (Python), `client.chat.completionsV2(...)` (JS, requires a current `sarvamai` package), or the OpenAI SDK with `base_url="https://api.sarvam.ai/v2"`. Provisioned Throughput models (`deepseekv4-pro`, `kimi-k3.1-pro`) require org enablement (`400` / `404` without access). |

## Scenarios & What to Build Next

Once the user's first completion works (verify `content` is non-empty, not consumed by `reasoning_content`), briefly offer 1–2 relevant next steps based on their scenario:

| Scenario | Recommended pattern & next build |
|---|---|
| **Indic chatbot / voice agent** | Switch to `sarvam-105b-conversations` (32K, low latency) and pair with [voice-agents](../voice-agents/SKILL.md) (LiveKit/Pipecat) |
| **Coding, long-context, or multimodal** | Use `/v2/chat/completions` with `glm5.3` (1M coding), `gemma4` (256K + images), or `deepseekv4.1-flash-1017` (1M cost-efficient) |
| **Routing, triage, or moderation** | Don't parse LLM text — offload yes/no, choice, and score gates to [prism](../prism/SKILL.md) (`sarvam-prism` or multimodal `clef`) |
| **RAG over Indic docs** | Chain [doc-ai](../doc-ai/SKILL.md) (`parse`) → [embeddings](../embeddings/SKILL.md) (`embeddinggemma-2`) → `sarvam-105b` |
| **Stateless Responses API** | If migrating from OpenAI Responses, use [responses](../responses/SKILL.md) (`POST /v2/responses`) |

## Full Docs

Fetch detailed parameters, tool calling, streaming, and examples from:

- **https://docs.sarvam.ai/llms.txt** — comprehensive docs index
- [Chat Completions (V1 & V2)](https://docs.sarvam.ai/api/token-factory/chat-completions)
- [Open-Weight Models](https://docs.sarvam.ai/api/token-factory/models)
- [Model Specs](https://docs.sarvam.ai/api/getting-started/models)
- [Pricing & Rate Limits](https://docs.sarvam.ai/api/getting-started/pricing#rate-limits)
