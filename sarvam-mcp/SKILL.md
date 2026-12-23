---
name: sarvam-mcp
description: >-
  Run Indic speech and language tasks through the Sarvam MCP server: translate
  text, transcribe or dub audio, TTS, localize i18n files, LLM complete,
  document parse / extract / classify / split, or fetch Sarvam API docs/snippets while coding. Use this skill when
  the user wants Sarvam to act in chat, when sarvam_tools_* / sarvam_code_* are
  available, or when setting up sarvam-mcp in Cursor, Claude Code, Claude
  Desktop, Windsurf, Zed, Codex, Gemini CLI, VS Code, Cline, Continue, or LM
  Studio — even if they only say "translate this to Hindi" or "make it speak."
  Do not use for LiveKit/Pipecat agent code (voice-agents) or SDK-only coding
  when MCP is not installed (translate/text, translate/document, speech-to-text, text-to-speech, chat).
license: Apache-2.0
compatibility: Requires sarvam-mcp connected (or installable via uvx/pip) and network access to api.sarvam.ai.
metadata:
  author: sarvam-ai
  version: "2.7"
---

# Sarvam MCP

Drive [sarvam-mcp](https://github.com/sarvamai/sarvam-mcp). Prefer MCP tools over inventing HTTP/SDK calls for live work.

## Procedure

Copy and track:

```
- [ ] 1. MCP available? If no → read references/install.md (or fall back to SDK skills)
- [ ] 2. Namespace: live action → sarvam_tools_*; write/lookup code → sarvam_code_*
- [ ] 3. Prefer a composite if the task spans STT/translate/TTS/LLM
- [ ] 4. Call the tool (absolute paths; BCP-47 codes)
- [ ] 5. On auth error → sarvam_tools_set_api_key; on param error → fix and retry
- [ ] 6. Return the result path/text (observability only if debugging) + suggest 1–2 concrete next steps from the scenario table below
```

### 1. Namespace (mandatory)

| User wants… | Namespace | Example |
|-------------|-----------|---------|
| Sarvam to **do it now** | `sarvam_tools_*` | "Translate this to Tamil" |
| Help **writing code** / API facts | `sarvam_code_*` | "How do I call TTS from Python?" |

Never use `sarvam_code_*` for a live translate/TTS/STT request. Never burn `sarvam_tools_*` credits just to draft code unless the user asked for a live demo.

### 2. Pick the tool (defaults)

**Composites first** — do not hand-chain STT → translate → TTS:

| Task | Tool |
|------|------|
| Spoken reply to audio | `sarvam_tools_voice` |
| Dub into another Indic language | `sarvam_tools_dub` |
| Localize JSON/YAML/PO/etc. | `sarvam_tools_localize` |
| Q&A / summary over audio | `sarvam_tools_recall` |

**Atomic runtime** (use when no composite fits):

| Task | Tool |
|------|------|
| Transcribe / Speech → English | `sarvam_tools_stt_transcribe` (`mode="translate"` for English) |
| Realtime STT (mono WAV) | `sarvam_tools_stt_realtime` |
| Audio >~30s / diarization | `sarvam_tools_stt_batch_submit` → `sarvam_tools_stt_batch_status` / `sarvam_tools_stt_batch_download` |
| Dictate (cleaned speech) | `sarvam_tools_dictate_clip` / `sarvam_tools_dictate_job_submit` (`_status` / `_delete`) |
| Speak text / stream | `sarvam_tools_tts_speak` / `sarvam_tools_tts_stream` |
| Instant Voice Cloning (beta) | `sarvam_tools_cloned_voice_create` / `_speak` / `_list` / `_get` / `_delete` / `_watermark_detect` |
| Translate text | `sarvam_tools_translate` |
| Translate whole document | `sarvam_tools_document_translate` → `sarvam_tools_document_translate_status` |
| Dub video / audio (official) | `sarvam_tools_dubbing_submit` → `sarvam_tools_dubbing_status` |
| Transliterate / LID | `sarvam_tools_transliterate` / `sarvam_tools_identify_language` |
| Chat complete (V1 / V2) | `sarvam_tools_llm_complete` / `sarvam_tools_chat_v2_complete` |
| Responses API / models | `sarvam_tools_responses_create` / `sarvam_tools_list_models` |
| Text embeddings | `sarvam_tools_embed` (`embeddinggemma-2`, serverless) |
| Calibrated decisions | `sarvam_tools_prism_decide` (`sarvam-prism` or `clef`, serverless) |
| Document → text / HTML / JSON | `sarvam_tools_vision_parse` |
| Document fields (schema) | `sarvam_tools_vision_extract` |
| Label a document | `sarvam_tools_vision_classify` |
| Split a multi-document PDF | `sarvam_tools_vision_split` |
| Resume / check a document job | `sarvam_tools_vision_job_status` / `sarvam_tools_vision_capabilities` |
| Pronunciation dicts | `sarvam_tools_pronunciation_list` / `_get` / `_create` / `_update` / `_delete` |
| Set API key / upgrade MCP | `sarvam_tools_set_api_key` / `sarvam_tools_upgrade` |

(`sarvam_tools_text_analytics` is kept only as a retired stub that raises — use `sarvam_tools_prism_decide` or `sarvam_tools_vision_extract` instead.)

**Build-time** (coding help):

| Task | Tool |
|------|------|
| Unsure which model/lang | `sarvam_code_recommend_model` |
| Endpoint shape | `sarvam_code_api_reference` |
| Snippet | `sarvam_code_snippet` |
| Framework / migration / SageMaker | `sarvam_code_integration` |
| Speakers / languages | `sarvam_code_speakers` / `_languages` |
| Validate draft body | `sarvam_code_validate_request` |
| Pricing / rate limits | `sarvam_code_pricing` / `_rate_limits` |

Coding flow: `recommend_model` → `snippet` or `api_reference` → `validate_request`.

For parameters and env knobs, read [references/tools.md](references/tools.md).

### 3. Defaults (use unless user overrides)

| Setting | Default |
|---------|---------|
| STT model | `saaras:v4` (REST, Batch, and Realtime) |
| TTS model / speaker | SDK code: `bulbul:v4-flash` / persona ID (`aparna_hi_customer`). Live `tts_speak` / `tts_stream` / `voice` / `dub`: `bulbul:v3` (API default, speaker `shubh`) or `bulbul:v4-flash` (default speaker `shubh_enhi_ads`). |
| LLM | `sarvam-105b` (flagship, 128K ctx) or `sarvam-105b-conversations` (32K, dialogue/voice); open-weight Token Factory models via `/v2` (`glm5.3`, `glm5.3-flash`, `gemma4`, `deepseekv4.1-flash-1214`, `deepseekv4.1-flash-1017`, `qwen38-27b`, etc.) |
| Translate model | `mayura:v1` (switch to `sarvam-translate:v1` for 23-language coverage) |
| Audio path | Absolute local path |
| Language codes | BCP-47 (`hi-IN`, `ta-IN`; Odia is `od-IN` on REST STT/TTS/translate, `or-IN` on realtime STT, Dictate, Document Translation, and Dubbing) |

### 4. Auth

Key sources (env wins): `SARVAM_API_KEY`, or `~/.sarvam/credentials` (`api_key = sk_...`).

Dashboard: https://indus.sarvam.ai/key-management

On auth failure:

1. `sarvam_tools_set_api_key` with empty `api_key` → instructions + link
2. Call again with `sk_...` → persists to `~/.sarvam/credentials`

Wire auth is `api-subscription-key` — never invent `Authorization: Bearer`.

## Examples

**Live translate**

User: "Translate 'Good morning' to Hindi."

→ `sarvam_tools_translate` with `input`, `source_language_code=en-IN`, `target_language_code=hi-IN`. Return `translated_text`.

**Live TTS**

User: "Say नमस्ते in Hindi."

→ `sarvam_tools_tts_speak` with native-script text, `target_language_code=hi-IN`. Prefer `model=bulbul:v4-flash` with a persona ID (`aparna_hi_customer`) when the tool schema lists it (sarvam-mcp ≥ 0.2.11); on older servers use `speaker=priya` on `bulbul:v3`. Return the audio path.

**Dub**

User: "Dub this clip into Tamil" + path.

→ `sarvam_tools_dub` with `audio_path`, `target_language_code=ta-IN` — not STT + translate + TTS separately.

**Code help**

User: "Show a Python TTS example."

→ `sarvam_code_snippet` with `api=tts`, `language=python` (not `sarvam_tools_tts_speak` unless they want audio now).

## Gotchas

| Mistake agents make | Correct behavior |
|---------------------|------------------|
| Invent `curl`/SDK for a live ask | Call `sarvam_tools_*` when MCP is connected |
| Hand-chain STT→translate→TTS | Use `voice` / `dub` / `localize` / `recall` |
| REST STT on long files | Use `stt_batch_*` above ~30s |
| TTS target outside ~11 langs | Check with `sarvam_code_languages` (`api=tts`); STT has ~23 |
| v2 speaker on Bulbul v3 | Use `priya`/`shubh` or `sarvam_code_speakers` |
| v3 short name on `bulbul:v4-flash` (or a v4 persona on v3) | Speaker/model mismatch is rejected. v4-flash takes persona IDs only (`aparna_hi_customer`); v3 takes `shubh` / `priya`. Check `sarvam_code_speakers` with `model=`. |
| `pitch` / `loudness` | `pitch` −0.5–0.5, `loudness` 0.1–2.5, `pace` 0.5–2.0; out-of-range values are rejected. Accepted on both v3 and v4-flash (live-verified 2026-10-06). |
| Romanized Indic for TTS | Prefer native script |
| `output_script` on `sarvam-translate:v1` | `mayura:v1` only |
| Relative audio paths | Prefer absolute paths; or `audio_base64`/`audio_url` + `filename` |
| Assume output cwd | Files go under `SARVAM_MCP_BASE_PATH` (default `~/Desktop`) unless tool returns another path |
| Stale tool names without `_tools`/`_code` | Match the connected server's tool list |

## After a Live Test — Suggest What to Build Next

When a user tests a tool for the first time or asks *"what can I build with Sarvam?"*, return their result cleanly and offer **1–2 concrete follow-ups** tailored to what they just ran (don't overwhelm with a giant list):

| They just tested… | High-value next steps to suggest |
|---|---|
| `stt_transcribe` | Transcribe long calls with speaker diarization (`stt_batch_submit`), clean filler words into ready-to-send text/JSON (`dictate_clip`), summarize/Q&A recordings (`recall`), or turn it into SDK code (`sarvam_code_snippet('stt')`) |
| `tts_speak` | Fix brand/domain word pronunciation (`pronunciation_create`), clone a custom voice (`cloned_voice_create`), build a full voice reply loop (`voice`), or wire into LiveKit/Pipecat (`sarvam_code_integration('livekit')`) |
| `translate` | Localize a whole JSON/i18n string file (`localize`), translate a full PDF/Word/PPTX preserving layout (`document_translate`), or switch to `sarvam-translate:v1` for all 23 languages |
| `vision_parse` | Extract typed JSON/CSV fields (`vision_extract`), split & classify multi-document PDF bundles (`vision_split` → `vision_classify`), or embed parsed chunks for RAG (`embed`) |
| `llm_complete` / `chat_v2_complete` | Replace brittle yes/no/label prompts with calibrated probabilities (`prism_decide`), compare open-weight models (`list_models`), or export production SDK code (`sarvam_code_snippet('chat_v2')`) |
| `prism_decide` / `embed` | Add image-aware decisions with serverless `clef`, pair `embed` + `vision_parse` for an Indic RAG pipeline, or check per-plan pricing (`sarvam_code_pricing`) |

## When MCP is missing

1. Read [references/install.md](references/install.md) and help the user connect the server.
2. If they only need code: use sibling skills [text-translation](../translate/text/SKILL.md), [document-translation](../translate/document/SKILL.md), [speech-to-text](../speech-to-text/SKILL.md), [text-to-speech](../text-to-speech/SKILL.md), [chat](../chat/SKILL.md), [prism](../prism/SKILL.md), or https://docs.sarvam.ai/llms.txt.

## References (load on demand)

| File | Read when |
|------|-----------|
| [references/install.md](references/install.md) | MCP not connected, setup/troubleshoot, or user names a client |
| [references/tools.md](references/tools.md) | Choosing parameters, env vars, or an uncommon tool |
