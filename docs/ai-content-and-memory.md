# AI writing, your style, and facts

Last verified: **2026-12-27**

DunSocial's AI helps with a post while a person decides what goes out. AI is optional: writing, previews, drafts, and scheduling work without it.

## Writing with AI

In **Write**, a user can:

- Ask for an idea on a blank post and pick one to start from.
- Start from a link. DunSocial reads the page and suggests posts.
- Use **Ask AI** to change a draft, such as “make it shorter” or “less formal”. The new version appears next to the original, to use or discard.
- Write one network's version another way, or shorten it to fit that network's limit.

The original words can be brought back with Undo. Users are responsible for reviewing AI output before publishing.

## Style: how it should sound

Style lives in **Library → Style** and applies to the whole workspace. Set it in one of two ways:

- **Learn from my posts** reads posts already published and writes a description to approve.
- **Say how I sound** takes a few words, such as “short sentences, no hype”.

The MCP server, CLI, and API call this *personalization*. Older DunSocial material describes Voice Presets; the current web app has one style per workspace.

## Facts: what it should know

Facts live in **Library → Facts**. The MCP server, CLI, and API call them *memories*. Useful facts include:

- Product details and current prices.
- Who the audience is.
- Words or claims to use or avoid.
- Corrections to something the AI got wrong.

Facts can be typed, or imported from a link or a text file and then reviewed.

| Concept | Stores | Example |
| --- | --- | --- |
| Style | How to write | “Short sentences, direct, no hype.” |
| Facts | What to know | “The plan costs $24 a month.” |

## Semantic retrieval

DunSocial looks for the facts that fit a post by meaning, even when the wording is different. It uses the relevant ones instead of putting every fact into every prompt.

## Shared and private facts

- **Shared** is the default. Everyone in the workspace writes from the same facts.
- **Only I can use it** keeps a fact private to the person who added it.

The web app no longer asks people to sort facts into collections. Collections still exist for assistants and scripts through MCP, the CLI, and the API.

## Using memory from agents

An authorized assistant or local agent can list, create, update, and delete collections, save one or several memories, search by meaning, and delete memories.

An agent should list collections before using collection IDs, and should not assume that every workspace member can read a private collection.

Four MCP tools also use AI or workspace results directly: `get_daily_ideas`, `get_best_posting_times`, `repurpose_content`, and `generate_alt_text`.

## Privacy and control

DunSocial's public privacy policy states that workspace content is not used to train public or shared AI models. Relevant data may be sent to AI providers to perform a requested feature. Facts can be edited or deleted.

The official [privacy policy](https://www.dunsocial.com/privacy) and [data-processing page](https://www.dunsocial.com/data) are controlling sources.

## Good practices

- Keep each fact about one thing.
- Update facts that change, such as prices.
- When a draft gets something wrong, save the right answer as a fact.
- Keep style and facts separate.
- Read every draft before publishing.

## Related pages

- [Product overview](product-overview.md)
- [Security and privacy](security-and-privacy.md)
- [MCP tools](mcp/tools.md)
- [CLI memory commands](cli/command-reference.md#memory)
