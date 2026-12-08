---
name: voice-cloning
description: >-
  Write correct Sarvam Instant Voice Cloning (Beta) code — create/list/get/delete
  saved voices (`POST /voices/create`), synthesize speech via REST
  (`POST /voices/clone`), HTTP stream (`/voices/clone/stream`), or WebSocket
  (`/voices/clone/ws`), and detect watermarks (`/voices/watermark/detect`) across
  12 Indian languages. Use this skill when cloning a speaker's voice in Python or
  JS/TS. For standard Bulbul TTS voices, use text-to-speech instead. For live
  voice cloning in chat via MCP, use sarvam-mcp instead.
license: Apache-2.0
metadata:
  author: sarvam-ai
  version: "1.1"
---

# Instant Voice Cloning (Beta) — Sarvam AI

> Live in-chat voice cloning → [sarvam-mcp](../sarvam-mcp) (`sarvam_tools_cloned_voice_*`). This skill = **SDK / REST code**.

> Don't need a custom cloned voice? → [text-to-speech](../text-to-speech/SKILL.md) (Bulbul v4 Flash / v3).

> [!IMPORTANT]
> Auth: `api-subscription-key` header — NOT `Authorization: Bearer`. Base URL: `https://api.sarvam.ai`.
> SDK floor: Python `sarvamai>=0.1.37`, JS `sarvamai@>=1.1.12`. Only clone voices you have consent/rights to use.

## Two Cloning Paths

1. **Saved voice (recommended for reuse):** `POST /voices/create` (`client.voice_cloning.create_voice`) → returns `voice_id` (`svc-…`), then reuse `voice_id` on every generate call.
2. **Inline reference clip:** send `ref_audio` (≤10 MB, ≤15 s) on each generate call.

Generate via:
- `POST /voices/clone` (`voice_cloning.convert`) — one-shot JSON (`audio_b64` / `audio`)
- `POST /voices/clone/stream` (`voice_cloning.convert_stream`) — binary audio stream
- `GET /voices/clone/ws` (`voice_cloning_streaming`) — WebSocket incremental streaming

## Quick Start (Python)

```python
import base64, os
from sarvamai import SarvamAI

client = SarvamAI(api_subscription_key=os.environ["SARVAM_API_KEY"])

with open("reference.wav", "rb") as f:
    created = client.voice_cloning.create_voice(
        file=f,
        name="my-voice",
        language="en-IN",
    )
voice_id = created.data.voice_id

response = client.voice_cloning.convert(
    voice_id=voice_id,
    text="नमस्ते, मैं आपकी कैसे मदद कर सकता हूँ?",
    # language_code is optional — omit to auto-detect from text
)
with open("output.wav", "wb") as out:
    out.write(base64.b64decode(response.audio_b64 or response.audio))
```

## Quick Start (JavaScript/TypeScript)

```typescript
import fs from "fs";
import { SarvamAIClient } from "sarvamai";

const client = new SarvamAIClient({ apiSubscriptionKey: process.env.SARVAM_API_KEY });

const created = await client.voiceCloning.createVoice({
  file: fs.createReadStream("reference.wav"),
  name: "my-voice",
  language: "en-IN",
});
const voiceId = created.data.voiceId;

const response = await client.voiceCloning.convert({
  voiceId,
  text: "नमस्ते, मैं आपकी कैसे मदद कर सकता हूँ?",
});
fs.writeFileSync("output.wav", Buffer.from(response.audioB64 ?? response.audio, "base64"));
```

## Supported Languages (12)

`as-IN`, `bn-IN`, `en-IN`, `gu-IN`, `hi-IN`, `kn-IN`, `ml-IN`, `mr-IN`, `od-IN`, `pa-IN`, `ta-IN`, `te-IN` (cross-lingual supported: reference language doesn't need to match output language). Urdu (`ur-IN`) is not supported (`400`).

## Gotchas

| Gotcha | Detail |
|--------|--------|
| **Exactly one of `voice_id` or `ref_audio`** | Sending both or neither on `/voices/clone` returns `400`. `ref_text` is deprecated. |
| **Text & file limits** | `/voices/create`: ≤50 MB (10–15 s single clean speaker recommended). Inline `ref_audio`: ≤10 MB, ≤15 s. `text`: ≤1,000 chars on REST/HTTP stream (≤2,500 chars/msg on WebSocket). |
| **Omitting `language_code`** | Auto-detects from script; romanized Indic returns `400`. Short Assamese without `ৰ`/`ৱ` can be misdetected as Bengali — pass `as-IN` explicitly. |
| **`pace` vs `max_audio_duration`** | Mutually exclusive (`400` if both sent). `pace` is `0.5`–`2.0`. |
| **Stream codec defaults to `wav`** | `/voices/clone/stream` and `/voices/clone/ws` default to `output_audio_codec=wav` (RIFF header + PCM), changed from `mp3` on 2026-12-07. Pass `output_audio_codec="mp3"` if your client expects MP3. `/voices/clone` (REST) was already `wav`. |
| **Omitted sample rate is `22050` Hz** | `speech_sample_rate` defaults to `22050` Hz (was `24000`). For headerless codecs (`linear16`, `mulaw`, `alaw`) you must decode at that rate or set it explicitly. `opus` only works at `8000`, `16000`, `24000`, or `48000` Hz (not `22050`) and defaults to `24000` Hz. |
| **Delete path** | `DELETE /voices/delete/{voice_id}` (not `DELETE /voices/{voice_id}`). Starter plan caps orgs at 50 saved voices (`403 TIER_LIMIT_REACHED`); delete unused voices to free slots. |
| **Watermark detection** | `POST /voices/watermark/detect` checks up to 120 s (≤10 MB), is **free** (no credits), limited to 5 req/min; clips <5 s are usually `inconclusive`. |
| **Pricing** | ₹2.00 per 1,000 characters on all published plans (PAYG / Pro / Growth / Business). |

## Scenarios & What to Build Next

Once the user's first cloned clip plays cleanly, briefly suggest 1–2 next steps:

| Scenario | Recommended pattern & next build |
|---|---|
| **WhatsApp / support voice notes** | Save one agent voice via `/voices/create`, then generate replies in any of the 12 languages with `voice_id` |
| **Real-time / streaming playback** | Switch from `/voices/clone` to HTTP streaming (`POST /voices/clone/stream`) or WebSocket (`GET /voices/clone/ws`) |
| **Dubbing full videos with speaker cloning** | Use [dubbing](../dubbing/SKILL.md) to automatically transcribe, translate, clone speakers, and export video/subtitles |
| **Trust & safety / provenance checks** | Verify whether audio was synthesized by Sarvam using `POST /voices/watermark/detect` (free, 5 req/min) |

## Full Docs

- **https://docs.sarvam.ai/llms.txt** — comprehensive docs index
- [Instant Voice Cloning Overview](https://docs.sarvam.ai/api/api-guides-tutorials/voice-cloning/overview)
- [Supported Languages](https://docs.sarvam.ai/api/api-guides-tutorials/voice-cloning/supported-languages)
- [Pricing & Rate Limits](https://docs.sarvam.ai/api/getting-started/pricing#rate-limits)
