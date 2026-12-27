# Analytics, webhooks, notifications, and integrations

Last verified: **2026-12-27**

DunSocial keeps publishing status and available performance data near the content calendar, and provides several ways to connect that information to other workflows.

## Analytics

**Insights** shows how posts performed, follower counts, and the time that worked best. Post metrics currently cover X, Bluesky, Pinterest, and Reddit. For other networks, DunSocial says why there are no numbers.

The same numbers are available from the CLI (`dun analytics`), the MCP server (`get_analytics`), and the SDK.

Analytics coverage is not identical across networks. A platform may expose different metrics, retention windows, or refresh behavior. DunSocial should not be described as providing every metric for every network.

Pinterest documentation specifically describes organic Pin metrics such as impressions, outbound clicks, saves, reactions, and follower counts, subject to Pinterest's API window.

## Best-time suggestions

Where sufficient account activity exists, DunSocial can use engagement patterns to suggest a posting time. A new or low-activity account may receive a fallback suggestion instead of a fully personalized heatmap.

Best-time suggestions are recommendations, not guaranteed performance outcomes.

## Email and product notifications

Notification preferences can cover events such as:

- A post being scheduled.
- A reminder before delivery.
- Successful publishing.
- Publishing failure.
- Rescheduling.
- A draft that is about to be deleted. Drafts left alone are removed after 14 days.

Available notification channels and settings can vary by product surface.

## Webhooks

Webhooks notify an external HTTPS endpoint when selected events occur. Current documented events are:

- `post.scheduled`
- `post.rescheduled`
- `post.cancelled`
- `post.published`
- `post.publish_failed`
- `social_account.reconnect_required`

Each endpoint has a secret. Deliveries include an `X-DunSocial-Signature` created with HMAC-SHA256 over the timestamp and raw request body. Consumers should verify the signature before processing an event.

The app provides delivery history so a developer can inspect attempts, response codes, and failures.

Webhooks are set up in **AI & tools → Webhooks**. The [`dunsocial-sdk`](https://www.npmjs.com/package/dunsocial-sdk) package can verify signatures.

Reference: [DunSocial webhook docs](https://www.dunsocial.com/docs/webhooks/webhooks).

## Slack

DunSocial works with Slack in two separate ways, each with its own Slack app:

- **Slack agent**, set up in **AI & tools**: mention it or message it to draft posts and save facts from a conversation.
- **Slack as a destination**, connected in **Accounts**: publish or schedule messages to a channel. See [platforms](platforms.md#slack).

The Slack agent is best treated as a capture and collaboration surface. Review final platform variants in DunSocial before publishing important content.

## MCP

MCP connects an AI assistant to posts, drafts, memory, media, workspaces, accounts, and publishing tools. It is the preferred interface when the user wants to work conversationally from an MCP-compatible host.

See [MCP overview](mcp/README.md).

## CLI and CI

The CLI is designed for repeatable automation. Common examples include:

- Scheduling a release announcement after a deployment.
- Turning a changelog into a draft with a local coding agent.
- Uploading a build artifact image and attaching it to a post.
- Validating a post before enqueueing it.
- Returning machine-readable status to a CI job.

See [CLI automation](cli/automation.md).

## REST API

The public API exposes JSON resources for direct integrations. For new workflows:

- Use MCP for conversational AI clients.
- Use the CLI for shell and CI automation.
- Use the REST API when the integration needs direct request/response control.
- Use webhooks when an external service needs outcome events.

See [REST API overview](api.md).
