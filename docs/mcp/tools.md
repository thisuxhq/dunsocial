# DunSocial MCP tool reference

Last verified: **2026-12-27**

The hosted DunSocial MCP server registers **63 tools**. Names below are exact.

## Posts and publishing (26)

| Tool | Purpose |
| --- | --- |
| `list_posts` | List posts, filtered by status, account, or date |
| `get_post` | Get one post by ID |
| `validate_post` | Check a post against platform rules without publishing it |
| `schedule_post` | Schedule a general post for one or more accounts |
| `publish_now` | Queue a general post for immediate publishing |
| `get_reddit_requirements` | Read a subreddit's rules and flair options |
| `schedule_reddit_post` | Schedule a Reddit self, link, image, or video post |
| `publish_reddit_now` | Publish a Reddit post immediately |
| `schedule_instagram_post` | Schedule an Instagram feed image, carousel, Reel, or Story |
| `publish_instagram_now` | Publish an Instagram post immediately |
| `schedule_tiktok_post` | Schedule a limited-beta TikTok Direct Post video |
| `publish_tiktok_now` | Publish a limited-beta TikTok Direct Post video immediately |
| `schedule_pinterest_post` | Schedule a Pinterest image Pin |
| `publish_pinterest_now` | Publish a Pinterest image Pin immediately |
| `schedule_discord_post` | Schedule a message to a Discord channel |
| `publish_discord_now` | Publish a message to a Discord channel immediately |
| `schedule_slack_post` | Schedule a message to a Slack channel |
| `publish_slack_now` | Publish a message to a Slack channel immediately |
| `schedule_thread` | Schedule an X thread of 2–25 posts |
| `publish_thread_now` | Publish an X thread immediately |
| `update_post` | Edit a scheduled post without moving it |
| `reschedule_post` | Change the time of a scheduled post, or retry a failed one |
| `cancel_post` | Cancel a scheduled post |
| `delete_post` | Delete a post |
| `get_x_cap_usage` | Read current X monthly posting-cap usage |
| `get_analytics` | Read totals, followers, and top posts per account |

## Drafts (6)

| Tool | Purpose |
| --- | --- |
| `list_drafts` | List your drafts, or the whole workspace's |
| `get_draft` | Get one draft |
| `create_draft` | Save new work without scheduling or publishing |
| `update_draft` | Update a draft |
| `delete_draft` | Delete a draft |
| `schedule_draft` | Check a saved draft and schedule it |

## AI Memory (10)

| Tool | Purpose |
| --- | --- |
| `list_collections` | List memory collections |
| `create_collection` | Create a memory collection |
| `update_collection` | Change a collection's name, color, or visibility |
| `delete_collection` | Delete a collection and its memories |
| `list_memories` | List memories in a collection |
| `save_memory` | Save one memory |
| `save_memories_batch` | Save several memories together |
| `search_memory` | Search selected collections by meaning |
| `update_memory` | Update memory text |
| `delete_memory` | Delete a memory |

## Media (6)

| Tool | Purpose |
| --- | --- |
| `list_media` | List workspace gallery assets |
| `get_media` | Get one media asset and an accessible URL |
| `get_upload_url` | Request a presigned media upload URL |
| `complete_upload` | Confirm an upload and create the gallery asset |
| `update_media_alt_text` | Set or clear an asset's alt text |
| `delete_media` | Delete a media asset |

## Workspaces and accounts (9)

| Tool | Purpose |
| --- | --- |
| `list_workspaces` | List the workspaces this connection covers |
| `get_workspace` | Get one workspace |
| `start_subscription` | Get a checkout link with the price and trial; it never charges |
| `list_members` | List workspace members |
| `list_social_accounts` | List connected publishing accounts and whether they need reconnecting |
| `list_pinterest_boards` | List real boards for a connected Pinterest account |
| `create_pinterest_board` | Create a Pinterest board |
| `list_discord_channels` | List channels in the connected Discord server |
| `list_slack_channels` | List channels in the connected Slack team |

## Personalization (2)

| Tool | Purpose |
| --- | --- |
| `get_personalization` | Read the workspace AI voice |
| `update_personalization` | Update or clear the workspace AI voice, subject to role and scope |

## AI helpers (4)

| Tool | Purpose |
| --- | --- |
| `get_best_posting_times` | Suggest posting times from the workspace's own results |
| `get_daily_ideas` | Get post ideas based on workspace memory |
| `repurpose_content` | Adapt one text for up to 8 networks and their limits |
| `generate_alt_text` | Write alt text for an image asset |

Total: 26 + 6 + 10 + 6 + 9 + 2 + 4 = **63**.

## Prompts (4)

| Prompt | Purpose |
| --- | --- |
| `plan_week` | Draft, check, and propose a 7-day schedule |
| `repurpose_winner` | Find a top post and adapt it for other networks |
| `recover_failed_posts` | Find why posts failed and propose fixes |
| `content_from_memories` | Draft posts from saved workspace facts |

## Resources (2)

| URI | Contents |
| --- | --- |
| `dunsocial://workspace/profile` | Name, timezone, AI voice, and connected accounts |
| `dunsocial://workspace/queue-summary` | The next 7 days, failed posts, and draft count |

With several workspaces, name one: `dunsocial://workspace/acme/profile`.

## Naming the workspace

A connection can cover several workspaces. When `list_workspaces` returns more than one, pass `workspaceId` (ID or slug) on every call. Accounts, drafts, media, and memories belong to one workspace and do not work in another.

## Recommended discovery sequence

An assistant should normally:

1. List or confirm the workspace.
2. List connected social accounts.
3. List memory collections if brand context is needed.
4. Inspect or create a draft.
5. Call `validate_post`, and fix each reported issue before going on.
6. Ask for confirmation where appropriate.
7. Schedule or publish.
8. Report the returned state exactly.

Do not invent workspace IDs, account IDs, collection IDs, Pinterest board IDs, Discord or Slack channel IDs, or media asset IDs.

## Dedicated versus generic publishing tools

Prefer dedicated tools for Reddit, Instagram, TikTok, Pinterest, Discord, and Slack. They make network-specific requirements visible to the client and reduce ambiguous metadata.

The generic `schedule_post` and `publish_now` tools remain useful for other networks, including Facebook Pages, and for multi-account publishing.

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
