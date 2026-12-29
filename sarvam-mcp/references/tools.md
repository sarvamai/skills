# Tool & env reference

Connected-server schemas win. Use this for defaults and routing; for exact request shapes while coding, call `sarvam_code_api_reference`.

## Audio input pattern

Most audio tools accept one of:

- `audio_path` — absolute local path (preferred)
- `audio_base64` + `filename`
- `audio_url` + `filename`

## Runtime — `sarvam_tools_*`

### STT & Dictate

| Tool | Use for | Notes |
|------|---------|-------|
| `stt_transcribe` | Short clip → text | `saaras:v4` default; modes: `transcribe`, `translate` (Speech → English), `verbatim`, `translit`, `codemix`; `keyterms`, `timestamp_granularity="word"`. REST ≤30s. |
| `stt_realtime` | Mono WAV → realtime WS transcript | `saaras:v4` default; 8000 or 16000 Hz; Odia is `or-IN`. |
| `stt_batch_submit` | Long audio, diarization, multi-file | `saaras:v4` default; then poll status |
| `stt_batch_status` | Poll batch job | Returns transcript when completed |
| `stt_batch_download` | Fresh presigned download URLs | For completed batch jobs |
| `dictate_clip` | Short clip → cleaned, styled text | `dictate-v1`; supports `style`, `vocabulary`, `context`, `output_rules` |
| `dictate_job_submit` / `_status` / `_delete` | Async Dictate up to 1 hour | `dictate-v1` |

### TTS & Voice Cloning

| Tool | Use for | Notes |
|------|---------|-------|
| `tts_speak` | Text → file | `model` = `bulbul:v3` (default) or `bulbul:v4-flash` (default speaker `shubh_enhi_ads`). `text` max 2,500 chars. Defaults: `22050` Hz, `enable_preprocessing=false`, `wav` (supports `output_audio_codec`, `temperature`, `pace`, `pitch`, `loudness`, `dict_id`). |
| `tts_stream` | Lower-latency WebSocket stream | Same `model` / `speaker` / `pitch` / `loudness` args as `tts_speak`; sample rate ≤24000 Hz |
| `cloned_voice_create` / `_speak` / `_list` / `_get` / `_delete` | Instant Voice Cloning (beta) | Save a 10–15s reference voice (`svc-…`) or clone ad-hoc across 12 languages |
| `cloned_voice_watermark_detect` | Detect Sarvam audio watermark | Free, 5 req/min |
| `pronunciation_list` / `_get` / `_create` / `_update` / `_delete` | Pronunciation dictionary CRUD | Pass `dict_id` on v3 and v4-flash TTS calls |

SDK code should also use `bulbul:v4-flash` and a `voice_language_style` speaker — see the text-to-speech skill. `pitch` is −0.5–0.5 and `loudness` 0.1–2.5 on both models. Native-script Indic text.

### Text / LLM / Decisions / Embeddings / Document AI / Dubbing

