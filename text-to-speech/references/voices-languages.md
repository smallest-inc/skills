# Voices & Languages

## Listing & filtering voices

```bash
curl "https://api.smallest.ai/waves/v1/lightning-v3.1-pro/get_voices" \
  -H "Authorization: Bearer $SMALLEST_API_KEY"
```

Returns a `voices` array (500+ entries). Each voice carries filterable `tags`:

| Tag | Values |
|---|---|
| `tags.language` | Array of language names, e.g. `["english"]`, `["english", "hindi"]` |
| `tags.accent` | `american` \| `british` \| `indian` \| `canadian` \| `australian` |
| `tags.gender` | `male` \| `female` |
| `tags.age` | `young` \| `middle-aged` \| `senior` |
| `tags.usecases` | e.g. `["conversational"]`, `["narration"]` |

Filter client-side on these tags, or use the curated "quick pick" table in the docs for common choices (e.g. `kaitlyn` — US conversational female).

- Canonical voice catalog: https://docs.smallest.ai/model-cards/text-to-speech/lightning-v-3-1-pro
- Full picking guide: https://docs.smallest.ai/models/text-to-speech/voices-languages

## Languages

**31 languages plus `auto` routing** (no language parameter needed for English/Hindi auto-routing):

- **English & Hindi** — English (US/UK accents), Hindi with automatic English+Hindi code-switching on Indian voices
- **9 other Indic** — Marathi, Kannada, Tamil, Bengali, Gujarati, Telugu, Malayalam, Punjabi, Odia
- **8 Asian / Middle Eastern** — Arabic, Mandarin Chinese, Indonesian, Japanese, Korean, Malay, Turkish, Vietnamese
- **12 European** — German, Spanish, French, Italian, Dutch, Swedish, Portuguese, Russian, Greek, Finnish, Norwegian, Polish

**Not supported: Hebrew (`he`)** — this is a regression from the old standard `lightning_v3.1` pool, which did support it; any existing Hebrew-language code will fail now that all traffic routes to Pro.

Language codes are [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes) two-letter codes, passed in the `language` body parameter (e.g. `"ta"`, `"es"`, `"auto"`).

## Pronunciation dictionaries

Control how specific words are pronounced (names, brands, acronyms) via per-call `pronunciation_dicts`:
https://docs.smallest.ai/models/text-to-speech/pronunciation-dictionaries

Related: fixing one-off mispronunciations without a full dictionary — https://docs.smallest.ai/models/text-to-speech/fix-pronunciation

## Numbers, dates, and math

- `number_pronunciation_language` and `date_format` (`US`/`EU`) control how digits and dates are read aloud — independent of the `language` used for everything else.
- `math_notation: true` reads math expressions aloud instead of spelling out symbols: https://docs.smallest.ai/models/text-to-speech/math-notation
