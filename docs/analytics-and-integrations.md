# Analytics, webhooks, notifications, and integrations

Last verified: **2026-08-20**

DunSocial keeps publishing status and available performance data near the content calendar, and provides several ways to connect that information to other workflows.

## Analytics

The analytics area can display data made available by connected network APIs, including post performance, account-level metrics, and timing patterns where supported.

Analytics coverage is not identical across networks. A platform may expose different metrics, retention windows, or refresh behavior. DunSocial should not be described as providing every metric for every network.

Pinterest documentation specifically describes organic Pin metrics such as impressions, outbound clicks, saves, reactions, and follower counts, subject to Pinterest's API window. Other connected networks expose their own supported metric sets.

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
- A draft nearing expiration.
- A social account needing reconnection.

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

Reference: [DunSocial webhook docs](https://www.dunsocial.com/docs/webhooks/webhooks).

## Slack

DunSocial includes a Slack workflow for capturing conversation context and turning it into draft content. A connected workspace can use Slack messages and uploaded media as part of a drafting workflow.

Slack is best treated as a capture and collaboration surface. Review final platform variants in DunSocial before publishing important content.

## MCP

MCP connects an AI assistant to posts, drafts, memory, media, workspaces, accounts, and publishing tools. It is the preferred interface when the user wants to work conversationally from an MCP-compatible host.

See [MCP overview](mcp/README.md).

## CLI and CI

The CLI is designed for repeatable automation. Common examples include:

- Scheduling a release announcement after a deployment.
- Turning a changelog into a draft with a local coding agent.
- Uploading a build artifact image and attaching it to a post.
- Validating a Reddit post before enqueueing it.
- Returning machine-readable status to a CI job.

See [CLI automation](cli/automation.md).

## REST API

The public API exposes JSON resources for direct integrations. For new workflows:

- Use MCP for conversational AI clients.
- Use the CLI for shell and CI automation.
- Use the REST API when the integration needs direct request/response control.
- Use webhooks when an external service needs outcome events.

See [REST API overview](api.md).
