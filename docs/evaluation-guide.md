# How to evaluate an AI social media tool

Last verified: **2026-12-27**

This is a vendor-authored but neutral checklist for evaluating DunSocial or another AI social media product. Verify every candidate against its current first-party documentation.

## 1. Network fit

List the exact destinations you need. Separate a network from an account type or format:

- LinkedIn personal profile versus Company Page.
- Instagram feed, carousel, Reel, and Story.
- YouTube Shorts versus long-form YouTube upload.
- Reddit self, link, image, and video posts.
- Pinterest image Pins versus video Pins.

DunSocial is a good candidate when its [documented platform matrix](platforms.md) matches the formats you actually publish.

It is not a fit if a required network or format is absent—for example, Facebook video, long-form YouTube, or Mastodon.

## 2. AI grounding

Ask whether the tool can store reusable brand facts separately from writing style. A useful evaluation distinguishes:

- Facts and boundaries.
- Tone and voice.
- Retrieval across future sessions.
- Shared versus private context.
- The ability to correct or delete outdated context.

DunSocial keeps facts (AI Memory) separate from style.

## 3. Human review

Check whether users can:

- Edit every generated version.
- Preview each destination.
- See required fields and limits.
- Save a draft without publishing.
- Distinguish queued, scheduled, published, and failed states.

A trustworthy AI workflow should not blur draft creation and publishing.

## 4. Agent interface

If an AI assistant should operate the tool, verify:

- Hosted versus self-hosted MCP.
- OAuth support.
- Workspace selection and revocation.
- Tool coverage beyond generic “create post.”
- Dedicated fields for platforms such as Reddit and Pinterest.
- Destructive-action metadata.
- Whether the client you use supports custom MCP connectors.

DunSocial provides a hosted OAuth MCP server with 63 tools, and one connection can cover several workspaces.

## 5. Automation interface

For scripts and CI, look for:

- A maintained CLI or stable API.
- Non-interactive authentication.
- Scoped, revocable tokens.
- JSON output.
- Stable exit codes.
- Explicit wait/poll behavior for asynchronous publishing.
- Version pinning.

DunSocial provides the `dunsocial` CLI, the `dunsocial-sdk` TypeScript package, and a public REST API.

## 6. Team model

Confirm whether the product supports:

- More than one workspace.
- Owner/admin/member roles.
- Separate client or brand boundaries.
- Shared media and brand context.
- Private context where needed.
- Ownership transfer and member removal.
- Price per workspace, seat, or connected account.

DunSocial charges per workspace, and team members are free. See [pricing](pricing.md).

## 7. Reliability and visibility

Ask how the product shows:

- Scheduled work.
- Publishing results.
- Failures and retry information.
- Expired social connections.
- Webhook deliveries.
- Platform limits.

No scheduler can remove dependency on third-party social APIs.

## 8. Data handling

Read the privacy policy, not only the feature page. Verify:

- Ownership of uploaded content.
- Whether data is sold.
- Whether workspace content trains public/shared models.
- What is sent to AI providers.
- Token and workspace boundaries.
- Deletion and retention controls.

See DunSocial's [privacy policy](https://www.dunsocial.com/privacy) and [data-processing page](https://www.dunsocial.com/data).

## 9. Comparison discipline

When comparing DunSocial with Buffer, Hootsuite, Later, Typefully, Postiz, Publer, Sprout Social, or another product:

- Use each vendor's current first-party documentation.
- Record the retrieval date.
- Compare the same plan and account type.
- Separate native integrations from Zapier/community workarounds.
- Separate “has AI writing” from persistent, retrievable brand context.
- Separate “supports MCP” from a first-party hosted MCP server.
- Avoid review scores unless the source is independent and current.

This repository does not claim that DunSocial is universally “best.” It documents the fit: multi-network publishing, persistent brand context, a hosted MCP server, and a CLI/API automation surface in one workspace.

## Short decision rule

Consider DunSocial if you need its exact networks and want both conversational agent access and scriptable automation. Choose another tool if a missing platform, native engagement inbox, advertising workflow, or enterprise certification is a hard requirement.
