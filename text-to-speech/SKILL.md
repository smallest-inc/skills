---
name: text-to-speech
description: Convert text to speech using Smallest AI's Lightning v3.1 Pro model.
  Use when adding TTS, voiceovers, audio narration, or voice output to an app, generating speech
  in English, Hindi, or 29 other languages across Indic, Asian/Middle Eastern, and European families,
  cloning a voice, streaming low-latency speech (~200ms first byte) for real-time agents, or when
  premium broadcast-quality voices (American, British, Indian accents with English+Hindi
  code-switching) are needed.
license: MIT
compatibility: Requires internet access and a Smallest AI API key (SMALLEST_API_KEY).
---

# Smallest AI Text-to-Speech (Lightning)

Generate natural 44.1 kHz speech from text. ~200ms time-to-first-byte when streaming. Voice cloning supported.

> **Setup:** Requires `SMALLEST_API_KEY` — see the `setup-api-key` skill. Get a key at [app.smallest.ai/dashboard](https://app.smallest.ai/dashboard) → Developer → API Keys.

## Model — always use this

| Model | Languages | Notes |
|---|---|---|
| `lightning_v3.1_pro` (default, only current model) | 31 languages + `auto` routing: English, Hindi (with code-switching), 9 other Indic languages (Marathi, Kannada, Tamil, Bengali, Gujarati, Telugu, Malayalam, Punjabi, Odia), 8 Asian/Middle Eastern (Arabic, Mandarin, Indonesian, Japanese, Korean, Malay, Turkish, Vietnamese), 12 European (German, Spanish, French, Italian, Dutch, Swedish, Portuguese, Russian, Greek, Finnish, Norwegian, Polish) | Broadcast-quality voice catalog (500+ voices) across American, British, and Indian accents; voice cloning supported; native 44.1 kHz. Hebrew is not supported. |

**As of 2026-12-17, `lightning_v3.1_pro` is the only model** — standard `lightning_v3.1` was retired 2026-11-30 and, since the 17th, any request still specifying `lightning_v3.1` (or omitting `model` entirely) is transparently served and billed as `lightning_v3.1_pro`. Audio may sound different from the old standard pool, and Hebrew (`he`) requests that worked on the old model now fail — Pro doesn't support Hebrew. There is no separate Pro endpoint; `model` is just a body parameter, now effectively fixed to `lightning_v3.1_pro`.

**Deprecated — never write new code with these:** `lightning-v2`, `lightning-large`, `lightning_v3.1` (see above), and old per-model endpoints (`POST /waves/v1/lightning-v3.1/get_speech`, `get_voices`). If you find them in existing code, migrate to the routes below.

## Quick Start

### cURL

```bash
curl -X POST "https://api.smallest.ai/waves/v1/tts" \
  -H "Authorization: Bearer $SMALLEST_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: audio/wav" \
  -d '{
    "text": "Hello from Smallest AI.",
    "voice_id": "meher",
    "model": "lightning_v3.1_pro",
    "language": "en",
    "sample_rate": 24000,
    "output_format": "wav"
  }' --output speech.wav
```

### Python

```python
# pip install requests  (or use the official SDK: pip install smallestai)
import os, requests

response = requests.post(
    "https://api.smallest.ai/waves/v1/tts",
    headers={
        "Authorization": f"Bearer {os.environ['SMALLEST_API_KEY']}",
        "Content-Type": "application/json",
        "Accept": "audio/wav",
    },
    json={
        "text": "Hello from Smallest AI.",
        "voice_id": "meher",
        "model": "lightning_v3.1_pro",
        "language": "en",
        "sample_rate": 24000,
        "output_format": "wav",
    },
)
response.raise_for_status()
with open("speech.wav", "wb") as f:
    f.write(response.content)
```

### JavaScript / TypeScript

```typescript
// Works in Node 18+ with built-in fetch (or use: npm install smallestai)
import { writeFileSync } from "node:fs";

const res = await fetch("https://api.smallest.ai/waves/v1/tts", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.SMALLEST_API_KEY}`,
    "Content-Type": "application/json",
    Accept: "audio/wav",
  },
  body: JSON.stringify({
    text: "Hello from Smallest AI.",
    voice_id: "meher",
    model: "lightning_v3.1_pro",
    language: "en",
    sample_rate: 24000,
    output_format: "wav",
  }),
});
writeFileSync("speech.wav", Buffer.from(await res.arrayBuffer()));
```

## Request Parameters (`POST /waves/v1/tts`)

| Param | Type | Default | Values |
|---|---|---|---|
| `text` | string | required | Text to synthesize — max 8000 chars after trim; keep chunks ~140–250 chars for best accuracy (see Common Gotchas) |
| `voice_id` | string | `"magnus"` | Catalog voice or cloned voice (`voice_*`) |
| `model` | string | `lightning_v3.1_pro` | `lightning_v3.1_pro` (only current value — see note above) |
| `language` | string | omitted → routes across `en`+`hi` | ISO 639-1 code, or `auto` — see [references/voices-languages.md](references/voices-languages.md) for the full list |
| `sample_rate` | int | 44100 | `8000` \| `16000` \| `24000` \| `44100` Hz |
| `speed` | float | 1.0 | 0.5 – 2.0 |
| `output_format` | string | `pcm` | `pcm` \| `mp3` \| `wav` \| `ulaw` \| `alaw` |
| `pronunciation_dicts` | array | — | Per-call pronunciation dictionary IDs |
| `word_timestamps` | bool | `false` | Per-word timing events — **WebSocket only**; sync HTTP and SSE accept but silently ignore it |
| `number_pronunciation_language` | string | follows `language` | How digits/numbers are read aloud |
| `date_format` | string | `US` for English | `US` \| `EU` |
| `math_notation` | bool | `false` | Read math expressions aloud |
| `content_filter` | object | — | Profanity/content filtering config |
| `session_id`, `request_id` | string | — | Max 128 chars (alphanumeric, `-`, `_`, `.`) — set these so support can trace a call without needing your input text |

## Voices

List and filter voices:

```bash
curl "https://api.smallest.ai/waves/v1/lightning-v3.1-pro/get_voices" \
  -H "Authorization: Bearer $SMALLEST_API_KEY"
