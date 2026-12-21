# Atoms API Endpoints

Base URL: `https://api.smallest.ai/atoms/v1` · All requests: `Authorization: Bearer $SMALLEST_API_KEY`

Each endpoint's full request/response schema is on its docs page (append `.md` for raw markdown).

## Agents

| Method & Path | Purpose | Docs |
|---|---|---|
| `POST /agent` | Create agent (name in body). A new agent is single-prompt by default and starts with a live `Main` branch; set the prompt via the branch draft, not at creation. | [link](https://docs.smallest.ai/api-reference/voice-agents/agents/create-a-new-agent) |
| `GET /agents` | List all agents | [link](https://docs.smallest.ai/api-reference/voice-agents/agents/get-all-agents) |
| `GET /agent/{id}` | Get agent | [link](https://docs.smallest.ai/api-reference/voice-agents/agents/get-agent-by-id) |
| `PATCH /agent/{id}` | Update agent metadata (not runtime config — that's the branch draft flow below) | [link](https://docs.smallest.ai/api-reference/voice-agents/agents/update-agent-metadata) |
| — | Archive / unarchive agent | [link](https://docs.smallest.ai/api-reference/voice-agents/agents/delete-agent) |

**Removed (v1 versioning API):** `/agent/{id}/drafts/*` and `/agent/{id}/versions/*`, and `PATCH /workflow/{workflowId}`, all now return `404` (`401` on `PATCH /agent/{id}/versions/{versionId}`). Use the branch endpoints below. Migration mapping: https://docs.smallest.ai/api-reference/deprecations/agent-versioning-migration

## Versioning (branches & revisions)

Every agent has one or more **branches** (a new agent starts with a live `Main`); each branch has one open **draft**; publishing a draft commits an immutable **revision**.

| Method & Path | Purpose | Docs |
|---|---|---|
| `GET /agent/{id}/branches` | List branches — each entry has `isDefault`/`isLive`/`hasOpenDraft` | [link](https://docs.smallest.ai/api-reference/voice-agents/agent-versioning-branches) |
| `PUT /agent/{id}/branches/{branchId}/draft` | Upsert the branch's open draft (creates one if none is open). Pass `expectedRevision` for optimistic-concurrency conflict checks (`409 DraftConflictError` on a clash) | [link](https://docs.smallest.ai/api-reference/voice-agents/agent-versioning-branches) |
| `POST /agent/{id}/branches/{branchId}/draft/publish` | Publish the draft as a new revision. Runs a security scan — `200 {state: "committed"}` if synchronous, `202 {state: "scanning"}` if armed (poll the new revision's `status`) | [link](https://docs.smallest.ai/api-reference/voice-agents/agent-versioning-branches) |
| `POST /agent/{id}/branches/{branchId}/test-call` | Test call against `includeDraft: true`, a specific `revisionId`, or the committed head if both are omitted | [link](https://docs.smallest.ai/api-reference/voice-agents/agent-versioning-branches/test-call) |
| `POST /agent/{id}/branches/{branchId}/live` | Make this branch serve production traffic | [link](https://docs.smallest.ai/api-reference/voice-agents/agent-versioning-branches) |
| `GET /agent/{id}/branches/{branchId}/revisions` | List revisions on a branch | [link](https://docs.smallest.ai/api-reference/voice-agents/agent-versioning-branches) |
| `POST /agent/{id}/branches/{branchId}/revisions/{revisionId}/restore` | Publish an older revision's config as a **new** revision at the branch head (doesn't rewind history) | [link](https://docs.smallest.ai/api-reference/voice-agents/agent-versioning-branches) |

## Agent templates

| Endpoint | Docs |
|---|---|
| `GET /agent-templates` | [link](https://docs.smallest.ai/api-reference/voice-agents/agent-templates/get-agent-templates) |
| `POST /agent/from-template` | [link](https://docs.smallest.ai/api-reference/voice-agents/agent-templates/create-agent-from-template) |

## Calls

| Endpoint | Notes | Docs |
|---|---|---|
| `POST /conversation/outbound` | Body: `agentId`, `phoneNumber` (E.164), `fromNumber` (E.164, required unless the agent has a caller ID attached), optional `variables` (scalars only), optional `priority` (`normal` default \| `urgent`). Always runs the agent's **live** branch — `versionId` does not select a version. Returns `conversationId` | [link](https://docs.smallest.ai/api-reference/voice-agents/calls/start-an-outbound-call) |
| `POST /agent/{id}/branches/{branchId}/test-call` | Debug surface bound to a draft/revision — no `variables` support, counts against test-call slot limits. Not for production traffic. | [link](https://docs.smallest.ai/api-reference/voice-agents/agent-versioning-branches/test-call) |

## Campaigns (bulk outbound)

Create, retrieve (one/all), delete, start/resume, pause. Caller IDs rotate via `fromNumbers` (not `fromNumber`) and the list freezes at creation:
https://docs.smallest.ai/api-reference/voice-agents/campaigns (sibling pages for individual endpoints)

## Knowledge bases

| Endpoint | Docs |
|---|---|
| `POST /knowledgebase` | [link](https://docs.smallest.ai/api-reference/voice-agents/knowledge-base/create-a-knowledge-base) |
| `GET /knowledgebase` (all) / `GET /knowledgebase/{id}` | [link](https://docs.smallest.ai/api-reference/voice-agents/knowledge-base/get-all-knowledge-bases) |

## Conversation logs

| Endpoint | Docs |
|---|---|
| Get all conversation logs | [link](https://docs.smallest.ai/api-reference/voice-agents/logs/get-all-conversation-logs) |
| Search logs by call IDs | [link](https://docs.smallest.ai/api-reference/voice-agents/logs/search-conversation-logs-by-call-i-ds) |
| Get log by ID | [link](https://docs.smallest.ai/api-reference/voice-agents/logs/get-conversation-log-by-id) |

## Account

- `GET` user details: https://docs.smallest.ai/api-reference/voice-agents/user/get-user-details
- `GET` organization details: https://docs.smallest.ai/api-reference/voice-agents/organization/get-organization-details
- Prompt scoring: https://docs.smallest.ai/api-reference/voice-agents/prompt-scoring/score-a-prompt

## Full index

Complete, always-current endpoint list: https://docs.smallest.ai/voice-agents/llms.txt
