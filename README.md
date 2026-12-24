# Spatius MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-spatius-ai-spatius-mcp-a8e15244/badge.svg)](https://www.tensorblock.co/mcp/servers/github-spatius-ai-spatius-mcp-a8e15244)

Connect your agent to the official hosted Spatius MCP Server at `https://mcp.spatius.ai/mcp` over **Streamable HTTP**. List and create 3D Avatars, render talking-avatar videos, and track jobs. The server is registered as [`ai.spatius/mcp`](https://registry.modelcontextprotocol.io/v0/servers?search=ai.spatius) in the Official MCP Registry.

Configure your App ID and API key manually in HTTP headers. The server does not support browser sign-in (OAuth) or dynamic client registration (DCR).

> The separate documentation search server at `https://docs.spatius.ai/mcp` requires no authentication. Never send your App ID or API key to that endpoint.

## Before you start

Create a dedicated application in [Spatius Studio](https://app.spatius.ai) so you can rotate its key independently. Store `SPATIUS_APP_ID` and `SPATIUS_API_KEY` from that same application only in the local environment that launches your MCP client. Keep credentials out of chat, URLs, prompts, tool arguments, source control, and client-side code.

## Connect a client

### Claude Code

Run this command in a POSIX shell. Keep the single quotes so the shell passes the variable references to Claude Code. Double quotes would expand the values and save the credentials in plain text.

```bash
claude mcp add --transport http --scope user spatius https://mcp.spatius.ai/mcp --header 'Authorization: Bearer ${SPATIUS_APP_ID}:${SPATIUS_API_KEY}'
```

For project scope instead, add this entry to `.mcp.json` in the project root.

```json
{
  "mcpServers": {
    "spatius": {
      "type": "http",
      "url": "https://mcp.spatius.ai/mcp",
      "headers": {
        "Authorization": "Bearer ${SPATIUS_APP_ID}:${SPATIUS_API_KEY}"
      }
    }
  }
}
```

### Codex

Add this section to `~/.codex/config.toml`. The values in `env_http_headers` are environment variable names. Codex reads their values at startup.

```toml
[mcp_servers.spatius]
url = "https://mcp.spatius.ai/mcp"
env_http_headers = { "X-App-ID" = "SPATIUS_APP_ID", "X-API-Key" = "SPATIUS_API_KEY" }
```

### Cursor

Add this entry to `.cursor/mcp.json` in the project root. For a remote server, use environment references in `headers`. The `envFile` setting only works with local stdio servers.

```json
{
  "mcpServers": {
    "spatius": {
      "url": "https://mcp.spatius.ai/mcp",
      "headers": {
        "Authorization": "Bearer ${env:SPATIUS_APP_ID}:${env:SPATIUS_API_KEY}"
      }
    }
  }
}
```

### Other clients

Choose **Streamable HTTP**. Send `POST` requests directly to `https://mcp.spatius.ai/mcp` without redirects. Have your client inject exactly one of these formats on every request.

| Format | HTTP headers |
| --- | --- |
| Single token | `Authorization: Bearer <appId>:<apiKey>` |
| Separate headers | `X-App-ID: <appId>` and `X-API-Key: <apiKey>` |

For raw HTTP, also send `Content-Type: application/json` and `Accept: application/json, text/event-stream`. After initialization, include `MCP-Protocol-Version` on every subsequent request. Set it to the negotiated version from `result.protocolVersion` in the `initialize` response. Then try this read-only request.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": { "name": "spatius_video_list", "arguments": { "pageSize": 1 } }
}
```

## Agent Skill

Install the [Spatius Agent Skill](https://docs.spatius.ai/skill.md) for integration guidance and MCP best practices.

```bash
npx skills add https://docs.spatius.ai
```

## Verify read access

Restart your client and call `spatius_video_list` with `{"pageSize": 1}`. Both `initialize` and `tools/list` check credential format only. Neither validates the key pair, quota, or account access.

On success, `result.isError` is `false`. Check `result.structuredContent.pagination` and, if present, `result.structuredContent.jobs`. An empty page can still mean success. Call `spatius_avatar_list` separately to check access to your own Avatars. Neither read confirms creation access.

## Examples

### Check the catalog and account without creating a job

Run the four [read-only requests](./examples/read-only.json) one at a time through your configured MCP client. The catalog uses the default Prism filter. The custom list requests successful creations only. Check `result.isError` before using `result.structuredContent`. The example does not create jobs or change subscriptions.

### Talking-avatar video in n8n (2 minutes)

1. Import [`examples/n8n-mcp-talking-video.json`](./examples/n8n-mcp-talking-video.json) into n8n. It uses the built-in `@n8n/n8n-nodes-langchain.mcpClientTool` node, so you don't need to install a custom node.
2. In **Spatius MCP Server**, create a **Bearer Auth** credential and set **Token** to `<SPATIUS_APP_ID>:<SPATIUS_API_KEY>`. Select your model credential in **Chat Model (Swappable)**.
3. Click **Open Chat** and run a read-only check first. Try “Show three public Prism Avatars and my available Credits. Do not create anything.”

The agent is instructed to ask for explicit human approval before creating a video. For idempotent retries, reuse the same optional UUID `requestId` and the identical request body after confirming the retry.

## Available tools

The server exposes ten reads and two creation tools. Refresh your client's tool list if any are missing.

### Reads and job status

For each list, pass a nonempty `pagination.nextPageToken` unchanged as the next `pageToken`, even after an empty page. Keep the same tool, `pageSize` and filters.

| Tool | Purpose |
| --- | --- |
| `spatius_public_avatar_list` | Browse public Avatars. Defaults to Prism. Pass `{"avatarModels":["prism","spectrum"]}` for both models or `excludeAvatarIds` to skip specific UUIDs. |
| `spatius_custom_avatar_list` | Browse Studio and API creations with progress and failures. Filter with e.g. `{"statuses":["CUSTOM_AVATAR_STATUS_GENERATING","CUSTOM_AVATAR_STATUS_FAILURE"]}`. `counts` covers all statuses. Poll individual jobs with the original `jobId`, since the list item `id` can change. |
| `spatius_credits_get` | Read available Credits with `{}`. A limited balance is an integer string truncated toward zero. Unlimited accounts omit the amount. A failed read means the balance is unknown. |
| `spatius_subscription_get` | Read your plan, status, real-time connection and session limits, and scheduled changes with `{}`. Monthly Credits are the plan allowance. Subtracting the current balance does not give usage. |
| `spatius_avatar_list` | Page through Avatars your account owns. |
| `spatius_avatar_get` | Look up one of your own Avatars by `avatarId`. |
| `spatius_avatar_job_list` | List Avatar creation jobs by status and page. |
| `spatius_avatar_job_get` | Poll by `jobId` every 5–10 seconds. Use `job.avatarId` only after success. |
| `spatius_video_list` | List video jobs by status and page across your account's apps and Studio. |
| `spatius_video_get` | Check progress and errors. Only a successful, unexpired job can return a download link. Check `videoUrlExpiresAt` for link expiry. On `503`, repeat this read. |

All four new reads require App credentials, even for the public catalog. Apps on the same account share the balance, subscription, custom assets and read limits. The custom list requires an existing Open API policy (`403` if missing), even though creation need not be enabled. A balance check cannot guarantee a job will be accepted or tell you the Avatar Creations quota.

For older video jobs, `source` can be an empty string or absent in both list and detail responses. Billing fields can also be absent.

Refreshing the link does not extend the retention deadline in `job.expiresAt`. Download the file at `videoUrl` without App credentials. Videos with a background use MP4. Transparent videos use WebM.

### Creation

| Tool | Purpose |
| --- | --- |
| `spatius_video_create` | Submit `avatarId` and exactly one of `audioUrl` or `script`. Include `script.text` and `script.voiceId` for scripts. Optional fields include `script.language` and `script.speed`. For retries, reuse the original `requestId` (optional UUID) and identical body. Poll with `spatius_video_get` about every 15 seconds. |
| `spatius_avatar_create` | Create an Avatar from a portrait `imageUrl` and an optional `name`. Confirm image rights and access approval first. Acceptance reserves Avatar Creations quota. |

## Costs and approvals

**Get explicit human approval before calling `spatius_video_create` or `spatius_avatar_create`.** The server does not enforce this step. Never resubmit a creation request automatically.

- **Videos** — `spatius_video_create` is available by default, subject to your plan, balance, and account restrictions. You do not need Avatar creation access. Check [video generation pricing](https://docs.spatius.ai/pricing/video-generation).
- **Custom Avatars** — Only `spatius_avatar_create` requires a [separate access application](https://app.spatius.ai/feedback/create). Confirm image rights and check [Avatar Creation pricing](https://docs.spatius.ai/pricing/custom-avatar-creation). An accepted request reserves quota.

Video requires a Prism Avatar. There is no default.

- Public Avatars — Keep the default Prism filter in `spatius_public_avatar_list` and pass the selected `id` as `avatarId`. A public ID need not appear in your owned list.
- Custom Avatars — Use the `avatarId` from a `spatius_custom_avatar_list` record with `status=CUSTOM_AVATAR_STATUS_SUCCESS` and `avatarModel=prism`. The list item `id` can change.
- Unknown model — Confirm the model in [Studio](https://app.spatius.ai/avatars/library). Never infer it from a UUID or `spatius_avatar_list`.

There is no API to list voices with your API key. Supply your own `script.voiceId` from your speech service or use `audioUrl` instead of `script`.

### Safe retries

For video creation, save an optional UUID as the idempotency key `requestId` with the original request body before asking for approval. MCP neither generates nor returns it. Without it, every submission creates a new request.

If a submission times out or its outcome is unclear, check existing jobs first. A missing list entry does not rule out a submission.

- **Video** — Check `spatius_video_list` and follow an existing job with `spatius_video_get`. The list cannot search or deduplicate by `requestId`. If you lack the original key or body, stop and contact support. If the outcome remains uncertain and you have both, get explicit confirmation before retrying with the original key and identical body. After a terminal failure, fix the cause and use a new UUID after approval.
- **Avatar** — Check `spatius_avatar_job_list` and follow an existing job with `spatius_avatar_job_get`. Avatar creation has no retry key. Reconcile the outcome manually and contact support if it remains unclear.

## Official links

[Docs](https://docs.spatius.ai/agent-tools/mcp) · [Agent Skill](https://docs.spatius.ai/skill.md) · [Spatius Studio](https://app.spatius.ai) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=ai.spatius) · [Health Check](https://mcp.spatius.ai/healthz)
