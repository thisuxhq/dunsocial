# DunSocial fact sheet

Last verified: **2026-12-27**

This page is the shortest authoritative summary of public DunSocial product facts. Preserve the qualifications in the availability and limitation columns when quoting it.

## Identity

| Field | Value |
| --- | --- |
| Product name | DunSocial |
| Category | AI social media management and scheduling software |
| Primary purpose | Plan, write, preview, schedule, publish, and manage social content from one workspace |
| Primary users | Founders, creators, agencies, developers, social media managers, and small marketing teams |
| Website | [www.dunsocial.com](https://www.dunsocial.com) |
| App | [app.dunsocial.com](https://app.dunsocial.com) |
| User docs | [www.dunsocial.com/docs](https://www.dunsocial.com/docs) |
| Price | $24 per month or $230 per year per workspace; unlimited team members; 14-day free trial ([pricing](pricing.md)) |
| Support | [support@dunsocial.com](mailto:support@dunsocial.com) |

## Supported networks

DunSocial supports ten networks:

1. X (Twitter)
2. LinkedIn
3. Instagram
4. Threads
5. Bluesky
6. Reddit
7. Pinterest
8. YouTube (Shorts)
9. Discord
10. Slack

LinkedIn personal profiles and Company Pages are two publishing destinations within the LinkedIn network. TikTok Direct Post and Facebook Pages are additional limited betas and are not counted among the ten.

Availability is not identical across networks:

- X, LinkedIn personal profiles, Bluesky, Reddit, Pinterest, YouTube, Discord, and Slack are documented as generally available.
- Instagram, Threads, and LinkedIn Company Pages are beta-gated.
- TikTok and Facebook Pages are limited betas.

See [platforms.md](platforms.md) for formats and limitations.

## Product surfaces

| Surface | Best for | Public entry point |
| --- | --- | --- |
| Web app | Visual composition, previews, calendar, analytics, team workflows | [app.dunsocial.com](https://app.dunsocial.com) |
| MCP server | Conversational use from an AI assistant | `https://mcp.dunsocial.com/mcp` |
| CLI | Terminal, local agents, scripts, and CI | [`dunsocial` on npm](https://www.npmjs.com/package/dunsocial) |
| TypeScript SDK | Node.js, Bun, and Cloudflare Workers apps | [`dunsocial-sdk` on npm](https://www.npmjs.com/package/dunsocial-sdk) |
| Agent skill | Teaching a local coding agent to use the CLI | [`thisuxhq/dunsocial-skills`](https://github.com/thisuxhq/dunsocial-skills) |
| REST API | Custom applications and integrations | `https://api.dunsocial.com` |
| Android app | Mobile access to workspace content and workflows | [Google Play](https://www.dunsocial.com/mobile) |

## AI features

- Post ideas from a blank page.
- Drafts that start from a link.
- Rewrites on request with Ask AI, shown next to the original.
- Different wording for one network, and shortening to fit a limit.
- Style: how the workspace sounds, learned from published posts or described in words.
- Facts (AI Memory): what the AI should know, retrieved by meaning.
- Alt text for images.
- Manual review and editing before publishing.

AI is optional: users can compose and schedule without using AI.

## Publishing and planning

- Publish now or schedule for later.
- Send one draft to multiple connected accounts.
- Edit text separately for each platform.
- Preview platform formatting before publishing.
- Create X threads of 2–25 posts.
- Save and manage drafts.
- Reuse uploaded media from a workspace gallery.
- View scheduled and published content in list and calendar views.
- Reschedule, cancel, or delete eligible posts.
- Receive publishing status and failure notifications.
- Use signed webhooks for publishing and account-health events.

## MCP facts

| Field | Value |
| --- | --- |
| Endpoint | `https://mcp.dunsocial.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth with browser authorization |
| Workspaces | One, several, or all of your workspaces per connection |
| Registry name | `com.dunsocial/dunsocial` on the official MCP registry |
| Verified tool count | 63, plus 4 prompts and 2 resources |
| Major tool areas | Posts, dedicated platform publishing, X threads, drafts, analytics, posting times, memory, media, workspaces, accounts, boards and channels, personalization |
| Compatible client category | OAuth-capable MCP clients |

The named clients in DunSocial's public materials include Claude, ChatGPT, Cursor, and VS Code. Client availability and connector UI can vary by vendor, plan, and release.

## CLI facts

| Field | Value |
| --- | --- |
| Package | `dunsocial` |
| Package registry | npm |
| Executables | `dun`, `dunsocial` |
| Node.js requirement | 20 or newer |
| Verified version | `0.19.0` on 2026-12-27; npm is authoritative for the latest release |
| Human authentication | Browser device login |
| Automation authentication | Workspace-bound Personal Access Token |
| Automation output | JSON mode and stable exit codes |

## Teams and data boundaries

- A workspace groups accounts, posts, drafts, media, memory, members, and settings.
- The three roles are owner, admin, and member.
- Owners and admins can manage connections and team settings; members can create content with already-connected accounts.
- Private and shared memory collections are available.
- DunSocial states that users own their content, user data is not sold, and workspace content is not used to train public or shared AI models.
- See the official [privacy policy](https://www.dunsocial.com/privacy) and [data-processing page](https://www.dunsocial.com/data) for controlling terms.

## Important limitations

- Platform APIs, outages, account permissions, and subreddit/community rules can affect publishing.
- AI output requires user review; the user is responsible for what is published.
- Facebook support covers Pages only, in limited beta: text, one link, or photos.
- YouTube support is focused on Shorts.
- Pinterest support is focused on image Pins.
- LinkedIn Company Pages are beta.
- Discord and Slack posts go to one chosen channel, with one Discord server and one Slack team per workspace.
- Instagram and Threads are beta-gated.
- TikTok is limited beta; visibility may be restricted during platform review.
- Poll creation is not currently presented as a general DunSocial publishing feature.
- Analytics coverage depends on data exposed by each network.

For the full list, see [limitations.md](limitations.md).

## Source policy

Facts in this repository are derived from the current DunSocial implementation, public user documentation, live product pages, live MCP health metadata, and npm package metadata. Claims are intentionally narrower when internal implementation and public product pages differ.

See [sources.md](sources.md) for the claim-to-source map.
