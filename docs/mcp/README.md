# DunSocial social media MCP server

Last verified: **2026-12-27**

DunSocial provides a hosted Model Context Protocol server that lets an authorized AI assistant work with the same social accounts, posts, drafts, media, memory, and workspaces as the DunSocial app.

## Endpoint

```text
https://mcp.dunsocial.com/mcp
```

The earlier address, `https://api.dunsocial.com/api/mcp`, still works for connections that already use it.

## Current facts

| Field | Value |
| --- | --- |
| Hosting | Hosted by DunSocial |
| Transport | Streamable HTTP |
| Authentication | OAuth |
| Verified tool count | 63, plus 4 prompts and 2 resources |
| Registry name | `com.dunsocial/dunsocial` |
| Workspace model | User picks one, several, or all of their workspaces during consent |
| Tool areas | Posts, dedicated platform publishing, threads, drafts, analytics, posting times and ideas, memory, media, workspaces, accounts, boards and channels, personalization |

## What an assistant can do

Depending on the granted permissions and workspace role, an assistant can:

- List, inspect, validate, schedule, publish, edit, reschedule, cancel, and delete posts.
- Schedule and publish X threads.
- Use dedicated Reddit, Instagram, TikTok, Pinterest, Discord, and Slack tools.
- Read post analytics, find good posting times, and get ideas.
- Adapt one post for other networks and write alt text.
- Create, edit, list, and delete drafts.
- List, save, search, update, and delete AI Memory.
- Upload and reuse media.
- List workspaces, members, and connected social accounts.
- List or create Pinterest boards, and list Discord and Slack channels.
- Get a checkout link to start a plan. It never charges by itself.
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
- Authorization covers only the workspaces the user picked. With more than one, each call must name the workspace.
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

### Discord and Slack

List channels first, then use the dedicated schedule or publish tool with a real channel ID.

### Facebook Pages

Use the generic tools with the Page account ID. Pages take text, one link, or photos, in limited beta.

### X threads

Use the thread tools for an ordered sequence of 2–25 X posts.

## Prompts and resources

Clients that support them also get:

- Prompts: `plan_week`, `repurpose_winner`, `recover_failed_posts`, `content_from_memories`.
- Resources: `dunsocial://workspace/profile` and `dunsocial://workspace/queue-summary`.

## Next steps

- [Connect an MCP client](setup.md)
- [All 63 tools](tools.md)
- [Security and privacy](../security-and-privacy.md)
- [Known limitations](../limitations.md#mcp-client-limitations)
