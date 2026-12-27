# Scheduling, publishing, drafts, and media

Last verified: **2026-12-27**

DunSocial uses one workspace for content that is being prepared, scheduled, published, or reviewed after a failure.

## Compose once, adapt by platform

A user can select several connected accounts from one composer and keep separate editable text for each destination. This matters because a useful LinkedIn post, Reddit submission, Pinterest Pin, and X thread do not share the same shape.

The composer provides platform-specific previews and readiness checks. The exact fields depend on the destination—for example, Reddit needs a subreddit and title, Pinterest needs a board and image, and Discord and Slack need a channel.

## Publish now

“Publish now” submits the content for immediate delivery. Publishing is still asynchronous at the platform level: a request can be accepted and queued before a third-party network confirms the final result.

Agents and scripts should not describe a post as live until the returned result or later status says it is published. A scheduled/queued result is not the same as a confirmed published result.

## Schedule for later

Scheduling stores a future time and delivers the post then. Times use the workspace timezone unless an interface accepts and displays an explicit offset or UTC timestamp.

Users can schedule one idea to several accounts. Each destination is still subject to that network's content rules, authentication state, API availability, and rate limits.

## Smart times and natural posting

Where data is available, DunSocial can suggest a posting slot from account activity or engagement patterns. If there is not enough account data, the product can use fallback recommendations.

Optional natural-posting behavior can vary the exact minute slightly within the selected window. It does not change the intended day or broad time window.

## X threads

X threads contain 2–25 ordered posts. DunSocial supports scheduling and immediate publishing for a complete thread through the app, MCP, and CLI.

Each item must independently meet X text and media requirements. A failure in a sequence can be reported separately from the initial queue action.

## Drafts

A draft is saved work that has not been scheduled or published. The web app saves drafts while you type. Drafts can retain text, selected destinations, media references, and platform-specific options. Drafts left alone are deleted after 14 days, with an optional email first.

Creating a draft is never proof that a post went live. This distinction is especially important for AI agents: use a publish or schedule operation when the user asked for publishing or scheduling.

## Media gallery

The workspace gallery stores uploaded images and videos for reuse. An asset can be attached to a draft, scheduled post, or immediate publish request.

The app can show usage states such as published, scheduled, draft, or unused. Actual upload and network limits differ by file type and destination.

## Calendar and history

**Plan** shows content by week, month, or list. Users can filter or inspect states such as:

- Draft.
- Scheduled.
- Published.
- Failed.
- Cancelled.

The history helps identify failed delivery, avoid accidental repetition, and understand what is planned across connected accounts.

## Reschedule, cancel, and delete

- **Reschedule** changes the delivery time of a scheduled post, or retries a failed one.
- **Edit** changes the text, media, or options of a scheduled post without moving it.
- **Cancel** prevents an eligible scheduled post from being delivered while retaining a cancelled record.
- **Delete** removes the post from DunSocial and is destructive. A post that already went out stays on the network.

Interfaces may require explicit confirmation for destructive operations. MCP tools publish annotations that allow compatible clients to ask for user confirmation.

## Notifications and webhooks

Workspace notification settings can report events such as scheduling, upcoming delivery, publishing success, failure, rescheduling, or draft expiration.

Developer webhooks can report:

- `post.scheduled`
- `post.rescheduled`
- `post.cancelled`
- `post.published`
- `post.publish_failed`
- `social_account.reconnect_required`

Webhook requests are signed. See [analytics and integrations](analytics-and-integrations.md).

## Failure modes

A scheduled post can fail because of:

- An expired or revoked social connection.
- A platform outage or API error.
- Missing platform-specific fields.
- Media that does not meet network requirements.
- A subreddit or community rule.
- A platform rate or usage limit.
- A permission change on the connected account.

DunSocial surfaces failure status, but the user remains responsible for checking important campaigns.

## Related pages

- [Platforms](platforms.md)
- [MCP tool reference](mcp/tools.md)
- [CLI command reference](cli/command-reference.md)
- [Troubleshooting](troubleshooting.md)
