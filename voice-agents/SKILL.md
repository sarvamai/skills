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
  version: "3.7"
---

# Voice Agents — Sarvam AI

> One-shot in-chat voice/dub → [sarvam-mcp](../sarvam-mcp) (`sarvam_tools_voice` / `_dub`). Managed no-code Sarvam Voice Agents (deployments, phone numbers, campaigns, analytics) have a separate hosted MCP at `https://mcp.sarvam.ai/voice-agents`. This skill = **LiveKit/Pipecat agent code**.

> [!IMPORTANT]
> Auth: `api-subscription-key` header — NOT `Authorization: Bearer`. Env var: `SARVAM_API_KEY`

## LiveKit Quick Start

```bash
pip install "livekit-agents[sarvam]>=1.9.1,<2" python-dotenv
```

Also list the packages in a `requirements.txt` next to the agent: `lk agent dev` uses it to recognise the folder as an agent project (a `pyproject.toml` works too) and stops with "no agent project detected" without it.

```python
from livekit.agents import AgentServer, JobContext, cli
from livekit.agents.voice import Agent, AgentSession
from livekit.plugins import sarvam

class VoiceAgent(Agent):
    def __init__(self) -> None:
        super().__init__(
            instructions="You are a helpful voice assistant. Be friendly, concise, and conversational.",
            stt=sarvam.STTRealtime(
                language="auto",    # auto-detect; or "en-IN", "hi-IN", "ta-IN", ... ("unknown" raises ValueError)
                model="saaras:v4",  # STTRealtime's own default is the older realtime model — always pass this
                mode="transcribe",
                stream_type="fast", # partials about every 320 ms ("balanced": about every 640 ms)
                keyterms=["Sahaj Finance"],  # optional, saaras:v4 only
            ),
            llm=sarvam.LLM(model="sarvam-105b-conversations"),
            tts=sarvam.TTS(
                target_language_code="en-IN",
                model="bulbul:v4-flash",
                speaker="simran_en_customer",
            ),
        )

    async def on_enter(self):
        self.session.generate_reply()

# `lk agent dev` and `lk agent console` look for this AgentServer
server = AgentServer()

@server.rtc_session()
async def entrypoint(ctx: JobContext):
    session = AgentSession(
        vad=None,   # Sarvam STT runs its own VAD; leaving vad out installs LiveKit's Silero VAD
        turn_handling={"turn_detection": "stt"},   # let Sarvam STT handle turn detection
    )
    await session.start(agent=VoiceAgent(), room=ctx.room)

if __name__ == "__main__":
    cli.run_app(server)
```

Run with `lk agent dev agent.py` (or `python agent.py dev`), test with `lk agent console agent.py`.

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
    language="unknown",   # auto-detect; or "hi-IN", "ta-IN", etc.
    model="saaras:v4",
    mode="transcribe"     # or "translate" for speech-to-English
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
    settings=SarvamLLMService.Settings(model="sarvam-105b", reasoning_effort="none"),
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

For browser microphone capture and PCM playback over your own WebSocket or backend (for example a Realtime voice agent), use `@sarvam/realtime-audio`: `startMic(16000, onFrame)` captures mono PCM16 and `PcmPlayer` plays streamed replies. It opens no connection — you send and receive the audio. Don't put the API key in browser code; connect the browser to your own backend.

## Gotchas

