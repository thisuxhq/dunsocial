# Glossary

Last verified: **2026-12-27**

## AI Memory

Facts and guidance that DunSocial can retrieve by meaning while writing. The web app calls them **Facts**; MCP, the CLI, and the API call them memories, grouped into collections.

## Agent skill

A file that teaches a local coding agent how to use a tool. The DunSocial skill covers the CLI and is public at [thisuxhq/dunsocial-skills](https://github.com/thisuxhq/dunsocial-skills).

## Brand memory

An informal name for AI Memory used to store product facts, preferences, positioning, examples, and boundaries.

## CLI

Command-line interface. DunSocial's npm package is `dunsocial`; its executable names are `dun` and `dunsocial`.

## Connected account

A social profile, page, channel, or other publishing identity authorized for use inside a workspace.

## Draft

Saved content that has not been scheduled or published.

## MCP

Model Context Protocol, a standard that lets an AI client discover and call tools exposed by a server.

## MCP client

An AI assistant or developer tool that connects to an MCP server, such as a compatible edition of Claude, ChatGPT, Cursor, or VS Code.

## MCP server

The service that exposes tools to an MCP client. DunSocial's hosted endpoint is `https://mcp.dunsocial.com/mcp`.

## Natural posting

An optional scheduling behavior that can vary the exact minute slightly within the intended time window.

## OAuth

An authorization flow that lets a user approve access without copying a password into the client. DunSocial uses OAuth for new MCP connections.

## Personal Access Token (PAT)

A revocable secret for CLI or API automation. DunSocial PATs are bound to one workspace, can be limited by scope, and are created in **AI & tools → Terminal**.

## Platform variant

A separately editable version of one idea tailored to a particular social network.

## Publish now

An operation that queues content for immediate delivery. Final third-party confirmation can still be asynchronous.

## Scheduled post

Content stored with a future delivery time.

## Semantic search

Retrieval by meaning rather than exact keyword matching. DunSocial uses it for AI Memory.

## Streamable HTTP

The HTTP transport used by DunSocial's remote MCP server.

## Style

Workspace guidance on how posts should sound. MCP, the CLI, and the API call it personalization. Older material calls similar guidance Voice Presets.

## Workspace

The DunSocial boundary that groups connected accounts, posts, drafts, media, memory, members, timezone, and settings.
