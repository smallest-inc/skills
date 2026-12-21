# Pulse STT Features

All features are enabled via query parameters on `POST /waves/v1/stt/` or the `wss://.../stt/live` connection URL.

| Feature | What it does | Pre-recorded | Realtime | Docs |
|---|---|---|---|---|
| Word timestamps (`word_timestamps=true`) | Per-word start/end timing | Yes | Yes | https://docs.smallest.ai/models/speech-to-text/features/word-timestamps |
| Speaker diarization | Turn-by-turn speaker IDs on words and utterances | Yes | **Enterprise-only** on streaming | https://docs.smallest.ai/models/speech-to-text/features/diarization |
| Utterances | Sentence-level segments with speaker labels | Yes | Yes | https://docs.smallest.ai/models/speech-to-text/features/utterances |
| Language detection | Auto-detect across supported languages | Yes | Yes | https://docs.smallest.ai/models/speech-to-text/features/language-detection |
| PII / PCI redaction | Auto-redact sensitive info from transcripts | Yes | Yes | https://docs.smallest.ai/models/speech-to-text/features/redaction |
| Emotion detection | Per-emotion confidence scores | Yes | Yes | https://docs.smallest.ai/models/speech-to-text/features/emotion-detection |
| Gender detection | Speaker gender prediction | Yes | Yes (also age detection on streaming) | https://docs.smallest.ai/models/speech-to-text/features/gender-detection |
| Keyword boosting | Boost domain words/phrases for correct recognition | Yes | Yes | https://docs.smallest.ai/models/speech-to-text/features/keyword-boosting |
| Punctuation formatting | Control punctuation/capitalization | **Realtime only** | Yes | https://docs.smallest.ai/models/speech-to-text/features/punctuation-formatting |
| Inverse text normalization | Spoken form → written form ("five dollars" → "$5") | **Realtime only** | Yes | https://docs.smallest.ai/models/speech-to-text/features/inverse-text-normalization |
| VAD events | Speech-start/stop events in the stream | — | Yes | https://docs.smallest.ai/models/speech-to-text/realtime-web-socket/features |
| End-of-utterance timeout | Tune finalization delay after speech ends | — | Yes | https://docs.smallest.ai/models/speech-to-text/features/end-of-utterance-timeout |
| Finalize control | Manual finalization via `finalize_on_words` / `max_words` | — | Yes | https://docs.smallest.ai/models/speech-to-text/features/finalize-control |

Punctuation formatting and inverse text normalization are **not** listed on the pre-recorded features page — treat them as realtime-only unless the docs add batch support.

Full pre-recorded feature list: https://docs.smallest.ai/models/speech-to-text/pre-recorded/features
Full realtime feature list: https://docs.smallest.ai/models/speech-to-text/realtime-web-socket/features
