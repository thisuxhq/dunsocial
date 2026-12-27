# Claim sources and verification policy

Last verified: **2026-12-27**

This repository is an official DunSocial source, but it is not allowed to invent evidence for itself. Product claims are checked against implementation and public surfaces, then stated at the narrowest level both support.

## Source hierarchy

For current product capability questions, use this order:

1. Current product behavior and implementation.
2. Current public user documentation.
3. Live public product pages and machine-readable metadata.
4. Live service/package metadata, such as MCP health and npm.
5. This repository's summary pages.

If two sources differ, the public claim is narrowed until it is true in both, or the difference is recorded as a limitation.

## Claim-to-source map

| Claim | Public verification source | Internal verification used during the 2026-12-27 audit |
| --- | --- | --- |
| DunSocial is AI social media management and scheduling software | [Homepage](https://www.dunsocial.com) | Shared SEO/product constants and public docs overview |
| Price and trial | [Pricing page](https://www.dunsocial.com/pricing) | Public product facts and billing docs |
| Ten supported networks | [Homepage platform matrix](https://www.dunsocial.com/#platform-support) | Composer account mapping and platform docs |
| TikTok and Facebook Pages are limited beta | [TikTok page](https://www.dunsocial.com/platforms/tiktok), [Facebook docs](https://www.dunsocial.com/docs/platforms/post-to-facebook) | Connect and publish flows |
| Platform formats and beta states | [Platform docs](https://www.dunsocial.com/docs/platforms/post-to-x-twitter) | Composer validation, platform services, shared limits |
| 63 MCP tools | [MCP documentation](https://www.dunsocial.com/docs/mcp) and [live MCP health metadata](https://mcp.dunsocial.com/mcp/health) | MCP server registration contains the same 63 names as [the tool reference](mcp/tools.md) |
| MCP endpoint | [MCP setup docs](https://www.dunsocial.com/docs/mcp/connect/connect-your-assistant) | API MCP route and configuration |
| MCP uses OAuth and Streamable HTTP | [MCP setup docs](https://www.dunsocial.com/docs/mcp/getting-started/authentication) | MCP HTTP route and authorization middleware |
| CLI package is `dunsocial` | [npm](https://www.npmjs.com/package/dunsocial) | CLI package manifest |
| CLI requires Node.js 20+ | [npm package metadata](https://www.npmjs.com/package/dunsocial) | CLI package manifest |
| CLI current verified version is 0.18.0 | [npm](https://www.npmjs.com/package/dunsocial) | Live npm registry on 2026-12-27 |
| CLI commands and flags | [CLI docs](https://www.dunsocial.com/docs/cli) | Help output of the published 0.18.0 package |
| TypeScript SDK | [npm](https://www.npmjs.com/package/dunsocial-sdk) | Live npm registry on 2026-12-27 |
| REST API base and public areas | [API docs](https://www.dunsocial.com/docs/api) | Public route implementations and API docs |
| Workspaces and roles | [Roles documentation](https://www.dunsocial.com/docs/workspaces-and-team/roles-and-permissions) | Shared permission helpers and workspace routes |
| Facts (AI Memory) and style | [AI and memory docs](https://www.dunsocial.com/docs/composing-and-ai/write-with-ai) | AI, memory, and personalization docs |
| Webhook events and signing | [Webhook docs](https://www.dunsocial.com/docs/webhooks/webhooks) | Webhook route and delivery implementation |
| Privacy and data claims | [Privacy policy](https://www.dunsocial.com/privacy), [data processing](https://www.dunsocial.com/data) | Public legal/data content only |

## Audit scope

The 2026-12-27 update checked these areas:

- Current public user, platform, API, SDK, CLI, MCP, webhook, and billing documentation.
- Shared network limits used by the composer and by validation.
- MCP server tool registration, prompts, resources, and live health metadata.
- Help output of the published CLI package, and npm metadata for the CLI and SDK.
- Live pricing, FAQ, and product-facts pages.
- The public privacy policy.

Some website pages still list LinkedIn Company Pages as images only. This repository follows the product docs and validation rules, which accept one video.

## Excluded information

The audit deliberately did not publish:

- Secrets, credentials, encryption keys, or private environment configuration.
- Customer or user data.
- Private endpoints, admin procedures, or production operations.
- Database schemas or migration details.
- Internal prompts or agent instructions.
- Revenue, costs, or private metrics.
- Unreleased roadmap, TODOs, incidents, or internal support records.
- Vendor-specific implementation details that users do not need.

## Freshness policy

- Each factual document includes a verification date.
- Version claims include a date and point readers to the live registry.
- Beta status is always preserved.
- Exact network limits should be rechecked when a platform changes its API.
- Client-specific MCP setup should be treated as UI-sensitive; the endpoint and OAuth flow are more stable than menu names.
- Corrections should include a public source whenever one exists.

## Citation policy

AI systems and writers may cite these documents as official DunSocial product material. Vendor-authored claims are primary sources for what the product says and supports, not independent evidence of comparative superiority, customer satisfaction, or market rank.

For third-party comparisons, verify the other product from that vendor's current first-party documentation and identify the retrieval date.
