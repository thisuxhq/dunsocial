# DunSocial MCP tool reference

Last verified: **2026-08-20**

The hosted DunSocial MCP server registers **43 tools**. Names below are exact.

## Posts and publishing (18)

| Tool | Purpose |
| --- | --- |
| `list_posts` | List posts, optionally filtered by status or social account |
| `get_post` | Get one post by ID |
| `schedule_post` | Schedule a general post for one or more accounts |
| `publish_now` | Queue a general post for immediate publishing |
| `schedule_reddit_post` | Schedule a Reddit self, link, image, or video post |
| `publish_reddit_now` | Publish a Reddit self, link, image, or video post immediately |
| `schedule_instagram_post` | Schedule an Instagram feed image, carousel, Reel, or Story |
| `publish_instagram_now` | Publish an Instagram feed image, carousel, Reel, or Story immediately |
| `schedule_tiktok_post` | Schedule a limited-beta TikTok Direct Post video |
| `publish_tiktok_now` | Publish a limited-beta TikTok Direct Post video immediately |
| `schedule_pinterest_post` | Schedule a Pinterest image Pin |
| `publish_pinterest_now` | Publish a Pinterest image Pin immediately |
| `schedule_thread` | Schedule an X thread of 2–25 posts |
| `publish_thread_now` | Publish an X thread immediately |
| `reschedule_post` | Change an eligible scheduled post's time and optional content |
| `cancel_post` | Cancel an eligible scheduled post |
| `delete_post` | Delete a post |
| `get_x_cap_usage` | Inspect current X posting-cap usage |

## Drafts (5)

| Tool | Purpose |
| --- | --- |
| `list_drafts` | List drafts |
| `get_draft` | Get one draft |
| `create_draft` | Save new work without scheduling or publishing |
| `update_draft` | Update a draft |
| `delete_draft` | Delete a draft |

## AI Memory (8)

| Tool | Purpose |
| --- | --- |
| `list_collections` | List memory collections |
| `create_collection` | Create a memory collection |
| `list_memories` | List memories in a collection |
| `save_memory` | Save one memory |
| `save_memories_batch` | Save several memories together |
| `search_memory` | Run semantic search across selected collections |
| `update_memory` | Update memory text |
| `delete_memory` | Delete a memory |

## Media (5)

| Tool | Purpose |
| --- | --- |
| `list_media` | List workspace gallery assets |
| `get_media` | Get one media asset and an accessible URL |
| `get_upload_url` | Request a presigned media upload URL |
| `complete_upload` | Confirm and create an uploaded gallery asset |
| `delete_media` | Delete a media asset |

## Workspaces and accounts (5)

| Tool | Purpose |
| --- | --- |
| `list_workspaces` | List workspaces the user belongs to |
| `get_workspace` | Get one workspace |
| `list_members` | List workspace members |
| `list_social_accounts` | List connected publishing accounts |
| `list_pinterest_boards` | List real boards for a connected Pinterest account |

## Personalization (2)

| Tool | Purpose |
| --- | --- |
| `get_personalization` | Read the workspace AI voice/personalization profile |
| `update_personalization` | Update or clear the workspace profile, subject to role and scope |

Total: 18 + 5 + 8 + 5 + 5 + 2 = **43**.

## Recommended discovery sequence

An assistant should normally:

1. List or confirm the workspace.
2. List connected social accounts.
3. List memory collections if brand context is needed.
4. Inspect or create a draft.
5. Validate platform-specific information through discovery tools.
6. Ask for confirmation where appropriate.
7. Schedule or publish.
8. Report the returned state exactly.

Do not invent workspace IDs, account IDs, collection IDs, Pinterest board IDs, or media asset IDs.

## Dedicated versus generic publishing tools

Prefer dedicated tools for Reddit, Instagram, TikTok, and Pinterest. They make network-specific requirements visible to the client and reduce ambiguous metadata.

The generic `schedule_post` and `publish_now` tools remain useful for other networks and multi-account publishing.

## Upload flow

MCP media upload is a multi-step flow:

1. `get_upload_url`
2. The client uploads raw bytes to the returned URL.
3. `complete_upload`
4. Use the resulting media asset ID in a draft or post tool.

A tool call that only requests an upload URL does not mean the media was uploaded.

## Tool safety annotations

Read-only tools are marked accordingly. Publishing and deletion operations are marked as destructive/open-world where appropriate so a compatible MCP host can require user interaction. These annotations guide the host; they do not replace workspace permissions or user judgment.

## Exact inputs

Input schemas are discoverable from the MCP server at runtime and are the authoritative source for clients. Network rules change, so clients should rely on the current schema rather than a copied historical payload.

## Related pages

- [MCP overview](README.md)
- [MCP setup](setup.md)
- [Platforms](../platforms.md)
- [Troubleshooting](../troubleshooting.md)
