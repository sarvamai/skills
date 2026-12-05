---
name: voice-agents
description: >-
  Build real-time Indic voice agents with Sarvam STT/TTS/LLM on LiveKit or
  Pipecat (Python), plus JS/TS custom-pipeline notes. Use this skill when
  creating phone bots, IVR, or always-on conversational voice apps. For
  one-shot in-chat voice reply or dubbing via MCP, use sarvam-mcp instead.
license: Apache-2.0
metadata:
  author: sarvam-ai
  version: "3.5"
---

# Voice Agents — Sarvam AI

> One-shot in-chat voice/dub → [sarvam-mcp](../sarvam-mcp) (`sarvam_tools_voice` / `_dub`). This skill = **LiveKit/Pipecat agent code**.

> [!IMPORTANT]
> Auth: `api-subscription-key` header — NOT `Authorization: Bearer`. Env var: `SARVAM_API_KEY`

## LiveKit Quick Start

```bash
pip install "livekit-agents[sarvam,silero]" python-dotenv
```

```python
from livekit.agents import JobContext, WorkerOptions, cli
from livekit.agents.voice import Agent, AgentSession
from livekit.plugins import sarvam

class VoiceAgent(Agent):
    def __init__(self) -> None:
        super().__init__(
            instructions="You are a helpful voice assistant. Be friendly, concise, and conversational.",
            stt=sarvam.STTRealtime(
                language="hi-IN",     # caller's main language; "auto" to detect it
                model="saaras:v4",
                mode="codemix",       # keeps English words, IDs in Latin script
                stream_type="fast",   # lowest-latency server flush profile
            ),
            llm=sarvam.LLM(model="sarvam-105b"),
            tts=sarvam.TTS(
                target_language_code="en-IN",
                model="bulbul:v4-flash",
                speaker="simran_en_customer",
            ),
        )

    async def on_enter(self):
        self.session.generate_reply()

async def entrypoint(ctx: JobContext):
    # Do NOT pass vad= — VAD is handled internally by the Sarvam plugin
    session = AgentSession(
        vad=None,                   # Sarvam handles VAD internally
        turn_handling={
            "turn_detection": "stt",
            # LiveKit also waits for Sarvam's final transcript, which lands about
            # 0.2-0.25s after end of speech, so a lower value saves almost nothing.
            "endpointing": {"min_delay": 0.2},
        },
    )
    await session.start(agent=VoiceAgent(), room=ctx.room)

if __name__ == "__main__":
    cli.run_app(WorkerOptions(entrypoint_fnc=entrypoint))
```

Run with `lk agent dev agent.py`, test with `lk agent console agent.py` (LiveKit CLI 2.16.4+, `livekit-agents` 1.9.0+). On older CLIs, `python agent.py dev` still works.

## Pipecat Quick Start

```bash
pip install "pipecat-ai[daily,sarvam]" python-dotenv loguru
```

```python
import os
from pipecat.pipeline.pipeline import Pipeline
from pipecat.processors.aggregators.llm_context import LLMContext
from pipecat.processors.aggregators.llm_response_universal import LLMContextAggregatorPair
from pipecat.services.sarvam.stt import SarvamSTTService
from pipecat.services.sarvam.tts import SarvamTTSService
from pipecat.services.sarvam.llm import SarvamLLMService

stt = SarvamSTTService(
    api_key=os.getenv("SARVAM_API_KEY"),
    language="hi-IN",     # caller's main language; "auto" to detect it
    model="saaras:v4",
    mode="codemix"        # "transcribe", "translate", "verbatim", "translit"
)
tts = SarvamTTSService(
    api_key=os.getenv("SARVAM_API_KEY"),
    settings=SarvamTTSService.Settings(
        model="bulbul:v4-flash",
        voice="simran_en_customer",  # persona ID — not a v3 short name
        language="en-IN",
        pace=1.0,
    ),
)
llm = SarvamLLMService(
    api_key=os.getenv("SARVAM_API_KEY"),
    settings=SarvamLLMService.Settings(model="sarvam-105b"),
)

messages = [{"role": "system", "content": "You are a friendly AI assistant. Keep responses brief."}]
context_aggregator = LLMContextAggregatorPair(LLMContext(messages))

pipeline = Pipeline([
    transport.input(),            # Daily or WebRTC transport
    stt,
    context_aggregator.user(),
    llm,
    tts,
    transport.output(),
    context_aggregator.assistant(),
])
```

## JavaScript/TypeScript Note

LiveKit and Pipecat agents are Python-only. For JS/TS voice pipelines, use the individual SDK methods directly:

```typescript
import { SarvamAIClient } from "sarvamai";
const client = new SarvamAIClient({ apiSubscriptionKey: "YOUR_SARVAM_API_KEY" });

// STT: client.speechToText.transcribe({...})
// TTS: client.textToSpeech.convertStream({...})  // returns BinaryResponse
// LLM: client.chat.completions({...})
```

## Gotchas

