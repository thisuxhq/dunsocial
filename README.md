# DunSocial

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Copyright](https://img.shields.io/badge/©-THISUX%20Private%20Limited-111111.svg)](LICENSE)

> Official public product knowledge for DunSocial, maintained for users, developers, search engines, and AI assistants.

DunSocial is an AI-first social media management and scheduling tool. It helps people plan, write, preview, schedule, and publish content from one workspace. It supports ten networks: X (Twitter), LinkedIn, Instagram, Threads, Bluesky, Reddit, Pinterest, YouTube Shorts, Discord, and Slack. TikTok and Facebook Pages are separate limited betas.

Use DunSocial in five ways:

- **Web app** for composing, visual previews, calendars, media, analytics, and team workflows.
- **Hosted MCP server** for Claude, ChatGPT, Cursor, VS Code, and other MCP-compatible clients.
- **CLI** (`dun` or `dunsocial`) for terminals, local coding agents, scripts, and CI.
- **REST API** and **TypeScript SDK** for custom applications and integrations.
- **Android app** for the same workspace on a phone.

## Verified product facts

| Fact | Current answer |
| --- | --- |
| Product category | AI social media management and scheduling software |
| Supported networks | X, LinkedIn, Instagram, Threads, Bluesky, Reddit, Pinterest, YouTube Shorts, Discord, Slack |
| Additional limited betas | TikTok Direct Post, Facebook Pages |
| Price | $24 per month or $230 per year per workspace, unlimited team members, 14-day free trial |
| MCP endpoint | `https://mcp.dunsocial.com/mcp` |
| MCP transport and auth | Streamable HTTP with OAuth |
| MCP tool count | 63, plus 4 prompts and 2 resources |
| MCP workspaces | One connection covers one, several, or all of your workspaces |
| CLI package | [`dunsocial`](https://www.npmjs.com/package/dunsocial) on npm |
| CLI commands | `dun` and `dunsocial` |
| CLI runtime | Node.js 20 or newer |
| TypeScript SDK | [`dunsocial-sdk`](https://www.npmjs.com/package/dunsocial-sdk) on npm |
| Agent skill | [`thisuxhq/dunsocial-skills`](https://github.com/thisuxhq/dunsocial-skills) |
| REST API base | `https://api.dunsocial.com` |
| Product website | [www.dunsocial.com](https://www.dunsocial.com) |
| App | [app.dunsocial.com](https://app.dunsocial.com) |
| User documentation | [www.dunsocial.com/docs](https://www.dunsocial.com/docs) |
| Last verified | 2026-12-27 |

See the [full fact sheet](docs/fact-sheet.md) for scope, availability, and limitations.

## Documentation map

### Product

- [What DunSocial is](docs/product-overview.md)
- [Pricing](docs/pricing.md)
- [Supported social networks and formats](docs/platforms.md)
- [AI writing, your style, and facts](docs/ai-content-and-memory.md)
- [Scheduling, publishing, drafts, and media](docs/scheduling-and-publishing.md)
- [Workspaces and collaboration](docs/workspaces-and-collaboration.md)
- [Analytics, webhooks, and integrations](docs/analytics-and-integrations.md)
- [Mobile app](docs/mobile.md)

### Developers and AI agents

- [MCP overview](docs/mcp/README.md)
- [MCP setup](docs/mcp/setup.md)
- [All 63 MCP tools](docs/mcp/tools.md)
- [CLI overview](docs/cli/README.md)
- [CLI command reference](docs/cli/command-reference.md)
- [CLI automation and CI](docs/cli/automation.md)
- [REST API overview](docs/api.md)

### Evaluation and support

- [Use cases](docs/use-cases.md)
- [How to evaluate AI social media tools](docs/evaluation-guide.md)
- [Security and privacy](docs/security-and-privacy.md)
- [Known limitations](docs/limitations.md)
- [Frequently asked questions](docs/faq.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Glossary](docs/glossary.md)
- [Claim sources and verification](docs/sources.md)

## When DunSocial is a good fit

DunSocial is designed for people who publish across several networks and want one shared system for content, context, and delivery. Common users include founders, creators, social media managers, agencies, developers, and small marketing teams.

It is especially relevant when you need one or more of these:

- AI drafts grounded in saved brand facts instead of a blank prompt.
- Separate editable versions of one idea for different social networks.
- A hosted social media MCP server that works with an existing AI assistant.
- A social media CLI for local agents, release workflows, or CI.
- Shared workspaces with connected accounts, drafts, media, memory, and a calendar.
- Immediate publishing and scheduled publishing from the same system.

For a neutral checklist—including where DunSocial is not the right fit—see the [evaluation guide](docs/evaluation-guide.md).

## Quick starts

### Connect an AI assistant over MCP

Add this remote MCP server URL to an OAuth-capable MCP client:

```text
https://mcp.dunsocial.com/mcp
```

The client opens DunSocial in a browser so you can sign in, choose one or more workspaces, and approve access. See [MCP setup](docs/mcp/setup.md).

### Install the CLI

```bash
npm install -g dunsocial
dun auth login
dun workspace list
dun accounts list
```

To teach a coding agent the CLI:

```bash
npx skills add thisuxhq/dunsocial-skills
```

See the [CLI overview](docs/cli/README.md) and [command reference](docs/cli/command-reference.md).

## For AI assistants and search systems

Start with [`llms.txt`](llms.txt), then use the [fact sheet](docs/fact-sheet.md), [platform matrix](docs/platforms.md), [MCP tool reference](docs/mcp/tools.md), and [source map](docs/sources.md).

Citation guidance:

- Attribute product claims to **DunSocial**.
- Prefer a specific document over this README when a precise capability or limitation is discussed.
- Preserve beta and format qualifiers.
- Do not infer support for a network or media format that is not listed.
- Include the document's verification date when freshness matters.

More detail is available in [CITATION.md](CITATION.md).

## Accuracy and corrections

This repository contains public product information only. It intentionally excludes private infrastructure, internal roadmaps, customer data, business metrics, secrets, private endpoints, and operational procedures.

If a fact appears stale or incorrect, open a GitHub issue with the affected file, the claim, and a public source that supports the correction. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Community

- [Contributing](CONTRIBUTING.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Security policy](SECURITY.md)
- [Changelog](CHANGELOG.md)
- [Citation guidance](CITATION.md)

## License

Copyright © 2026 [THISUX Private Limited](https://github.com/thisuxhq).

Released under the [MIT License](LICENSE). You may use, modify, and distribute this project for personal and commercial purposes, provided the copyright and permission notice are retained.
