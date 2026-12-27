# DunSocial REST API

Last verified: **2026-12-27**

DunSocial provides a public, app-facing REST API for custom applications and integrations.

## Base URL

```text
https://api.dunsocial.com
```

Requests and responses use JSON over HTTPS. Most content routes require a bearer token and a workspace identifier.

## Public resource areas

- User profile and devices.
- Workspaces, members, invitations, and roles.
- Posts, scheduling, publishing, rescheduling, cancellation, and history.
- Drafts.
- Media upload and gallery assets.
- AI Memory collections and semantic search.
- Post validation without publishing.
- Post analytics.
- AI-assisted operations available to signed-in app sessions.
- Connected social accounts.
- Webhook endpoints and deliveries.
- Notifications.

Internal workers, billing webhooks, platform delivery workers, and admin-only routes are intentionally outside the public reference.

## Authentication choices

### Session tokens

Session authentication is intended for signed-in users and app experiences.

### Personal Access Tokens

Workspace-bound Personal Access Tokens are intended for scripts, local agents, and CI. Tokens can be limited to scopes such as workspace reads, post reads, scheduling, publishing, deletion, drafts, media, and memory.

Store tokens as secrets. Do not place them in URLs, source files, logs, or public issue reports.

### MCP OAuth

MCP clients should use the MCP endpoint and OAuth flow instead of directly minting a long-lived API token. See [MCP setup](mcp/setup.md).

## Common headers

```http
Authorization: Bearer YOUR_TOKEN
Content-Type: application/json
X-Workspace-Id: YOUR_WORKSPACE_ID
```

## Example

```bash
curl https://api.dunsocial.com/api/posts \
  -H "Authorization: Bearer $DUN_TOKEN" \
  -H "X-Workspace-Id: $DUN_WORKSPACE_ID"
```

## TypeScript SDK

[`dunsocial-sdk`](https://www.npmjs.com/package/dunsocial-sdk) is a small typed client over the same API. It runs on Node.js 20+, Bun, and Cloudflare Workers.

```bash
npm install dunsocial-sdk
```

```ts
import { DunSocial } from 'dunsocial-sdk';

const dun = new DunSocial({
  token: process.env.DUN_TOKEN,
  workspaceId: process.env.DUN_WORKSPACE_ID
});

await dun.posts.schedule({
  content: 'Shipping from the SDK.',
  socialAccountIds: ['ACCOUNT_ID'],
  scheduledAt: new Date(Date.now() + 60 * 60 * 1000)
});
```

It also verifies signed webhooks. See the [SDK docs](https://www.dunsocial.com/docs/sdk).

## Choosing API, SDK, CLI, or MCP

| Need | Recommended interface |
| --- | --- |
| Chat with an AI assistant and let it discover tools | MCP |
| Run a command in a terminal, local agent, or CI | CLI |
| Post from a TypeScript or JavaScript app | SDK |
| Build a custom integration with exact HTTP control | REST API |
| React to publish outcomes | Webhooks |

## Errors and limits

The API uses normal HTTP status codes for validation, authentication, authorization, missing resources, conflicts, payload limits, rate limits, and server errors. A workspace without a plan returns 402 with a billing link. Clients should retry rate limits and temporary server failures with backoff, but should not retry authorization failures without changing credentials or scope.

Social network limits can apply in addition to DunSocial API limits.

## Reference

- [Full public API documentation](https://www.dunsocial.com/docs/api)
- [OpenAPI document](https://api.dunsocial.com/api/openapi.json)
- [CLI](cli/README.md)
- [MCP](mcp/README.md)
- [Webhooks](analytics-and-integrations.md#webhooks)