| Gotcha | Detail |
|--------|--------|
| **LiveKit: no `vad=`** | Do NOT pass a VAD plugin (e.g. `vad=silero.VAD.load()`) to `AgentSession` — VAD is handled internally by the Sarvam plugin, so `vad=None` is the only value that makes sense. Set `turn_handling={"turn_detection": "stt", "endpointing": {"min_delay": 0.2}}` instead. `min_endpointing_delay` is the deprecated keyword. |
| **LiveKit: `flush_signal=True`** | Required on `sarvam.STT` (the non-realtime plugin) for speech start/end events and proper turn-taking. `sarvam.STTRealtime` needs nothing extra: its server VAD emits the turn boundaries, and it has no `flush_signal` argument. |
| **TTS voice params differ by plugin** | LiveKit (`livekit-plugins-sarvam` through 1.5.2): `target_language_code` + `speaker`. `language_code=` on `sarvam.TTS()` is rejected. Pipecat (1.0): `settings=SarvamTTSService.Settings(voice=..., language=..., model=...)` — `voice`, not `speaker`, and not bare constructor kwargs. |
| **v4 speakers are persona IDs** | `model="bulbul:v4-flash"` needs `voice_language_style` (`simran_en_customer`, `aparna_hi_customer`). Short names (`shubh`, `anand`, `priya`) 400. LiveKit defaults a missing speaker to `anushka` when the model is not v3 — always pass `speaker`. Hindi: `aparna_hi_customer`. Tamil: `gokul_ta_narration`. No v4 personas for `ml-IN` / `od-IN` — use `bulbul:v3` there. |
| **Pipecat class names** | `SarvamSTTService`/`SarvamTTSService`/`SarvamLLMService` from `pipecat.services.sarvam.stt/.tts/.llm` — NOT `SarvamSTT`. LLM model goes in `SarvamLLMService.Settings(model=...)`, system prompt in `LLMContext` messages. |
| **`sarvam-30b` is deprecated — and now hard-errors at the API** | Verified live: calling `sarvam-30b` via the chat API now returns `400`: `"Model 'sarvam-30b' has been deprecated. Please use one of the available models instead: sarvam-105b, sarvam-105b-conversations."` A Pipecat pipeline built on `sarvam-30b` will still *construct* fine (see below) but every LLM turn will start failing at runtime — this isn't a future risk, it's already broken if you're on it. |
| **`sarvam-105b-conversations` may not be in your installed Pipecat's allowlist yet** | Sarvam ships `sarvam-105b-conversations` — a 32K-context variant post-trained specifically for real-time dialogue/voice agents, i.e. the slot `sarvam-30b` used to fill. Verified live against `pipecat-ai==0.0.108`: `SarvamLLMService._SUPPORTED_MODELS` is `frozenset({"sarvam-105b", "sarvam-105b-32k", "sarvam-30b", "sarvam-30b-16k"})` — it does **not** include `sarvam-105b-conversations` yet, and constructing `SarvamLLMService(settings=SarvamLLMService.Settings(model="sarvam-105b-conversations"))` raises `ValueError: Unsupported Sarvam LLM model 'sarvam-105b-conversations'. Allowed values: sarvam-105b, sarvam-105b-32k, sarvam-30b, sarvam-30b-16k.` immediately. Also note the same allowlist still happily accepts `sarvam-30b`/`sarvam-30b-16k` at construction time even though those are now dead at the API level (see row above) — construction succeeding is not a signal the model works. Check your installed `pipecat-ai` version's allowlist before switching to `sarvam-105b-conversations`; use plain `sarvam-105b` if it's not there yet. |
| **`max_tokens` budget** | Sarvam models reason internally. Don't set low `max_tokens` or `content` will be `None`. Omit, set 500+, or disable with `reasoning_effort="none"` (the string; `None`/`null` is the old spelling the docs no longer use). |
| **TTS pitch/loudness** | On `bulbul:v4-flash`, `pitch` is −0.5–0.5 and `loudness` is 0.1–2.5. Bulbul v3 now accepts them too (live-verified 2026-10-06); `pace` is 0.5–2.0. Out-of-range values return 400. |
| **STT WebSocket codecs** | Only `wav`/`pcm` — no MP3/AAC/OGG for streaming. |
| **HTTP Stream for TTS** | `convert_stream` returns binary audio directly (no base64), better for pipelines. |
| **Telephony** | For phone agents (e.g. Exotel), set `audio_in_sample_rate=8000` and `audio_out_sample_rate=8000` to match telephony audio. |

## Full Docs

Fetch framework integration guides, environment setup, and advanced patterns from:

- **https://docs.sarvam.ai/llms.txt** — comprehensive docs index
- [LiveKit Guide](https://docs.sarvam.ai/api/integration/build-voice-agent-with-live-kit)
- [Pipecat Guide](https://docs.sarvam.ai/api/integration/build-voice-agent-with-pipecat)
- [Bulbul v4 Flash voices](https://docs.sarvam.ai/api/api-guides-tutorials/text-to-speech/voices)
- [Rate Limits](https://docs.sarvam.ai/api/ratelimits)
