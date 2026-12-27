# Security and privacy

Last verified: **2026-12-27**

This page summarizes public DunSocial security and data-handling statements. It does not replace the official [privacy policy](https://www.dunsocial.com/privacy), [data-processing page](https://www.dunsocial.com/data), or [terms](https://www.dunsocial.com/terms).

## Data ownership

DunSocial states that users own the content they create or upload, including posts, drafts, notes, voice inputs, memory, and media. DunSocial receives the limited rights required to store, process, and deliver that content as part of the service.

## AI data use

DunSocial's public policies state that:

- Workspace content is not used to train public or shared AI models.
- Relevant prompts, content, memory, voice input, or research context may be sent to an AI provider when needed to perform a requested feature.
- AI output requires review and the user remains responsible for published content.

## Data collection boundaries

The service processes information needed for accounts, connected social profiles, content, publishing, media, workspaces, product operation, support, and billing. The privacy policy states that DunSocial does not sell user data, run ads or advertising tracking, or access private social messages.

## Encryption and transport

DunSocial states that data is encrypted in transit and at rest. Connected social account tokens are encrypted before storage and are used for authorized publishing and account operations.

This public repository intentionally does not describe key material, private infrastructure, or production security procedures.

## Workspace isolation and roles

Workspace membership and roles restrict access to content and settings:

- Owners have full workspace control.
- Admins manage connections, members, and settings.
- Members create content with already-connected accounts.
- Private memory collections are visible only to their owner.

MCP connections are limited to the workspaces the user picked. CLI tokens are bound to one workspace.

## MCP security

DunSocial's hosted MCP server uses OAuth. The user signs in through the browser, picks one or more workspaces, and approves access. Role and plan are checked for each workspace on every request. Connections can be removed in **AI & tools**, which ends access to every workspace they cover.

MCP tool metadata marks publishing and deletion operations so compatible clients can present user-interaction or confirmation controls. Client behavior depends on the MCP host.

Do not put bearer tokens in an MCP URL or commit them to configuration.

## CLI and API token security

For automation:

- Create a workspace-bound Personal Access Token.
- Grant only the scopes the automation needs.
- Store it in a secret manager or CI secret.
- Use `DUN_TOKEN` rather than embedding it in a script.
- Revoke it if it is exposed.
- Avoid printing full tokens in logs.

The CLI attempts to store local configuration with restricted file permissions.

## Webhook verification

Webhook consumers should validate `X-DunSocial-Signature` against the raw body and endpoint secret before trusting an event. Store webhook secrets like passwords and rotate them if exposed.

## Account and content control

The public policies describe user controls to:

- Access and edit data.
- Delete posts, drafts, memory, and media where available.
- Revoke connected tools and social accounts.
- Export data.
- Delete an account.

Retention details and legally required exceptions are documented on the official data-processing page.

## No certification claims

This repository does not claim SOC 2, ISO 27001, HIPAA, PCI DSS, GDPR certification, or any other certification. Applicable practices and legal rights should be evaluated from current official policies and a direct security review where required.

## Reporting a vulnerability

Do not publish secrets or vulnerability details in a public issue. Follow [SECURITY.md](../SECURITY.md).
