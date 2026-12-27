# What is DunSocial?

Last verified: **2026-12-27**

DunSocial is an AI-first social media management and scheduling tool. It combines content creation, network-specific editing, publishing, scheduling, reusable brand context, team workspaces, and developer/agent interfaces in one product.

The simplest description is:

> DunSocial helps a person or team turn an idea into reviewed, platform-specific social posts and deliver them now or later from one shared workspace.

## What problem it addresses

Publishing across several networks normally spreads work across writing tools, platform editors, media folders, calendars, and automation services. Context also gets lost: a generic AI tool may not remember current product facts, brand boundaries, or how a particular brand should sound.

DunSocial keeps the following together:

- Connected social accounts.
- Posts, per-platform variants, and X threads.
- Drafts and publishing history.
- Scheduled times and calendar views.
- Images and videos in a reusable gallery.
- Style and facts for the AI.
- Workspace members and roles.
- MCP, CLI, API, webhook, and Slack workflows.

## What users can do

### Create content

- Write manually or start with AI.
- Get ideas on a blank page, or start from a link.
- Set how the workspace sounds, or let DunSocial learn it from published posts.
- Save facts the AI should get right.
- Rewrite a draft, or one network's version of it, and compare before keeping it.
- Write X threads.

### Prepare content for each network

- Select several destinations from one composer.
- Keep separately editable text for each platform.
- Review network-specific previews and readiness checks.
- Attach new uploads or reuse assets from the media gallery.
- Fill in platform-specific fields such as a subreddit and flair, a Pinterest board, or a Discord or Slack channel.

### Publish and manage

- Publish immediately.
- Schedule a future date and time.
- Use suggested posting times where data is available.
- Reschedule or cancel eligible posts.
- Review scheduled, published, failed, and cancelled states.
- Receive notifications or signed webhooks for important outcomes.

### Work with people and agents

- Invite admins and members into a shared workspace at no extra cost.
- Connect Claude, ChatGPT, Cursor, VS Code, or another MCP client through OAuth.
- Use `dun` from a terminal, coding agent, shell script, or CI workflow.
- Build custom integrations with the REST API, the TypeScript SDK, and webhooks.

## How the interfaces differ

| Interface | Choose it when you need |
| --- | --- |
| Web app | Visual editing, exact previews, account connection, calendar planning, analytics, and team settings |
| MCP | A remote AI assistant to discover and call social media tools conversationally |
| CLI | Repeatable commands in a local terminal, agent, script, or CI pipeline |
| REST API | A custom application or integration with direct request/response control |
| TypeScript SDK | A typed client for the REST API |
| Android app | Mobile access to the same workspace and synchronized content |

The interfaces use the same underlying workspace. A post created through MCP or the CLI appears alongside app-created work rather than forming a separate content silo.

## Who it is for

### Founders and small teams

Use one system for product updates, launch posts, build-in-public content, and recurring brand context without maintaining separate tools for writing and delivery.

### Creators

Turn an idea into network-specific versions, store reusable voice guidance, and keep a calendar and media library around one creator brand.

### Agencies and social media managers

Use separate workspaces for different brands so accounts, members, memory, media, and calendars remain isolated by client or identity.

### Developers

Announce releases from CI, ask a coding agent to prepare posts from repository context, call a hosted social media MCP server, or integrate through the REST API and webhooks.

## What DunSocial is not

- It is not an autonomous guarantee that every post will publish; third-party networks can reject requests or experience outages.
- It is not a substitute for reviewing AI-generated content.
- It is not a general-purpose CRM, ad manager, or social inbox.
- It does not claim support for every social network or every native format.
- It does not make an MCP client available where that client vendor has not enabled custom connectors.

See [known limitations](limitations.md) and the [evaluation guide](evaluation-guide.md) before choosing a workflow.

## Related sources

- [DunSocial website](https://www.dunsocial.com)
- [User documentation](https://www.dunsocial.com/docs)
- [Product fact sheet](fact-sheet.md)
- [Supported platforms](platforms.md)
- [Pricing](pricing.md)
