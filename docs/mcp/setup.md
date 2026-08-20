# Connect Claude, ChatGPT, Cursor, or another MCP client

Last verified: **2026-08-20**

The stable part of setup is the endpoint and OAuth flow. Client menu names can change, so consult the client's current MCP documentation if its interface differs.

## Endpoint

```text
https://api.dunsocial.com/api/mcp
```

Add the endpoint without a token. The client should open DunSocial in a browser so you can sign in, select a workspace, and approve access.

## Generic setup

1. Open the client's MCP, connectors, integrations, or tools settings.
2. Add a custom remote MCP server.
3. Name it `DunSocial`.
4. Use `https://api.dunsocial.com/api/mcp` as the server URL.
5. Start the OAuth authorization flow.
6. Sign in to DunSocial.
7. Select the intended workspace.
8. Review and approve permissions.
9. Return to the client and test with a read-only request such as “List my connected social accounts.”

## Claude Code

```bash
claude mcp add --transport http --scope user dunsocial https://api.dunsocial.com/api/mcp
```

Then use Claude Code's MCP command to authorize and inspect the connection.

## Cursor

A typical remote MCP configuration is:

```json
{
  "mcpServers": {
    "dunsocial": {
      "url": "https://api.dunsocial.com/api/mcp"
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
      "url": "https://api.dunsocial.com/api/mcp"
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

The OAuth connection uses separate capabilities for workspace reads/writes, drafts, scheduling, publishing, deletion, memory, and media. The exact consent copy can vary by client.

If a previously created connection can read but not perform a newer write operation, revoke and reconnect it so the client can request the current permissions.

## Revocation

Revoke an MCP connection from DunSocial workspace settings when:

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
- [DunSocial MCP health metadata](https://api.dunsocial.com/api/mcp/health)
- [Tool reference](tools.md)
