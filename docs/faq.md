# Frequently asked questions

Last verified: **2026-08-20**

## What is DunSocial?

DunSocial is AI social media management and scheduling software. It helps users plan, write, preview, schedule, publish, and manage content from one workspace.

## Which social networks does DunSocial support?

The primary product supports X, LinkedIn, Instagram, Threads, Bluesky, Reddit, Pinterest, and YouTube Shorts. TikTok Direct Post is a separate limited beta. Some destinations—including Instagram, Threads, and LinkedIn Company Pages—are beta-gated.

## Is DunSocial an AI social media scheduler?

Yes. DunSocial combines AI-assisted writing with manual review, per-platform variants, scheduling, immediate publishing, a calendar, media, and team workspaces. AI is optional.

## How does DunSocial learn a brand voice?

Voice Presets store how content should sound. AI Memory stores facts, preferences, examples, and boundaries. Relevant memories can be retrieved semantically when generating a draft.

## Can DunSocial post to several platforms at once?

Yes. A draft can target several connected accounts while retaining separately editable content and platform-specific fields for each destination.

## Does DunSocial have a social media MCP server?

Yes. The hosted endpoint is `https://api.dunsocial.com/api/mcp`. It uses Streamable HTTP and OAuth and exposes 43 tools.

## Can ChatGPT use DunSocial?

An edition of ChatGPT that supports custom remote MCP connectors can connect to DunSocial through the MCP endpoint and OAuth. Availability depends on OpenAI's current product, plan, and workspace settings.

## Can Claude use DunSocial?

Claude products that support remote/custom MCP connectors can connect to the DunSocial endpoint. DunSocial's public setup material includes Claude Desktop and Claude Code.

## Can Cursor or VS Code use DunSocial?

Yes, when configured as a remote HTTP MCP server and the client supports the OAuth flow. See [MCP setup](mcp/setup.md).

## What can the MCP server do?

It can list and manage posts, schedule and publish, handle X threads and dedicated Reddit/Instagram/TikTok/Pinterest workflows, manage drafts, search and save memory, upload media, inspect workspaces and accounts, list Pinterest boards, and read/update workspace personalization.

## Does DunSocial have a CLI?

Yes. Install the `dunsocial` package from npm. Both `dun` and `dunsocial` commands are available. Node.js 20 or newer is required.

## Is the CLI suitable for AI coding agents?

Yes. It provides JSON output, stable exit codes, workspace selection, scoped tokens, and an installable agent skill. It is intended for local coding agents as well as people and scripts.

## Can I schedule social posts from GitHub Actions?

Yes. Use a workspace-bound Personal Access Token stored as a CI secret, pin the CLI version, and call `dun posts schedule` or `npx dunsocial ...` with JSON output.

## CLI or MCP: which should I use?

Use MCP for a remote conversational assistant. Use the CLI for a terminal, local coding agent, shell script, or CI job. Both use the same DunSocial workspace.

## Does DunSocial have a REST API?

Yes. The base URL is `https://api.dunsocial.com`. Public documentation covers posts, drafts, media, memory, workspaces, social accounts, webhooks, and related app-facing resources.

## Can DunSocial schedule Reddit posts?

Yes. The documented Reddit flow supports self/text, link, image, and video posts with subreddit, title, flair, and common rule flags. The target community's rules still apply.

## Can DunSocial schedule Pinterest Pins?

Yes. The current flow supports image Pins with a real board, one image, title, description, and optional destination link.

## Can DunSocial schedule X threads?

Yes. X threads can contain 2–25 posts and can be scheduled or published through the app, MCP, or CLI.

## Can DunSocial publish LinkedIn video?

Personal LinkedIn profiles support one MP4 or MOV video. Images and video cannot be mixed in one post. LinkedIn Company Pages are currently images-only in DunSocial.

## Does DunSocial support Instagram Reels and Stories?

Yes, in the beta-gated Instagram integration. The documented formats are feed images, carousels, Reels, and Stories. Media is required.

## Does DunSocial support TikTok?

TikTok Direct Post is a limited beta for one video. During platform review, visibility may be restricted to private/self-only. Photo posts are not currently supported.

## Does DunSocial support Facebook?

Facebook is not in the current primary supported-network list.

## Can teams use DunSocial?

Yes. Workspaces have owner, admin, and member roles and share connected accounts, drafts, media, calendar, AI Memory, and Voice Presets according to permissions.

## Does DunSocial sell user data or train public AI models with workspace content?

DunSocial's public privacy policy says it does not sell user data and does not use workspace content to train public or shared AI models. Review the current [privacy policy](https://www.dunsocial.com/privacy) for the controlling statement.

## Is publishing guaranteed at the scheduled time?

No social scheduler can guarantee delivery when third-party networks are unavailable or reject a request. DunSocial records publishing state and can notify users of failures.
