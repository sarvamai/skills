---
name: embeddings
description: >-
  Write correct Sarvam text embeddings code (`embeddinggemma-2`, serverless on
  OpenAI-compatible `POST /v2/embeddings`) — 768-dimension unit-length vectors,
  required task prefixes for retrieval/RAG, Matryoshka truncation, and the
  `dimensions` 400 gotcha. Use this skill when building semantic search, RAG,
  clustering, or deduplication in Python or JS/TS. For live embeddings in chat
  via MCP, use sarvam-mcp instead.
license: Apache-2.0
metadata:
  author: sarvam-ai
  version: "1.1"
---

# Text Embeddings — EmbeddingGemma 2

> Live in-chat embeddings → [sarvam-mcp](../sarvam-mcp) (`sarvam_tools_embed`). This skill = **SDK / REST code**.

> [!IMPORTANT]
> Endpoint: `POST https://api.sarvam.ai/v2/embeddings` (OpenAI-compatible). Auth: `api-subscription-key` header or OpenAI SDK `api_key` (`Authorization: Bearer`).
> **Serverless** (since 2026-12-07): any Sarvam API key can call `embeddinggemma-2` — nothing to enable.

## At a Glance

- **Model ID:** `embeddinggemma-2`
- **Output:** 768-dimension, unit-length float vectors (dot product = cosine similarity)
- **Max input:** 8,192 tokens per string (~6,500 English words due to pre-tokenization estimate)
- **Pricing:** ₹2 per 1M input tokens (no output tokens billed), same on all plans

## Quick Start (Python — OpenAI SDK)

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["SARVAM_API_KEY"],
    base_url="https://api.sarvam.ai/v2",
)

response = client.embeddings.create(
    model="embeddinggemma-2",
    input=[
        "task: search result | query: how do I reset my password",
        "title: none | text: To reset your password, open Settings > Security.",
    ],
)

query, document = (item.embedding for item in response.data)
similarity = sum(q * d for q, d in zip(query, document))
print(f"cosine similarity: {similarity:.3f}")
```

## Quick Start (JavaScript/TypeScript — OpenAI SDK)

```typescript
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.SARVAM_API_KEY,
  baseURL: "https://api.sarvam.ai/v2",
});

const response = await client.embeddings.create({
  model: "embeddinggemma-2",
  input: [
    "task: search result | query: how do I reset my password",
    "title: none | text: To reset your password, open Settings > Security.",
  ],
});

const [query, document] = response.data.map((item) => item.embedding);
const similarity = query.reduce((sum, q, i) => sum + q * document[i], 0);
console.log(`cosine similarity: ${similarity.toFixed(3)}`);
```

## Task Prefixes (Required for Best Quality)

The API does **not** add prefixes automatically. Prepend one to every string:

| Use | Prefix |
|-----|--------|
| Search / retrieval query | `task: search result \| query: ` |
| Document / passage indexed | `title: none \| text: ` (or `title: {title} \| text: `) |
| Question answering | `task: question answering \| query: ` |
| Fact checking | `task: fact checking \| query: ` |
| Classification | `task: classification \| query: ` |
| Clustering | `task: clustering \| query: ` |
| Semantic similarity | `task: sentence similarity \| query: ` |
| Code retrieval | `task: code retrieval \| query: ` |

## Gotchas

| Gotcha | Detail |
|--------|--------|
| **`dimensions` returns `400`** | Not supported. To store 512/256/128-dim vectors, slice `vec[:n]` client-side and re-normalize to unit length. |
| **`encoding_format`** | Only `"float"` (default) or `"base64"` (768 little-endian float32 values). Any other value returns `400`. |
| **Token limit is pre-estimated high** | Checked before tokenization at ~1.25 tokens/English word; a ~7,000-word string can fail with `400` ("Estimated tokens exceed 8192"). Keep chunks under ~6,500 words. |
| **Empty list & text-only** | `input=[]` returns `400`. Image embeddings are not supported. |
| **Auth errors are `403`** | Invalid/missing key returns `403 invalid_api_key_error` on the model APIs (not `401`). Dubbing, Document Translation, Document AI and the voice library return `401` instead. |

## Scenarios & What to Build Next

Once the user verifies their first embeddings call (check `len(vec) == 768` and query/doc cosine similarity > 0), briefly suggest 1–2 next steps:

| Scenario | Recommended pattern & next build |
|---|---|
| **Indic PDF / scan RAG pipeline** | Parse PDFs/scans with [doc-ai](../doc-ai/SKILL.md), chunk under ~6,500 words, embed with `title: ... \| text: ` prefix, and answer with [chat](../chat/SKILL.md) (`sarvam-105b`) |
| **Lower vector storage cost** | Truncate vectors client-side to 512 / 256 / 128 dims and re-normalize to unit length |
| **Semantic clustering / dedup** | Switch prefix to `task: clustering \| query: ` or `task: sentence similarity \| query: ` |
| **Hybrid search + reranking/gating** | Gate retrieved chunks for relevance with [prism](../prism/SKILL.md) (`noul` yes/no probability) before calling the LLM |

## Full Docs

- **https://docs.sarvam.ai/llms.txt** — comprehensive docs index
- [EmbeddingGemma 2 Model Page](https://docs.sarvam.ai/api/token-factory/models/embeddinggemma-2)
- [Rate limits](https://docs.sarvam.ai/api/getting-started/rate-limits)
- [Pricing & credits](https://docs.sarvam.ai/api/getting-started/pricing)
