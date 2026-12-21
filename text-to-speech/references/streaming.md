# Lightning TTS Streaming

Two transports on the same URL — `https://api.smallest.ai/waves/v1/tts/live`:

| Transport | Use when |
|---|---|
| **SSE** (`POST https://.../tts/live`) | You have the full text up front and want playback to start early (long passages, live narration) |
| **WebSocket** (`wss://.../tts/live`) | Text arrives incrementally — LLM token streams, conversational agents. Also required for `word_timestamps` and `context_id` continuations |

Request body is the same as the sync `/waves/v1/tts` route (`text`, `voice_id`, `model`, `language`, `sample_rate`, `speed`, `output_format`, …).

```json
{ "text": "Your text here", "voice_id": "meher", "model": "lightning_v3.1_pro", "sample_rate": 24000 }
```

## SSE

```bash
curl -N -X POST "https://api.smallest.ai/waves/v1/tts/live" \
  -H "Authorization: Bearer $SMALLEST_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text": "A longer passage to narrate...", "voice_id": "meher", "model": "lightning_v3.1_pro", "sample_rate": 24000}'
```

Response is `text/event-stream`, each frame prefixed `event: audio\ndata: {...}\n\n`. The JSON payload is **flat** — audio and completion are both top-level fields:

- Audio chunk: `{"audio": "<base64-pcm>", "done": false, "status": "206"}`
- Stream complete: `{"status": "200", "done": true}`

Read audio from `msg["audio"]`; detect completion with `msg["done"] == true`. Decode each chunk's `audio` field from base64 and feed the raw PCM to your audio pipeline (browser `MediaSource`, ffmpeg pipe, PCM player).

## WebSocket

```python
# pip install websockets
import asyncio, base64, json, os
import websockets

API_KEY = os.environ["SMALLEST_API_KEY"]
WS_URL = "wss://api.smallest.ai/waves/v1/tts/live"

async def stream_tts(text: str):
    async with websockets.connect(
        WS_URL, additional_headers={"Authorization": f"Bearer {API_KEY}"}
    ) as ws:
        await ws.send(json.dumps({
            "text": text,
            "voice_id": "meher",
            "model": "lightning_v3.1_pro",
            "sample_rate": 24000,
        }))
        pcm = b""
        async for message in ws:
            frame = json.loads(message)
            if frame.get("data", {}).get("audio"):
                pcm += base64.b64decode(frame["data"]["audio"])
            if frame.get("status") == "complete":
                break
        return pcm

asyncio.run(stream_tts("Hello, streaming world."))
```

WebSocket frames are **nested** under `data` and use different status values than SSE:

- Audio chunk: `{"session_id": "...", "request_id": "...", "status": "chunk", "data": {"audio": "<base64-pcm>"}}`
- Completion: `{"session_id": "...", "request_id": "...", "status": "complete"}`

`session_id` is stable for the whole connection; `request_id` is per synthesized text chunk. Log both — support can trace an issue from them without needing your input text.

**Do not confuse the two wire formats** — WebSocket never emits a `done` field (it uses `status: "complete"`), and SSE never nests audio under `data`.

## Word-level timestamps (WebSocket only)

Pass `"word_timestamps": true` in the WebSocket request to receive per-word timing events interleaved with audio chunks — for live captions, karaoke highlighting, avatar lip-sync. Each `word_timestamp` frame carries `id` (0-indexed), `word` (verbatim from input, e.g. `"$100"` stays `"$100"`), `start`/`end` in seconds. Supported only on English and Hindi base-queue voices (e.g. `meher`, `devansh`, `kartik`, `maithili`, `liam`, `avery`) — other language families accept the flag without error but emit no word events. The sync HTTP and SSE routes accept `word_timestamps` but silently ignore it.

Reference: https://docs.smallest.ai/models/text-to-speech/word-timestamps

## Continuations (`context_id`) — WebSocket only

When text arrives incrementally (e.g. token-by-token from an LLM) and you want one continuous, naturally-paced utterance instead of resetting prosody per fragment, tag each fragment sent over the WebSocket with the same `context_id`. The server buffers and joins fragments at sentence boundaries, priming each new fragment with the audio from the one before it so pacing and intonation carry across chunk boundaries. End a continuation with `"continue": false` on the final fragment, `"context_close": true` for immediate teardown, or `"cancel_request": true` to discard buffered text without speaking it. Not available on sync HTTP or SSE.

Reference: https://docs.smallest.ai/models/text-to-speech/continuations

## Choosing a transport

Full decision guide: https://docs.smallest.ai/models/text-to-speech/choosing-a-transport