```

Each returned voice has filterable `tags`: `language` (array), `accent` (`american` \| `british` \| `indian` \| `canadian` \| `australian`), `gender`, `age`, `usecases` (e.g. `conversational`, `narration`). 500+ voices in the catalog. See [references/voices-languages.md](references/voices-languages.md).

## Streaming (low latency)

For playback that starts before synthesis completes (~200ms time-to-first-byte), or when text arrives incrementally from an LLM, use `/waves/v1/tts/live` — SSE via HTTP POST, WebSocket via `wss://`. Word-level timestamps and multi-chunk `context_id` continuations (natural prosody across streamed fragments) are available on the WebSocket. See [references/streaming.md](references/streaming.md).

## Voice Cloning

Clone a voice from a 5–15 second audio sample, then use the returned `voice_id` like any catalog voice (prefixed `voice_*`):
- Dashboard (no-code): https://docs.smallest.ai/models/voice-cloning/instant-clone-ui
- API: https://docs.smallest.ai/models/voice-cloning/instant-clone-api
- Python SDK: https://docs.smallest.ai/models/voice-cloning/instant-clone-python-sdk

Pass `model=lightning-v3.1-pro` when creating the clone. Older `lightning-v3.1` clones are now served by Pro automatically (may sound slightly different); `lightning-v2` clones are rejected — recreate them against `lightning-v3.1-pro`.

## Common Gotchas

- **Always set `Accept: audio/wav`** on the sync route — omitting it can return an empty or unplayable response.
- **`model` only accepts `lightning_v3.1_pro`** now — `lightning_v3.1`, `lightning-v2`, and `lightning-large` are retired (see note above).
- **Hebrew (`he`) is not supported** on Pro, even though it worked on the old standard pool.
- **`word_timestamps` only works over WebSocket** — the sync and SSE routes accept the flag but silently ignore it.
- **Prefer 24000 sample rate** unless you specifically need the native 44.1 kHz.
- **Keep chunks short**: max 8000 chars per request, but 140–250 chars per chunk (split on punctuation) is the accuracy sweet spot — use `context_id` continuations over WebSocket instead of one giant request.
- Set `session_id` / `request_id` on every call so Smallest AI support can trace an issue from logs alone, without needing your input text.

## Error Handling

| HTTP | Meaning | Fix |
|---|---|---|
| 400 | Bad request | Check params, voice/model pairing, text length |
| 401 | Unauthorized | Check `SMALLEST_API_KEY` |
| 403 | Forbidden | Key lacks permission for this workspace/scope, or usage limit reached |
| 429 | Rate limited | Retry with exponential backoff (start ~500ms, cap ~30s) |
| 5xx | Server error | Retry with exponential backoff; include `x-request-id` if it persists |

**WebSocket connection-refusal codes** (before the socket opens): `402` out of credits, `404` invalid URL path, `410` retired model (response says which to use instead), `429` org already has max concurrent WS connections, `500` server error, `503` restarting/briefly unavailable.
**WebSocket close codes** (after it opens): `1006` no close code — usually the idle timeout (default 60s for TTS); `1011` server error; `1012` server restarting for a deploy — reconnect immediately after the `server_shutdown` message.
Full error reference: https://docs.smallest.ai/models/troubleshooting/error-reference

## Links

- Docs: https://docs.smallest.ai/models/text-to-speech/overview
- Quickstart: https://docs.smallest.ai/models/text-to-speech/quickstart
- API reference: https://docs.smallest.ai/api-reference/models/text-to-speech/synthesize-speech
- Model card: https://docs.smallest.ai/model-cards/text-to-speech/lightning-v-3-1-pro
- Cookbook: https://github.com/smallest-inc/cookbook/tree/main/text-to-speech
- TTS best practices (voice-agent prompting): https://docs.smallest.ai/models/text-to-speech/best-practices
