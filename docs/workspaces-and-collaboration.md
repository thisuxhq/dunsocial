# Workspaces and collaboration

Last verified: **2026-12-27**

A workspace is the main DunSocial data and permission boundary. It groups the social accounts, posts, drafts, media, memory, members, timezone, and settings for a brand or team.

## Why use separate workspaces

Separate workspaces are useful for:

- Different companies or products.
- Agency clients.
- A personal identity and a company identity.
- Teams that should not share accounts or brand context.

An account can belong to more than one workspace, but the content and connected resources of one workspace are not automatically visible in another.

## Roles

| Action | Owner | Admin | Member |
| --- | ---: | ---: | ---: |
| Create and schedule content | Yes | Yes | Yes |
| Use already-connected accounts | Yes | Yes | Yes |
| Connect or disconnect social accounts | Yes | Yes | No |
| Invite or remove members | Yes | Yes | No |
| Manage billing | Yes | Yes | No |
| Change workspace settings | Yes | Yes | No |
| Change member roles | Yes | No | No |
| Transfer ownership | Yes | No | No |

Members manage their own content using accounts already connected to the workspace. Owners and admins have broader workspace administration rights.

## Shared content context

Workspace members can collaborate through common resources:

- Connected social accounts.
- Drafts and publishing calendar.
- Media gallery.
- Shared facts (AI Memory).
- The workspace style.
- Publishing history and status.

Facts marked “Only I can use it” and private memory collections stay private to their owner.

## Invitations and access changes

Owners and admins can invite people as admins or members, at no extra cost. The owner controls role changes. Members can be suspended or removed according to role rules.

When a person no longer needs access, remove or suspend them and review any external credentials or automations they controlled.

## Ownership transfer

The current owner can transfer ownership to an active workspace member. The new owner takes control of owner-only settings. Ownership should be transferred before the prior owner leaves a shared workspace.

## Agent and token boundaries

- An MCP connection covers the workspaces picked during consent: one, several, or all.
- CLI Personal Access Tokens are bound to one workspace.
- Each workspace has its own plan.
- API requests use workspace membership and scoped permissions.
- Revoking a connection or token stops future access without disconnecting the social accounts from every other interface.

## Agency pattern

A practical agency setup is one workspace per client. That keeps the client's social accounts, approved media, facts, writing style, members, and calendar separate from other clients.

Do not put several unrelated clients into one workspace merely to reduce setup. Shared memory and media are intentionally workspace-level resources.

## Related pages

- [Security and privacy](security-and-privacy.md)
- [Use cases](use-cases.md)
- [MCP authentication](mcp/setup.md)
- [CLI authentication](cli/README.md#authentication)