| Tool | Use for |
|------|---------|
| `translate` | Short-text translation (`mayura:v1` or `sarvam-translate:v1`; `auto` source is `mayura:v1` only) |
| `transliterate` | Script conversion (11 languages) |
| `identify_language` | LID + script (11 languages; pre-step for TTS/translate) |
| `text_analytics` | Retired stub — raises immediately (use `prism_decide` or `vision_extract`) |
| `llm_complete` | Chat completions (`sarvam-105b` default, `sarvam-105b-conversations`, plus auto-routing to `/v2` open-weight models) |
| `chat_v2_complete` | Full Chat Completion V2 (`/v2/chat/completions`): logprobs, image input, session affinity, `extra_body`, per-model validation |
| `responses_create` | Stateless Responses API (`/v2/responses`) |
| `list_models` | List chat/Token Factory models available to your key (`/v2/models`) |
| `embed` | Text embeddings (`/v2/embeddings`, `embeddinggemma-2`, serverless, 768-dim, optional task prefixes) |
| `prism_decide` | Calibrated yes/no/choice/score decisions (`/v2/systemone`, `sarvam-prism` or `clef` — both serverless; `clef` reads base64 images) |
| `vision_parse` | Full-document OCR to `md` / `html` / `json` (≤20 pages) |
| `vision_extract` | Schema-based field extraction (`mode="basic"\|"advanced"`, ≤500 pages) |
| `vision_classify` | One decision per document against up to 20 `categories` (≤20 pages; `scope` removed — split bundles first) |
| `vision_split` | Split a bundle into child documents with `categories` (up to 20) and `constraints` (≤500 pages; `method`/`pages_per_segment`/`segment_ranges`/`split_on` removed) |
| `vision_job_status` / `vision_capabilities` | Poll a Document AI job / fetch live account limits |
| `document_translate` / `_status` | Whole-file PDF/Office/HTML translation, layout preserved (Odia is `or-IN`) |
| `dubbing_submit` / `_status` | Official video/audio dubbing job (`video`, `audio`, `audio_vocals`, `srt`, `vtt`; no `mp3`) |
| `set_api_key` / `upgrade` | Persist key to `~/.sarvam/credentials` / upgrade `sarvam-mcp` from PyPI |

Prefix every name above with `sarvam_tools_`.

Classify/split return `result` plus `review_required` — check it (and each segment's) before acting on a label. A multi-document file returns `classification_status: "mixed"` / `type: null`; split it first, then classify each child via its `document_ref`.

### Composites

| Tool | Pipeline | Typical required args |
|------|----------|------------------------|
| `voice` | STT → LLM → TTS | audio in; optional `system_prompt`, `reply_language`, `tts_model` (`bulbul:v3` default / `bulbul:v4-flash`), `speaker` |
| `dub` | STT → Translate → TTS | audio + `target_language_code` (TTS langs only); optional `tts_model`, `speaker` |
| `localize` | String-table translate | `source_path` + `target_language_code` |
| `recall` | STT → LLM Q&A | `question` + audio `paths` |

## Build-time — `sarvam_code_*`

Safe for drafting integrations (no user-content generation credits, except live-verified snippets where documented).

| Tool | Use for |
|------|---------|
| `recommend_model` | Plain-English task → model + lang (no API key) |
| `api_reference` | Known endpoint path → request/response |
| `snippet` | `stt`/`tts`/`translate`/`llm`/`chat_v2`/`responses`/`decisions`/`embeddings` × `python`/`python-sdk`/`javascript`/`typescript`/`curl` |
| `integration` | LiveKit, Pipecat, Vapi, Twilio, Exotel, LangChain, Vercel AI SDK, n8n, Dify, OpenAI SDK; ElevenLabs/Cartesia/Deepgram/Gemini migrations; SageMaker self-hosting |
| `languages` | Coverage for `stt`/`tts`/`translate`/`transliterate`/`lid`/`llm`/`vision` |
| `speakers` | Pass `model=bulbul:v4-flash` for the 222 persona IDs, or `bulbul:v3` for 37 names. The 2 Assamese personas the API lists are not included. |
| `validate_request` | Draft body lint before ship |
| `pricing` | INR prices per plan (payg/pro/growth/business) and per 1M tokens |
| `rate_limits` | Published per-plan rate limits per API |

Prefix every name above with `sarvam_code_`.

## Env

| Variable | Default | Meaning |
|----------|---------|---------|
| `SARVAM_API_KEY` | — | Required unless credentials file set |
| `SARVAM_API_BASE_URL` | `https://api.sarvam.ai` | Staging override |
| `SARVAM_MCP_BASE_PATH` | `~/Desktop` | Output directory |
| `SARVAM_AUDIO_OUTPUT_MODE` | `files` | `files` \| `resources` \| `both` |

## Observability

Runtime responses often include `observability` (latency, request IDs, credits). Surface when debugging; skip in casual answers.
