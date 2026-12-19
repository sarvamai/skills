---
name: dictate
description: >-
  Write correct Sarvam Dictate API code (`POST /v2/dictate`,
  `POST /v2/dictate/jobs`, `WSS /v2/dictate/ws`) — turn speech into clean,
  ready-to-send text, structured JSON, or meeting notes with custom vocabulary
  (up to 1,000 terms), style rules, and context across 23 languages. Use this
  skill when building dictation, voice-to-form, or voice-note cleanup features
  in Python or JS/TS. For raw verbatim ASR or diarization, use speech-to-text
  instead. For live dictation in chat via MCP, use sarvam-mcp instead.
license: Apache-2.0
metadata:
  author: sarvam-ai
  version: "1.1"
---

# Dictate — Sarvam AI

> Live in-chat dictation → [sarvam-mcp](../sarvam-mcp) (`sarvam_tools_dictate_clip` / `_dictate_job_*`). This skill = **SDK / REST code**.

> Need raw speech-to-text or speaker diarization instead of cleaned/formatted text? → [speech-to-text](../speech-to-text/SKILL.md).

> [!IMPORTANT]
> Auth: `api-subscription-key` header (or `Authorization: Bearer <key>`). Base URL: `https://api.sarvam.ai`.
> SDK floor: Python `sarvamai>=0.1.49a1`, JS `sarvamai@>=1.1.22-alpha.1` (or call `POST /v2/dictate` via multipart HTTP directly).

## Routes

| Audio | Route | Limit |
|-------|-------|-------|
| Short clip | `POST /v2/dictate` | ≤30 s, ≤10 MB file (12 MiB total body) |
| Long recording (async) | `POST /v2/dictate/jobs` (`GET`/`DELETE` `/{job_id}`) | ≤1 hour (~100 MB file upload or HTTPS `audio_url`) |
| Live microphone | `WSS /v2/dictate/ws` | Up to 3 h session, 60 s idle timeout |

Model: `dictate-v1` (tracks latest dated snapshot; pin e.g. `dictate-v1-2026-11-05` for stable behaviour).

## Quick Start (Python)

```python
import os
from sarvamai import SarvamAI

client = SarvamAI(api_subscription_key=os.environ["SARVAM_API_KEY"])

with open("note.wav", "rb") as f:
    response = client.dictate.transcribe(
        file=f,
        language_code="en-IN",  # or "auto" (default); Odia is "or-IN"
    )

print(response.text)        # cleaned, ready-to-send text
print(response.transcript)  # raw ASR transcript
print(response.degraded)    # None when cleanup succeeded
```

## Quick Start (JavaScript/TypeScript)

```typescript
import fs from "fs";
import { SarvamAIClient } from "sarvamai";

const client = new SarvamAIClient({ apiSubscriptionKey: process.env.SARVAM_API_KEY });

const response = await client.dictate.transcribe({
  file: fs.createReadStream("note.wav"),
  language_code: "en-IN",
});

console.log(response.text);       // cleaned text
console.log(response.transcript); // raw ASR transcript
console.log(response.degraded);   // null when cleanup succeeded
```

## Key Options

Send as multipart form parts (JSON-encoded strings over raw HTTP):

- `mode`: `"transcribe"` (default) | `"verbatim"` | `"translit"` | `"codemix"`
- `style`: `{"preset": "none"|"light"|"clean", "rules": "<≤2000 chars>"}`
- `vocabulary`: up to 1,000 items of `{"word": "...", "sounds_like": [...≤5], "description": "..."}`
- `context`: `{"text": "<≤2000 chars>", "reference": "<≤50000 chars>"}`
- `output_rules`: `str` (≤4,000 chars) — derives an extra `output` (e.g. JSON form or summary) from the whole recording

## Gotchas

| Gotcha | Detail |
|--------|--------|
| **Always check `degraded`** | If the LLM cleanup step fails/times out, `degraded` is non-null (`llm_timeout`, `llm_error`, `asr_error`, etc.) and `text` falls back to raw `transcript`. Degraded clips and failed jobs are **not billed**. |
| **Odia is `or-IN`** | Dictate uses `or-IN` for Odia (not `od-IN`). Supports `"auto"` (default) + 23 languages. |
| **Multipart form parts, not query params** | Over raw HTTP, send `style`, `vocabulary`, `context`, `callback` as multipart form parts holding JSON strings. Query params are ignored; empty-string parts return `400`; no trailing slash. |
| **Job polling & expiry** | Poll `GET /v2/dictate/jobs/{job_id}` every **5 s or slower** (job limit: 20 req/min on PAYG). A `Failed` job still returns HTTP `200` — check `job_state`. Results expire 7 days after completion (`404` after). |
| **No job idempotency** | Each `POST /v2/dictate/jobs` creates a new billed job. Send exactly one of `file` or `audio_url` (HTTPS, port 443/8443, no private IPs). |
| **Pricing** | ₹0.50/min PAYG (₹0.475 Pro, ₹0.45 Growth, ₹0.40 Business), silence included. |

## Scenarios & What to Build Next

Once the user's first clip works (verify `response.degraded is None` and compare `text` vs raw `transcript`), briefly suggest 1–2 next steps:

| Scenario | Recommended pattern & next build |
|---|---|
| **Voice-to-CRM / form filling** | Add `output_rules` to return structured JSON in `output.text` + `vocabulary` for customer/product names |
| **Long meetings (up to 1 hour)** | Switch to `POST /v2/dictate/jobs` with `callback` or 5 s polling for minutes + action items |
| **Live mic dictation in an app** | Connect to `WSS /v2/dictate/ws` for streaming partial text + finalized utterances after pauses |
| **Need speaker diarization or raw ASR** | Use [speech-to-text](../speech-to-text/SKILL.md) Batch API (`with_diarization=True`) instead |

## Full Docs

- **https://docs.sarvam.ai/llms.txt** — comprehensive docs index
- [Dictate API Overview](https://docs.sarvam.ai/api/api-guides-tutorials/dictate/overview)
- [API Reference — Clip](https://docs.sarvam.ai/api-reference/dictate/clip)
- [Rate limits](https://docs.sarvam.ai/api/getting-started/rate-limits)
- [Pricing & credits](https://docs.sarvam.ai/api/getting-started/pricing)
