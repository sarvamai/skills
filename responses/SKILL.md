---
name: responses
description: >-
  Write correct Sarvam Responses API code (`POST /v2/responses`) — stateless
  generation, flat function tool schemas, per-model reasoning.effort rules,
  logprobs with `include`, and SSE streaming without `[DONE]`. Use this skill
  when using the OpenAI-compatible Responses API in Python or JS/TS. For
  standard Chat Completions (`/v1` or `/v2`), use chat instead. For live
  Responses calls in chat via MCP, use sarvam-mcp instead.
license: Apache-2.0
metadata:
  author: sarvam-ai
  version: "1.2"
---

# Responses API — Sarvam AI

> Live in-chat Responses call → [sarvam-mcp](../sarvam-mcp) (`sarvam_tools_responses_create`). This skill = **SDK / REST code**.

> Prefer standard Chat Completions (`messages`)? → [chat](../chat/SKILL.md).

> [!IMPORTANT]
> Endpoint: `POST https://api.sarvam.ai/v2/responses` (stateless). Auth: `api-subscription-key` header (or `Authorization: Bearer <key>`).
> **Always set `max_output_tokens`** — there is no default cap on this route.

## Supported Models

- **Serverless:** `sarvam-105b`, `sarvam-105b-conversations`, `glm5.3`, `glm5.3-flash`, `gemma4`, `deepseekv4.1-flash-1214`, `deepseekv4.1-flash-1017`, `deepseekv4.1-flash-1017-interactive`, `qwen38-27b`
- **Provisioned Throughput (enabled per org):** `deepseekv4-pro`, `kimi-k3.1-pro`

Check `GET https://api.sarvam.ai/v2/models` (no API key needed) for live Token Factory model IDs and context limits.

## Quick Start (Python)

```python
import os
from sarvamai import SarvamAI

client = SarvamAI(api_subscription_key=os.environ["SARVAM_API_KEY"])

response = client.responses.create(
    model="glm5.3",
    input="Explain database indexing in three short points.",
    store=False,
    max_output_tokens=2048,
)
print(response.output)
```

## Quick Start (JavaScript/TypeScript)

```typescript
import { SarvamAIClient } from "sarvamai";

const client = new SarvamAIClient({ apiSubscriptionKey: process.env.SARVAM_API_KEY });

const response = await client.responses.create({
  model: "glm5.3",
  input: "Explain database indexing in three short points.",
  store: false,
  max_output_tokens: 2048,
});
console.log(response.output);
```

## Gotchas

| Gotcha | Detail |
|--------|--------|
| **Strictly stateless** | Omit `store` or set `store=False`. `store=True`, `previous_response_id`, `conversation`, `background=True`, `max_tool_calls`, `prompt`, and `item_reference` all return `400`. `GET /v2/responses/{id}` always returns `404`; `GET /v2/responses` and `DELETE /v2/responses/{id}` return `405`. Replay the full conversation in `input`. |
| **Flat tool schema only** | Tools must be flat: `{"type": "function", "name": "...", "description": "...", "parameters": {...}}`. The nested Chat Completions shape (`{"type": "function", "function": {...}}`) returns `400`. |
| **Input text part type** | For structured parts inside `input`, use `{"type": "input_text", "text": "..."}` — NOT `{"type": "text"}`. |
| **Per-model `reasoning.effort`** | `glm5.3` / `glm5.3-flash`: `"low"` or `"high"` only (literal `"max"` returns `400`; omit for default). `gemma4`: `"low"` or `"high"` (off if omitted). `deepseek*`: `"none"`, `"low"`, `"high"`, `"max"`. `kimi-k3.1-pro`: `"low"`, `"medium"`, `"high"`, `"max"` (`"none"` → `400`). |
| **No default `max_output_tokens`** | Omitting `max_output_tokens` allows unbounded generation (reasoning tokens count toward it). Always set it explicitly. |
| **Logprobs require `include`** | Send `top_logprobs` together with `include=["message.output_text.logprobs"]` (otherwise logprobs come back empty). Rejected (`400`) on `glm5.3`, `gemma4`, and `kimi-k3.1-pro`. |
| **Unsupported open-weight fields** | Sending `n` (even `n=1`), `stop`, `logprobs`, or `repetition_penalty` returns `400` on open-weight models. `top_k` returns `400` on `glm5.3`, `kimi-k3.1-pro`, `qwen38-27b`, and `deepseekv4.1-flash-1017` (`-interactive` accepts it). |
| **Streaming has no `[DONE]`** | With `stream=True`, streams end on `response.completed`, `response.incomplete`, or `response.failed` (no `[DONE]` sentinel; usage is on the terminal event). |

## Scenarios & What to Build Next

Once the user's first response succeeds (verify `max_output_tokens` is set and `output` contains the expected `message` item), briefly suggest 1–2 next steps:

| Scenario | Recommended pattern & next build |
|---|---|
| **Agentic tool loop** | Add flat `tools` definitions (`{type: "function", name, parameters}`) and replay tool outputs in `input` |
| **Structured JSON extraction** | Pass `text={"format": {"type": "json_schema", ...}}` (remember `qwen38-27b` needs `reasoning.effort="none"`) |
| **Streaming UI** | Set `stream=True` and handle `response.completed` / `response.incomplete` / `response.failed` events |
| **Simple classification / gating** | Replace text generation with calibrated probabilities via [prism](../prism/SKILL.md) (`sarvam-prism` / `clef`) |

## Full Docs

- **https://docs.sarvam.ai/llms.txt** — comprehensive docs index
- [Responses API Guide](https://docs.sarvam.ai/api/token-factory/responses-api)
- [API Reference — `POST /v2/responses`](https://docs.sarvam.ai/api-reference/responses/create)
- [Pricing & Rate Limits](https://docs.sarvam.ai/api/getting-started/pricing#rate-limits)
