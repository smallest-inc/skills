---
name: voice-agents
description: Build and operate voice agents on Atoms, Smallest AI's voice-agent platform.
  Use when creating AI agents that make or receive phone calls, placing outbound calls or
  bulk call campaigns via API, attaching knowledge bases to agents, fetching conversation
  logs/transcripts, or embedding a talking voice agent in a web or mobile app.
license: MIT
compatibility: Requires internet access and a Smallest AI API key (SMALLEST_API_KEY).
---

# Smallest AI Voice Agents (Atoms)

In the docs and dashboard this is branded **Voice Agents**; in the API and Python SDK the platform is still called **Atoms** — REST base path `/atoms/v1`, SDK client `client.atoms`. Build agents in the [console](https://app.smallest.ai/dashboard) or via REST API, then run inbound/outbound calls, campaigns, and web/mobile voice sessions.

> **Setup:** Requires `SMALLEST_API_KEY` — see the `setup-api-key` skill.

**Base URL:** `https://api.smallest.ai/atoms/v1` · Auth: `Authorization: Bearer $SMALLEST_API_KEY`

## Quick Start — create an agent and place a call

### 1. Create an agent (from template is fastest)

```bash
# From a template
curl -X POST "https://api.smallest.ai/atoms/v1/agent/from-template" \
  -H "Authorization: Bearer $SMALLEST_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"templateId": "<template-id>"}'   # GET /agent-templates to list

# Or blank — a new agent is single-prompt by default; create_agent can't set
# the prompt itself, write it to the Main branch's draft and publish (see below)
curl -X POST "https://api.smallest.ai/atoms/v1/agent" \
  -H "Authorization: Bearer $SMALLEST_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "Support Agent"}'
```

### 2. Place an outbound call

```bash
curl -X POST "https://api.smallest.ai/atoms/v1/conversation/outbound" \
  -H "Authorization: Bearer $SMALLEST_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "agentId": "60d0fe4f5311236168a109ca",
    "phoneNumber": "+1234567890",
    "fromNumber": "+1234567899",
    "variables": {"customer_name": "Sarah"}
  }'
```

Response: `{"status": true, "data": {"conversationId": "CALL-..."}}`. `fromNumber` (E.164, must exactly match a number your org owns) is required unless the agent already has a caller ID attached — otherwise the call is refused with `400`. Every call from this endpoint runs the agent's **live branch**; you cannot pick a version or branch per call here (see versioning below). `variables` values must be scalar (`string`/`number`/`boolean`) — nested objects return `400`. Optional `priority: "urgent"` jumps your own queue when concurrency is saturated.

### Python SDK

```python
# pip install "smallestai>=5.2.0"
from smallestai import SmallestAI

client = SmallestAI()  # reads SMALLEST_API_KEY, or pass api_key="sk_..."
agent_id = client.atoms.agents.create_agent(name="Support Agent").data
client.atoms.calls.start_outbound_call(
    agent_id=agent_id,
    phone_number="+1234567890",
    request_options={"additional_body_parameters": {"fromNumber": "+1234567899"}},
)
```

## ⚠️ The versioning lifecycle — read before editing agents

Agent config (prompt, tools, voice, language, post-call metrics) lives on **branches**. Every agent starts with a `Main` branch, live from day one. The flow:

```
1. Create the agent               POST   /agent
2. Find the Main branch           GET    /agent/{agentId}/branches
3. Write to the branch's draft    PUT    /agent/{agentId}/branches/{branchId}/draft
4. Publish the draft              POST   /agent/{agentId}/branches/{branchId}/draft/publish
5. (Optional) test call           POST   /agent/{agentId}/branches/{branchId}/test-call
6. Make the branch live           POST   /agent/{agentId}/branches/{branchId}/live
7. Place a real call              POST   /conversation/outbound
```

Each branch has one open draft at a time (edits upsert into it); publishing commits an **immutable revision**. A new agent's `Main` branch is already live, so step 6 is only needed when publishing on a non-live branch. Full guide: https://docs.smallest.ai/voice-agents/developer-guide/build/agent-crews/versioning-lifecycle

**This replaced an older "fork a draft from the current version → edit → publish → activate" model built on `/agent/{id}/drafts/*` and `/agent/{id}/versions/*`.** Those v1 endpoints are **removed** — they now return `404` (`401` for `PATCH /agent/{id}/versions/{versionId}`). If you see old code calling them, or using `PATCH /workflow/{workflowId}`, migrate it to the branch endpoints above. Mapping table: https://docs.smallest.ai/api-reference/deprecations/agent-versioning-migration

Two traps that cause silent production failures:

1. **`POST /conversation/outbound` always runs the live branch** — `versionId` in the request body doesn't select a version; the call log records whichever version actually ran. To test a specific branch or draft, use `POST /agent/{id}/branches/{branchId}/test-call` with `revisionId` or `includeDraft: true` instead.
2. **Before a production call**, fetch `GET /agent/{agentId}/branches/{branchId}` (or the revision you intend to run) and confirm the prompt/`firstMessage` match your intent — publishing on a non-live branch does nothing to production until you call `.../live`.

## API surface

| Area | Endpoints |
|---|---|
| Agents | `POST /agent`, `GET /agents`, `GET /agent/{id}`, `PATCH` metadata, archive |
| Versioning | `GET /agent/{id}/branches`, `PUT .../draft`, `POST .../draft/publish`, `POST .../test-call`, `POST .../live`, `GET .../revisions` |
| Templates | `GET /agent-templates`, `POST /agent/from-template` |
| Calls | `POST /conversation/outbound` (body: `agentId`, `phoneNumber`, `fromNumber`, `variables`, `priority`) |
| Campaigns (bulk calling) | create / get / list / delete / start / pause — caller IDs rotate via `fromNumbers` |
| Knowledge bases | `POST /knowledgebase`, get / list, attach to agents |
| Logs | conversation logs by ID, by call IDs, list all |
| Misc | user / org details, prompt scoring |

Full endpoint reference: [references/api-endpoints.md](references/api-endpoints.md)

## Embedding agents in apps

- **Web**: `@smallest-ai/agent-sdk` on npm — mic capture, playback, event streaming over the Realtime Agent WebSocket API: https://docs.smallest.ai/voice-agents/integrate/web-socket-sdk
- **React Native / iOS (Swift) / Android (Kotlin) / Flutter**: talk to the Realtime Agent WebSocket API directly (the web SDK depends on browser-only `getUserMedia`/`AudioContext`): https://docs.smallest.ai/voice-agents/integrate/embed-a-voice-agent
- **Python real-time agents**: Agent Crews SDK (nodes, sessions, events, graphs) — your code owns the LLM turn, the platform owns speech/telephony/turn-taking: https://docs.smallest.ai/voice-agents/developer-guide/get-started/overview
- **Telephony**: rent a number (Plivo and others) or bring your own via SIP trunking (Twilio, Telnyx, Vonage, or any SIP-speaking PBX): https://docs.smallest.ai/voice-agents/telephony/phone-numbers — the dashboard's old "Import SIP" flow is gone; its API equivalent `POST /product/import-phone-number` still works but is deprecated in favor of the dedicated SIP Trunks flow.

## Error handling

| HTTP | Common causes |
|---|---|
| 400 | Invalid `agentId` / `phoneNumber` (must be E.164) / missing `fromNumber` with no caller ID attached / agent archived |
| 401 | Bad or rotated `SMALLEST_API_KEY` (must start with `sk_`) |
| 403 | Key's role/scope/workspace doesn't cover this endpoint — check the `error_type` in the body (`permission-denied`, `scope-denied`, `not-member`, `session-required`) rather than matching on message text |
| 429 | Rate limited — retry with exponential backoff (start ~500ms, cap ~30s); honor `Retry-After` |

Full reference: https://docs.smallest.ai/voice-agents/resources/error-reference

## Links

- Platform overview: https://docs.smallest.ai/voice-agents/overview
- Dashboard quick start: https://docs.smallest.ai/voice-agents/quickstart
- API reference: https://docs.smallest.ai/api-reference/voice-agents
- MCP server for AI assistants: https://docs.smallest.ai/voice-agents/mcp/getting-started/manual-setup
