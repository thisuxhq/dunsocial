# DunSocial use cases

Last verified: **2026-08-20**

These examples describe workflows the current product supports. They are not claims of guaranteed reach, engagement, or business outcomes.

## AI social media scheduling

1. Save current product facts in a shared AI Memory collection.
2. Choose a Voice Preset.
3. Generate a draft from a topic, spoken note, URL, or research prompt.
4. Create separate versions for selected networks.
5. Review platform previews and required fields.
6. Schedule the approved versions.

Search intent: AI social media scheduler, AI content scheduler, AI that writes and schedules social posts.

## Social media management from ChatGPT or Claude

1. Add the DunSocial MCP endpoint to an OAuth-capable client.
2. Authorize one workspace.
3. Ask the assistant to list connected accounts and relevant memory.
4. Create a draft or schedule content.
5. Confirm publishing actions when the client prompts.

Search intent: ChatGPT social media posting, Claude social media MCP, AI assistant social media management.

## Release announcements from a coding agent

1. Install the `dunsocial` CLI and its agent skill.
2. Let the local agent read a changelog or release notes.
3. Generate reviewed copy for the intended accounts.
4. Use `dun posts validate` where platform-specific metadata is involved.
5. Schedule or publish with JSON output.

Search intent: social media CLI, coding agent social posting, announce GitHub release on social media.

## CI release automation

1. Create a workspace-bound Personal Access Token with the smallest required scopes.
2. Store it and the workspace ID as CI secrets.
3. Run a pinned `dunsocial` package version in the workflow.
4. Schedule an announcement and parse JSON output.
5. Treat queued and published states differently.

Search intent: schedule social posts from GitHub Actions, social media CI automation, npm social media CLI.

## Founder content workflow

Use a founder Voice Preset with product facts in AI Memory. Record a rough thought, turn it into a draft, adapt it for LinkedIn and X, and schedule the final versions from the same calendar.

Search intent: founder social media tool, build in public scheduler, AI founder content writer.

## Agency client separation

Create one workspace per client. Keep each client's accounts, members, memory, media, Voice Presets, and calendar inside that workspace. Authorize MCP or CLI automation separately for each client.

Search intent: social media scheduler for agencies, multi-brand content workflow, client social media workspaces.

## Reddit publishing workflow

List the connected Reddit account, check the target community, choose the correct post type and flair, validate media and metadata, then schedule or publish. Community rules still apply.

Search intent: Reddit scheduler, Reddit post automation, Reddit MCP server.

## Pinterest Pin workflow

List Pinterest boards, upload one image, select a real board ID, add title/description/link fields, then call the schedule or publish operation. Do not substitute draft creation for publishing.

Search intent: Pinterest MCP, Pinterest image Pin scheduler, Pinterest automation.

## Shared team calendar

Invite teammates to one workspace, share approved media and brand memory, create drafts, and coordinate delivery through the list/calendar views. Use roles to separate creation from workspace administration.

Search intent: collaborative social media calendar, social media workspace for teams.

## Webhook-driven follow-up

Subscribe an HTTPS endpoint to publish and failure events. Verify each signature, update an internal workflow, and notify the team when a social account needs reconnection.

Search intent: social media publishing webhooks, post status API, social automation integration.