| Gotcha | Detail |
|--------|--------|
| **LiveKit: `vad=None`, not the plugin's own VAD** | Pass `vad=None` to `AgentSession` — Sarvam STT runs its own server-side VAD. Leaving `vad` out installs LiveKit's Silero VAD, and two VADs disagree about turn boundaries. Set `turn_handling={"turn_detection": "stt"}` (not the old top-level `turn_detection=` argument). |
| **LiveKit: use `sarvam.STTRealtime`, not `sarvam.STT`** | `STTRealtime(language="auto", model="saaras:v4", mode="transcribe", stream_type="fast")` gives partials and barge-in. Its own default model is the older realtime model, so always pass `model="saaras:v4"`. `language="unknown"` raises `ValueError` — use `"auto"` or a code (`en-IN`, the 22 scheduled Indian languages; Odia is `or-IN` here, `od-IN` on TTS). `keyterms=[...]` works on `saaras:v4` only; mid-call `update_options(keyterms=[...])` needs `livekit-plugins-sarvam` 1.9.1+. Since 1.9.2 a closed STT socket raises `WebSocketCloseError` (an `APIConnectionError`, not `APIStatusError`). |
| **TTS voice params differ by plugin** | LiveKit (`livekit-plugins-sarvam` 1.9.x): `target_language_code` + `speaker`. `language_code=` on `sarvam.TTS()` is rejected. Pipecat (1.19): `settings=SarvamTTSService.Settings(voice=..., language=..., model=...)` — `voice`, not `speaker`, and not bare constructor kwargs. |
| **v4 speakers are persona IDs** | `model="bulbul:v4-flash"` needs `voice_language_style` (`simran_en_customer`, `aparna_hi_customer`). Short names (`shubh`, `anand`, `priya`) 400. LiveKit defaults a missing speaker to `anushka` when the model is not v3 — always pass `speaker`. Hindi: `aparna_hi_customer`. Tamil: `gokul_ta_narration`. No v4 personas for `ml-IN` / `od-IN` — use `bulbul:v3` there. |
| **Pipecat class names** | `SarvamSTTService`/`SarvamTTSService`/`SarvamLLMService` from `pipecat.services.sarvam.stt/.tts/.llm` — NOT `SarvamSTT`. LLM model goes in `SarvamLLMService.Settings(model=...)`, system prompt in `LLMContext` messages. |
| **`sarvam-30b` is deprecated — and now hard-errors at the API** | Verified live: calling `sarvam-30b` via the chat API now returns `400`: `"Model 'sarvam-30b' has been deprecated. Please use one of the available models instead: sarvam-105b, sarvam-105b-conversations."` A Pipecat pipeline built on `sarvam-30b` now fails at construction with `ValueError` (it is a retired name) — this isn't a future risk, it's already broken if you're on it. |
| **`sarvam-105b` reasons by default — send `reasoning_effort="none"` for voice** | `sarvam-105b` reasons before every reply unless you pass the string `"none"`, which delays the first word (Pipecat docs: 8.9 s → 0.3 s time to first token). `reasoning_effort=None` means "don't send the field", so reasoning stays on. Pipecat logs a warning on the first request until you set it; the LiveKit plugin already sends `"none"` for `sarvam-105b` unless you set `reasoning_effort` yourself. |
| **Pipecat LLM model allowlist (`pipecat-ai` 1.19)** | `SarvamLLMService` accepts `sarvam-105b` (default), `sarvam-105b-conversations`, `gemma4`, `glm5.3`, `glm5.3-flash`, `deepseekv4.1-flash`, `deepseekv4.1-flash-1017`, `deepseekv4.1-flash-1017-interactive` and, since `pipecat-ai` 1.19.0, `qwen38-27b`. Anything else (including the retired `sarvam-30b`, `sarvam-30b-16k`, `sarvam-105b-32k`, `sarvam-m`) raises `ValueError` at construction. Only `sarvam-105b-conversations` goes to `/v1`; every other model goes to `/v2`. Images only on `gemma4` and `qwen38-27b`. `max_completion_tokens` is sent as `max_tokens` since `pipecat-ai` 1.19.0; earlier versions drop it silently. |
| **LiveKit LLM model set** | `sarvam.LLM()` defaults to `sarvam-105b` and accepts only `sarvam-105b`, `sarvam-105b-conversations`, `gemma4` and `glm5.2`; `glm5.3`/`glm5.3-flash` raise `ValueError`. `glm5.2` is still accepted by the plugin but the API answers 404 (`glm5.2 has been deprecated`), so don't use it. `reasoning_effort` and `wiki_grounding` are dropped silently on models that don't take them; images raise `ValueError` on every model but `gemma4`; `tool_choice` without tools raises `ValueError`. |
| **Pipecat TTS default changed in 1.19** | `bulbul:v4-flash` is the default TTS model since `pipecat-ai` 1.19.0 (before: `bulbul:v3`); a v3 voice with no `model` stays on `bulbul:v3`. `bulbul:v2` is rejected by the API (400 deprecated). `Settings(dict_id="p_…")` applies a pronunciation dictionary on v3 and v4-flash. Set `model="bulbul:v4-flash"` explicitly so the model doesn't depend on the installed Pipecat version. |
| **`max_tokens` budget** | Sarvam models reason internally. Don't set low `max_tokens` or `content` will be `None`. Omit, set 500+, or turn reasoning off with `reasoning_effort="none"`. |
| **TTS pitch/loudness** | On `bulbul:v4-flash`, `pitch` is −0.5–0.5 and `loudness` is 0.1–2.5. Bulbul v3 now accepts them too (live-verified 2026-10-06); `pace` is 0.5–2.0. Out-of-range values return 400. |
| **STT WebSocket codecs** | Only `wav`/`pcm` — no MP3/AAC/OGG for streaming. |
| **HTTP Stream for TTS** | `convert_stream` returns binary audio directly (no base64), better for pipelines. |
| **Telephony** | For phone agents (e.g. Exotel), set `audio_in_sample_rate=8000` and `audio_out_sample_rate=8000` to match telephony audio. |

## Scenarios & What to Build Next

Once the user's local console/dev agent completes its first turn, briefly suggest 1–2 next steps:

| Scenario | Recommended pattern & next build |
|---|---|
| **Phone / IVR deployment (Exotel, Twilio, Vobiz)** | Set 8,000 Hz audio sample rates and check Sarvam's telephony integration guides (or `sarvam_code_integration('exotel')`) |
| **Faster turn latency** | Use `sarvam-105b-conversations` (or `sarvam-105b` with `reasoning_effort="none"`) + `bulbul:v4-flash` + `stream_type="fast"` |
| **Intent routing / call-end detection** | Add a fast [prism](../prism/SKILL.md) `noul`/`choice` classifier alongside the agent loop |
| **No-code campaigns, phone numbers & analytics** | Consider Sarvam's managed Voice Agents platform (`https://docs.sarvam.ai/voice-agents/overview`) + its hosted MCP (`https://mcp.sarvam.ai/voice-agents`) |

## Full Docs

Fetch framework integration guides, environment setup, and advanced patterns from:

- **https://docs.sarvam.ai/llms.txt** — comprehensive docs index
- [LiveKit Guide](https://docs.sarvam.ai/api/integration/build-voice-agent-with-live-kit)
- [Pipecat Guide](https://docs.sarvam.ai/api/integration/build-voice-agent-with-pipecat)
- [Bulbul v4 Flash voices](https://docs.sarvam.ai/api/api-guides-tutorials/text-to-speech/voices)
- [Pricing & Rate Limits](https://docs.sarvam.ai/api/getting-started/pricing#rate-limits)
