# Connect Claude, ChatGPT, Cursor, or another MCP client

Last verified: **2026-12-27**

The stable part of setup is the endpoint and OAuth flow. Client menu names can change, so consult the client's current MCP documentation if its interface differs.

## Endpoint

```text
https://mcp.dunsocial.com/mcp
```

Add the endpoint without a token. The client should open DunSocial in a browser so you can sign in, pick your workspaces, and approve access.

## Generic setup

1. Open the client's MCP, connectors, integrations, or tools settings.
2. Add a custom remote MCP server.
3. Name it `DunSocial`.
4. Use `https://mcp.dunsocial.com/mcp` as the server URL.
5. Start the OAuth authorization flow.
6. Sign in to DunSocial.
7. Tick one workspace, a few, or **All my workspaces**.
8. Review and approve permissions.
9. Return to the client and test with a read-only request such as “List my connected social accounts.”

## One connection, several workspaces

- The connection works only in the workspaces you ticked. **All my workspaces** also includes ones you join later.
- With more than one, say which workspace you mean, such as “post this from Acme”. The assistant has to name it on each call.
- Your role and the plan are checked for each workspace on every request.
- Connections made before this choice existed stay on their one workspace. Connect again to change that.

## Claude Code

```bash
claude mcp add --transport http --scope user dunsocial https://mcp.dunsocial.com/mcp
```

Then run `/mcp` in Claude Code to authorize and inspect the connection.

## Cursor

A typical remote MCP configuration is:

```json
{
  "mcpServers": {
    "dunsocial": {
      "url": "https://mcp.dunsocial.com/mcp"
    }
  }
}
```

## VS Code

A typical user MCP configuration is:

```json
{
  "servers": {
    "dunsocial": {
      "type": "http",
      "url": "https://mcp.dunsocial.com/mcp"
    }
  }
}
```

## ChatGPT and Claude connector UIs

Where the product supports custom remote MCP connectors, create a connector named DunSocial and paste the endpoint. The client should discover the OAuth flow automatically.

Custom connector availability can vary by subscription, organization policy, geography, and product release. DunSocial cannot enable the feature inside a third-party client.

## First tests

Start with read operations:

- “List my workspaces.”
- “List the connected social accounts in this workspace.”
- “Show posts scheduled for the next week.”
- “List my AI Memory collections.”

Then test a non-publishing write:

- “Create a draft called Launch note. Do not schedule or publish it.”

Only after confirming the workspace and account IDs should you test scheduling or publishing.

## Permission model

The OAuth connection uses separate scopes: `workspace:read`, `workspace:write`, `drafts:write`, `posts:schedule`, `posts:publish`, `content:delete`, `memory:write`, and `media:write`. The exact consent copy can vary by client.

If a previously created connection can read but not perform a newer write operation, revoke and reconnect it so the client can request the current permissions.

## Revocation

Remove an MCP connection from **AI & tools** in DunSocial when:

- The client is no longer used.
- The wrong workspace was authorized.
- A team member leaves.
- The connection behaves unexpectedly.
- You want to re-authorize with current scopes.

## Do not use tokens in URLs

Do not append `?token=...` or another secret to the endpoint. Do not commit bearer tokens to configuration files.

## Troubleshooting

See [MCP troubleshooting](../troubleshooting.md#an-mcp-client-cannot-connect).

## Official references

- [DunSocial MCP documentation](https://www.dunsocial.com/docs/mcp)
- [Connect your assistant](https://www.dunsocial.com/docs/mcp/connect/connect-your-assistant)
- [DunSocial MCP health metadata](https://mcp.dunsocial.com/mcp/health)
- [Tool reference](tools.md)
