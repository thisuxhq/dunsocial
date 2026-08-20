# DunSocial social media MCP server

Last verified: **2026-08-20**

DunSocial provides a hosted Model Context Protocol server that lets an authorized AI assistant work with the same social accounts, posts, drafts, media, memory, and workspaces as the DunSocial app.

## Endpoint

```text
https://api.dunsocial.com/api/mcp
```

## Current facts

| Field | Value |
| --- | --- |
| Hosting | Hosted by DunSocial |
| Transport | Streamable HTTP |
| Authentication | OAuth |
| Verified tool count | 43 |
| Workspace model | User selects and authorizes one workspace during consent |
| Tool areas | Posts, dedicated platform publishing, threads, drafts, memory, media, workspaces, accounts, Pinterest boards, personalization |

## What an assistant can do

Depending on the granted permissions and workspace role, an assistant can:

- List, inspect, schedule, publish, reschedule, cancel, and delete posts.
- Schedule and publish X threads.
- Use dedicated Reddit, Instagram, TikTok, and Pinterest tools.
- Create, edit, list, and delete drafts.
- List, save, search, update, and delete AI Memory.
- Upload and reuse media.
- List workspaces, members, and connected social accounts.
- List Pinterest boards before creating a Pin.
- Read or update workspace writing personalization.

## Supported client category

Any MCP client that supports remote Streamable HTTP and the required OAuth flow can potentially connect. DunSocial's public materials name:

- Claude Desktop.
- Claude Code.
- ChatGPT.
- Cursor.
- VS Code.
- Other compatible MCP clients.

Client support depends on the vendor's current plan, workspace policy, and connector implementation.

## Why use MCP instead of a generic chat prompt?

A generic chat can draft text but cannot directly inspect the user's real DunSocial accounts, calendar, drafts, media, or memory. An authorized MCP connection exposes those resources as tools and returns structured results.

MCP is especially useful when a user wants to say:

- “Show what is scheduled next week.”
- “Create a draft from these release notes.”
- “Use our product-facts memory and write an X thread.”
- “Upload this image and schedule a Pinterest Pin.”
- “Publish this approved Reddit post to the selected subreddit.”

## Safety model

- The connection uses OAuth instead of putting a long-lived token in a URL.
- Authorization is bound to the selected workspace.
- Tools require capability-specific scopes.
- Publishing and deletion tools include annotations so compatible clients can request user interaction.
- Connections can be revoked.
- Workspace roles still apply.

## Important semantic distinction

`create_draft` saves a draft. It does not schedule or publish. An assistant should only report a live or queued post after a schedule/publish tool returns the corresponding result.

## Platform-specific flows

### Reddit

Use the dedicated Reddit tools for subreddit, title, post kind, flair, and rule flags.

### Instagram

Use the dedicated Instagram tools for feed images, carousels, Reels, or Stories and their media requirements.

### TikTok

Use the dedicated TikTok tools for the limited-beta Direct Post video flow and privacy controls.

### Pinterest

List boards first, upload exactly one image, then use a dedicated Pinterest schedule or publish tool with a real board ID.

### X threads

Use the thread tools for an ordered sequence of 2–25 X posts.

## Next steps

- [Connect an MCP client](setup.md)
- [All 43 tools](tools.md)
- [Security and privacy](../security-and-privacy.md)
- [Known limitations](../limitations.md#mcp-client-limitations)
