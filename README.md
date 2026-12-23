<h1 align="center">Sarvam AI Skills</h1>

<p align="center">
  <strong>Full-stack AI for Bharat</strong>
</p>

<p align="center">
  <a href="https://docs.sarvam.ai">Documentation</a> •
  <a href="https://indus.sarvam.ai/key-management">Get API Key</a> •
  <a href="https://agentskills.io/specification">Agent Skills Spec</a>
</p>

---

## About

LLMs have fixed knowledge from their training cutoff. Sarvam AI's SDK has unique patterns that differ from standard conventions — method names that break expectations (`client.text.translate()` not `client.translate.translate()`), parameters that silently fail (`output_script` on sarvam-translate), and response quirks (`content` being `None` when reasoning consumes the token budget).

These skills bridge that gap. Each one gives AI coding assistants the exact SDK signatures and gotchas they need to generate correct Sarvam AI code, then routes to [llms.txt](https://docs.sarvam.ai/llms.txt) for detailed documentation.

For **in-chat** Sarvam actions (translate this, speak that, dub audio) across Cursor, Claude Code, and other MCP clients, install [sarvam-mcp](https://github.com/sarvamai/sarvam-mcp) and use the [sarvam-mcp](./sarvam-mcp) skill.

## Skills

The [vibe-coding](./vibe-coding) skill is **stack- and vendor-agnostic**—it is for anyone building with an agent. [sarvam-mcp](./sarvam-mcp) teaches agents to drive the Sarvam MCP server in any harness. The other skills document **Sarvam** SDK APIs for writing code.

| Skill | Description |
|-------|-------------|
| [sarvam-mcp](./sarvam-mcp) | **MCP (any harness)** — live `sarvam_tools_*` (STT, Dictate, TTS, Voice Cloning, Translate, Chat V1/V2, Responses, Embeddings, Prism/Clef, Document AI, Document Translation, Dubbing, composites) vs build-time `sarvam_code_*`, auth, install. Use for in-chat Sarvam actions. |
| [chat](./chat) | **SDK** — Sarvam-105B + Token Factory open-weight models (`/v2`), streaming, reasoning, `content=None` gotcha. |
| [responses](./responses) | **SDK** — Stateless Responses API (`POST /v2/responses`): flat tool schemas, per-model reasoning effort, logprobs with `include`. |
| [embeddings](./embeddings) | **SDK** — EmbeddingGemma 2 (`POST /v2/embeddings`, serverless): 768-dim unit-length vectors, task prefixes, Matryoshka truncation. |
| [prism](./prism) | **SDK** — Decisions API (`sarvam-prism` and multimodal `clef`, both serverless): `client.decisions.create()` answers typed yes/no, choice and score questions with a calibrated probability per option. |
| [speech-to-text](./speech-to-text) | **SDK** — Saaras v4 REST, Batch + diarization, word timestamps, keyterms, WebSocket & Realtime streaming. |
| [dictate](./dictate) | **SDK** — Dictate API (`/v2/dictate`, jobs, live WebSocket): cleaned speech-to-text, custom vocabulary, style rules, structured output. |
| [text-to-speech](./text-to-speech) | **SDK** — Bulbul v4 Flash persona voices, REST/stream/WebSocket, pronunciation dicts, v3/v4 param traps. |
| [voice-cloning](./voice-cloning) | **SDK** — Instant Voice Cloning (Beta): create/manage saved voices, REST/HTTP stream/WebSocket cloning, watermark detection. |
| [translate/text](./translate/text) | **SDK** — Mayura / Sarvam-Translate text translation signatures and silent failures. |
| [translate/document](./translate/document) | **SDK** — Document Translation API: async create → upload → start → poll → export pipeline for PDF, Word, Excel, PowerPoint, HTML. |
| [doc-ai](./doc-ai) | **SDK** — Sarvam Vision Document AI: `doc_ai.parse()`/`.extract()`/`.classify()`/`.split()` — OCR, schema-based field extraction, document classification, and splitting multi-document PDFs. |
| [dubbing](./dubbing) | **SDK** — Dubbing API: async create → upload → start → poll pipeline for video/audio localization with voice cloning. |
| [voice-agents](./voice-agents) | **SDK** — LiveKit / Pipecat real-time voice agents with Bulbul v4 Flash personas. |
| [vibe-coding](./vibe-coding) | **Vendor-neutral** agent habits (slice → verify → iterate). Pair with a domain skill for APIs. |

## Installation

```bash
# Install all top-level skills (13), or include nested translate/* skills (all 15)
npx skills add sarvamai/skills --full-depth

# Install a specific skill
npx skills add sarvamai/skills --skill sarvam-mcp
npx skills add sarvamai/skills --skill chat
npx skills add sarvamai/skills --skill responses
npx skills add sarvamai/skills --skill embeddings
npx skills add sarvamai/skills --skill prism
npx skills add sarvamai/skills --skill speech-to-text
npx skills add sarvamai/skills --skill dictate
npx skills add sarvamai/skills --skill text-to-speech
npx skills add sarvamai/skills --skill voice-cloning
npx skills add sarvamai/skills --full-depth --skill text-translation
npx skills add sarvamai/skills --full-depth --skill document-translation
npx skills add sarvamai/skills --skill doc-ai
npx skills add sarvamai/skills --skill dubbing
npx skills add sarvamai/skills --skill voice-agents
npx skills add sarvamai/skills --skill vibe-coding

# Browse skills interactively
npx skills add sarvamai/skills --full-depth --list
```

```bash
# Setup (SDK skills)
export SARVAM_API_KEY="your-api-key"  # get at indus.sarvam.ai/key-management
pip install sarvamai    # Python
npm install sarvamai    # JavaScript/TypeScript

# Setup (MCP skill — live tools in-chat)
# uvx sarvam-mcp  — see sarvam-mcp/references/install.md for each client
```

Works with **Cursor**, **Claude Code**, **Windsurf**, and any agent that supports the [Agent Skills specification](https://agentskills.io/specification). The MCP skill also covers Claude Desktop, Zed, Codex, Gemini CLI, VS Code, Cline, Continue, and LM Studio.

## How It Works

```
sarvam-mcp/SKILL.md     ← MCP routing (tools_* vs code_*) for any harness
SDK skill/SKILL.md       ← SDK signatures + gotchas (what agents get wrong)
    │
    ▼
llms.txt / MCP code_*    ← Always-fresh docs index or live API reference tools
    │
    ▼
Full API docs, OpenAPI spec, cookbooks, voice catalog, streaming protocols...
```

**sarvam-mcp** teaches agents when to call live MCP tools vs build-time helpers, and how to install the server in each client. The other Sarvam skills are a lean **correction layer** with both **Python** and **JavaScript/TypeScript** SDK snippets — only what AI agents get wrong when generating Sarvam AI code:

- **SDK call signatures** that differ from conventions (e.g., no `.create()` on chat)
- **Parameters that silently fail** (e.g., `output_script` ignored on sarvam-translate)
- **Parameters that error** (e.g., v3 short names like `shubh` on `bulbul:v4-flash`; out-of-range `pitch`/`loudness`/`pace` returns 400)
- **Non-trivial SDK patterns** (e.g., Batch API job chain, WebSocket async connect)

For everything else — full parameter tables, voice catalogs, language codes, rate limits, cookbook examples — the skill points to [llms.txt](https://docs.sarvam.ai/llms.txt), which is always up to date.

## Links

- [API Documentation](https://docs.sarvam.ai)
- [llms.txt](https://docs.sarvam.ai/llms.txt)
- [Dashboard](https://indus.sarvam.ai)
- [Cookbook](https://github.com/sarvamai/sarvam-ai-cookbook)
- [Discord](https://discord.com/invite/5rAsykttcs)
- [GitHub](https://github.com/sarvamai)

## License

Apache-2.0
