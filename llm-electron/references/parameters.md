# Electron Parameters Reference

Endpoint: `POST https://api.smallest.ai/waves/v1/chat/completions` · `model: "electron"`

## Passthrough — standard OpenAI semantics

| Field | Notes |
|---|---|
| `model` | `"electron"` (default, India + USA) or `"electron-2.0"` (India only) |
| `messages` | Roles: `system`, `user`, `assistant`, `tool`. **Max 500 per request** |
| `temperature` | `0.0` and up |
| `top_p` | `0.0`–`1.0` |
| `max_tokens` | Combined input + output ceiling: **49,152 tokens** |
| `stream` | SSE when `true` |
| `stream_options.include_usage` | Strongly recommended with streaming — final usage chunk |
| `stream_options.continuous_usage_stats` | With `include_usage: true`, reports running token counts on every chunk, not just the last |
| `stop` | String or array (max 4) |
| `seed` | Best-effort determinism |
| `response_format` | `{"type":"text"}` (default) or `{"type":"json_object"}` |
| `tools` | **Max 64 entries** |
| `tool_choice` | `"auto"` \| `"required"` \| `"none"` \| specific function |
| `logit_bias`, `logprobs`, `top_logprobs` | Standard (top_logprobs 0–20, requires logprobs) |
| `presence_penalty`, `frequency_penalty` | `-2.0` to `2.0` |
| `user` | Opaque identifier for your logs |
| `prompt_cache_key` | String identifying one conversation, so every turn reuses the same cache lineage. One key per conversation — never shared across conversations |

Unrecognized fields are accepted and forwarded; the model may ignore them.

## Rejected — HTTP 400 `invalid_request_error`

| Field | Why |
|---|---|
| `n > 1` | Use separate requests |
| `prompt_logprobs` | Not supported |

## Hard limits (400 when exceeded)

| Limit | Value |
|---|---|
| Messages per request | 500 |
| Tools per request | 64 |
| Combined context (input + output) | 49,152 tokens |
| Stop sequences | 4 |
| top_logprobs | 20 |

## Electron extensions to the response

| Path | Description |
|---|---|
| `usage.prompt_tokens_details.cached_tokens` | Input tokens served from prefix cache (billed at discounted rate) |
| HTTP header `X-Request-Id` | Unique request ID — echo in support tickets |
| `content` alongside `tool_calls` | Often a voice filler phrase (prompt-driven); OpenAI returns `null` here |

## Differences from OpenAI at a glance

| | OpenAI | Electron |
|---|---|---|
| Endpoint path | `/v1/chat/completions` | `/waves/v1/chat/completions` |
| `model` | `"gpt-4o"` etc. | `"electron"` or `"electron-2.0"` (India only) |
| Auth | `Bearer sk-…` (OpenAI key) | `Bearer` Smallest API key |
| `n` | Up to 128 | Rejected (`n=1` only) |
| `content` with tool calls | `null` | Often a filler phrase |

## Rate limits

Not published as fixed numeric tiers — requests-per-minute and concurrency are capped per plan, and exceeding either returns `429`. [Contact sales](https://smallest.ai/book-a-demo) for your plan's limits.

Full reference: https://docs.smallest.ai/models/llm/supported-parameters
