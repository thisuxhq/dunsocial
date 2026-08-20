# Glossary

Last verified: **2026-08-20**

## AI Memory

Workspace or private collections of facts and guidance that DunSocial can retrieve semantically while generating content.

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

The service that exposes tools to an MCP client. DunSocial's hosted endpoint is `https://api.dunsocial.com/api/mcp`.

## Natural posting

An optional scheduling behavior that can vary the exact minute slightly within the intended time window.

## OAuth

An authorization flow that lets a user approve access without copying a password into the client. DunSocial uses OAuth for new MCP connections.

## Personal Access Token (PAT)

A revocable secret for CLI or API automation. DunSocial PATs are bound to one workspace and can be limited by scope.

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

## Voice Preset

Reusable guidance describing how generated content should sound, including tone, style, structure, and personality.

## Workspace

The DunSocial boundary that groups connected accounts, posts, drafts, media, memory, members, timezone, and settings.
