# Smallest AI Agent Skills

Agent Skills for building with [Smallest AI](https://smallest.ai) — ultra-fast text-to-speech, speech-to-text, and voice AI. These skills follow the [Agent Skills specification](https://agentskills.io/specification) and work with Claude Code, Cursor, and any compatible AI coding assistant.

## Installation

```bash
npx skills add smallest-inc/skills
```

## Available Skills

| Skill | Description |
|---|---|
| [text-to-speech](./text-to-speech) | Generate 44.1 kHz speech with Lightning v3.1 Pro — 31 languages, voice cloning, ~200ms time-to-first-byte streaming |
| [speech-to-text](./speech-to-text) | Transcribe audio with Pulse (30+ languages, sub-100ms TTFT streaming), Pulse Pro (leaderboard-ranked English), and Pulse 2.0 (Enterprise, built-in turn/emotion/gender detection) |
| [llm-electron](./llm-electron) | Chat completions with Electron — OpenAI-compatible drop-in, sub-300ms TTFT, 70 languages, 49K-token context, voice-agent tool calling, automatic prefix caching |
| [voice-agents](./voice-agents) | Build and operate Voice Agents (Atoms) — create agents, outbound calls, campaigns, knowledge bases, conversation logs |
| [speech-to-speech](./speech-to-speech) | Realtime full-duplex voice conversations with Hydra v1.1 — audio in, audio out, one WebSocket, built-in barge-in |
| [setup-api-key](./setup-api-key) | Obtain and configure a Smallest AI API key |

## Configuration

All skills require a Smallest AI API key:

```bash
export SMALLEST_API_KEY="your-api-key"
```

Get one at [app.smallest.ai/dashboard](https://app.smallest.ai/dashboard) → Developer → API Keys, or run the `setup-api-key` skill.

## Current models

| Product | Current model | Deprecated |
|---|---|---|
| TTS | `lightning_v3.1_pro` (only model — see below) | `lightning_v3.1`, `lightning-v2`, `lightning-large` |
| STT | `pulse`, `pulse-pro`, `pulse-2` (Enterprise, streaming-only) | — |
| LLM | `electron` (default), `electron-2.0` (India-only, Enterprise) | — |
| S2S | `hydra-v1.1` (pass `model=hydra-v1.1` explicitly) | `hydra`, `hydra-1.0` (retired 2026-12-15, now rejected) |

`lightning_v3.1` was retired 2026-11-30; since 2026-12-17 any request still specifying it (or omitting `model`) is transparently served as `lightning_v3.1_pro`. `?model=hydra` and `?model=hydra-v1.0` are actively refused — update any code still using them.

## SDKs & Integrations

- **Python** — `pip install "smallestai>=5.2.0"`, `from smallestai import SmallestAI` — one client, `client.atoms` for Voice Agents and `client.waves` for Models (TTS/STT/LLM/S2S)
- **JavaScript/TypeScript** — no official general-purpose SDK; the `smallestai` package on npm is a reserved, empty placeholder. Call the REST/WebSocket APIs directly, or use the Vercel AI SDK provider below
- **Vercel AI SDK** — [smallest-ai-vercel-provider](https://github.com/smallest-inc/smallest-ai-vercel-provider) (`smallestai-vercel-provider` on npm)
- **MCP server for voice agents** — `npx -y @developer-smallestai/smallest-mcp-server` (manage agents from Cursor/Claude): https://docs.smallest.ai/voice-agents/mcp/getting-started/manual-setup
- Also: [LiveKit](https://docs.smallest.ai/integrations/agent-framework/live-kit), [Pipecat](https://docs.smallest.ai/integrations/agent-framework/pipecat), [n8n](https://docs.smallest.ai/integrations/automation/n-8-n), and [more](https://docs.smallest.ai/voice-agents/integrate/integrations)

## Documentation

Full docs: [docs.smallest.ai](https://docs.smallest.ai) — every page is AI-readable by appending `.md` to its URL. MCP server: `https://docs.smallest.ai/_mcp/server`

## License

MIT
