# AI writing, Voice Presets, and AI Memory

Last verified: **2026-08-20**

DunSocial's AI features are designed to help with social content while keeping a person in control of what is published. AI is optional: the composer, previews, drafts, and scheduling can be used without it.

## AI-assisted content creation

Users can start with a topic, rough thought, spoken note, URL, or research question and turn it into editable social content. Supported workflows include:

- Generating a first draft.
- Generating different versions for different networks.
- Creating X threads.
- Rewriting for a chosen tone or style.
- Turning voice input into a draft.
- Using a URL as context.
- Using live research where available.
- Generating daily starting ideas from saved context.

Generated text remains editable. DunSocial's terms state that users are responsible for reviewing and publishing AI output.

## Voice Presets

A Voice Preset defines how content should sound. A preset can capture tone, style, structure, personality, phrasing preferences, and other writing rules.

Examples of separate presets in one workspace might include:

- A concise product-update voice.
- A personal founder voice.
- A formal company-announcement voice.
- A community-oriented voice.

Voice Presets answer **how should this be written?**

## AI Memory

AI Memory stores facts and guidance that should remain available across writing sessions. Useful memories include:

- Product facts and current positioning.
- Audience definitions.
- Words or claims to use or avoid.
- Examples of preferred writing.
- Brand boundaries and corrected facts.
- Recurring campaign context.

Memory answers **what should the writer know?**

## Semantic retrieval

Memories are grouped into collections. When a user chooses relevant collections, DunSocial can search for notes related to the prompt even when the prompt does not use the exact same words. This is semantic retrieval.

That design helps avoid putting an entire brand handbook into every prompt. The system can retrieve a smaller set of relevant facts for the current draft.

## Private and shared collections

- **Shared collections** are available to the workspace and help teammates write from the same facts.
- **Private collections** are visible only to the user who owns them.

Use shared collections for stable brand information. Use private collections for personal notes or context that should not be shared with the team.

## Voice versus memory

| Concept | Stores | Example |
| --- | --- | --- |
| Voice Preset | How to write | “Use short sentences, be direct, avoid hype.” |
| AI Memory | What to know | “The product supports eight primary social networks.” |

A single memory collection can be used with several Voice Presets, and one Voice Preset can be used with different collections.

## Daily Ideas

Daily Ideas provides starting points when a user does not know what to publish. The product can use saved expertise and brand context to make those suggestions more specific than a generic prompt list.

## Voice-to-post

Voice-to-post transcribes a recording and turns the transcript into an editable draft. The user can then apply voice and memory context, create platform-specific versions, review them, and schedule or publish.

## URL analysis and live research

Where enabled, a user can provide a URL or ask the AI to research current information while drafting. Retrieved information should still be checked before publishing, especially for time-sensitive claims.

## Using AI Memory from agents

The hosted MCP server and CLI expose memory operations so an authorized assistant or local agent can:

- List collections.
- Save one or several memories.
- Search selected collections semantically.
- Update or delete memories.

An agent should list collections before using collection IDs and should not assume that every workspace member can read a private collection.

## Privacy and control

DunSocial's public privacy material states that:

- Workspace content is not used to train public or shared AI models.
- Relevant data may be sent to AI providers only to perform the requested AI feature.
- Memory can be edited or deleted.
- Workspace and role boundaries control shared access.

The official [privacy policy](https://www.dunsocial.com/privacy) and [data-processing page](https://www.dunsocial.com/data) are controlling sources.

## Good practices

- Keep each memory focused on one fact.
- Date facts that change frequently.
- Save corrections when an AI draft gets something wrong.
- Separate brand facts from voice guidance.
- Use private collections for personal context.
- Review retrieved facts and generated text before publishing.
- Remove outdated memories instead of leaving contradictory guidance.

## Related pages

- [Product overview](product-overview.md)
- [Security and privacy](security-and-privacy.md)
- [MCP tools](mcp/tools.md)
- [CLI memory commands](cli/command-reference.md#memory)
