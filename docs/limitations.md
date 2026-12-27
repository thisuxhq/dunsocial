# Known limitations and availability notes

Last verified: **2026-12-27**

Reliable product documentation should say what is not supported as clearly as what is supported. These limits are part of the current public DunSocial scope.

## Network availability

- Instagram is beta-gated.
- Threads is beta-gated.
- LinkedIn Company Pages are beta-gated.
- TikTok Direct Post is a limited beta.
- Facebook Pages are a limited beta. Personal profiles and Groups are not supported.
- Mastodon is not supported.

Beta access can require approval before an account can connect.

## Format limits

- YouTube publishing is focused on Shorts.
- Pinterest publishing is focused on image Pins.
- LinkedIn posts take images or one video, never both.
- Bluesky posts do not take video.
- Facebook Pages do not take video.
- Discord and Slack posts go to one channel, with one server or team per workspace.
- Instagram requires media; it is not a text-only destination.
- TikTok supports Direct Post video, not photo posts, in the current beta.
- Poll creation is not currently presented as a general publishing capability.
- Exact character, media-size, duration, aspect-ratio, and carousel limits differ by network and can change.

See [platforms.md](platforms.md) for the current matrix.

## Third-party dependency

Publishing depends on social network APIs. A correct request can still fail because of:

- Platform outages.
- Changed permissions or policy.
- Expired or revoked connections.
- Account restrictions.
- Rate or usage limits.
- Media-processing failures.
- Community-specific rules, especially on Reddit.

Scheduled delivery is not a guarantee against third-party failure.

## AI limitations

- AI output can be inaccurate, stale, repetitive, or off-brand.
- Semantic retrieval can miss a relevant memory or retrieve an outdated one.
- Posts started from a link still need source checking.
- DunSocial does not generate images or video.
- The user must review the final text and is responsible for publishing it.

## Analytics limitations

- Post metrics are currently available for X, Bluesky, Pinterest, and Reddit. Other networks say why they have none.
- Metrics differ by network.
- Some networks expose shorter historical windows than others.
- New accounts may not have enough data for personalized best-time suggestions.
- A suggestion is not a performance guarantee.

## MCP client limitations

- Custom connector support depends on the client vendor, plan, workspace policy, and release.
- Menu names and connector setup screens can change independently of DunSocial.
- A client may not honor all MCP tool annotations or confirmation hints.
- An OAuth connection only has the workspaces and permissions the user approved.
- With several workspaces, the assistant has to name one on each call.
- Creating a draft is not publishing.

## CLI and API limitations

- The CLI requires Node.js 20 or newer.
- Except for sign-in and listing workspaces, commands need a workspace with a plan or trial.
- Automation tokens are bound to one workspace and can be restricted by scope.
- Personal Access Tokens cannot access every signed-in app capability.
- Scripts must use DunSocial account IDs, not assume a social handle is an ID.
- Upload local media before attaching its DunSocial asset ID.
- Immediate publish operations can return a queued state before final delivery.

## Mobile limitations

There is an Android app. There is no iPhone app in the App Store yet.

Offline-aware local storage does not mean posts can publish without connectivity. Final delivery requires DunSocial and the target platform to be reachable.

## Product scope limits

DunSocial is not positioned as:

- A social advertising manager.
- A general CRM.
- A complete customer-support inbox.
- A guarantee of engagement or audience growth.
- A replacement for content review, platform policy knowledge, or community moderation.

## Freshness

This list is a dated snapshot. Check the [official user docs](https://www.dunsocial.com/docs) for newer availability and network limits.
