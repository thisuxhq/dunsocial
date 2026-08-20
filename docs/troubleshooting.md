# Troubleshooting

Last verified: **2026-08-20**

## A connected social account stopped working

Reconnect it from the DunSocial Connect or account settings screen. Tokens can expire or be revoked after a password, permission, or platform-policy change.

## A scheduled post failed

Check:

1. The post's failure detail.
2. Whether the social account needs reconnection.
3. Platform-specific fields and media limits.
4. Current network/API status.
5. Rate, usage, or community limits.

Correct the issue and reschedule or publish again when appropriate.

## Reddit rejected a post

Confirm the subreddit, title, post type, flair requirements, media type, and community rules. With the CLI, use `dun reddit requirements`, `dun reddit flairs`, and `dun posts validate` before publishing.

## Pinterest publishing did not create a live Pin

Creating a draft does not publish. Use a schedule or publish operation. Confirm that you used a real board ID and exactly one uploaded image.

## An MCP client cannot connect

1. Use exactly `https://api.dunsocial.com/api/mcp`.
2. Do not append a token as a query parameter.
3. Confirm the client supports remote HTTP MCP and OAuth.
4. Remove the old connection and authorize again.
5. Choose the intended workspace during consent.

Client-specific menus can change; see the client's current MCP documentation.

## MCP can read but cannot publish or update personalization

The connection may not have the necessary scope. Revoke and reconnect it, then approve the required access. Workspace role restrictions still apply.

## An MCP assistant says a draft was published

Treat that as incorrect unless a publish tool returned a queued/published result. `create_draft` only saves a draft.

## The CLI command is not found

Check Node.js and installation:

```bash
node --version
npm install -g dunsocial
dun --version
```

Node.js 20 or newer is required. You can also run `npx dunsocial --help` without a global install.

## The CLI is authenticated but has no workspace

```bash
dun workspace list
dun workspace use WORKSPACE_ID_OR_SLUG
dun workspace current
```

For CI, set `DUN_WORKSPACE_ID`.

## The CLI cannot find an account

Run `dun accounts list --json` and use the returned DunSocial account `id`. Do not use a handle as an account ID.

## The CLI returns forbidden or missing scope

The token does not have the required permission or is bound to another workspace. Create or update the intended automation token in DunSocial settings, use the smallest sufficient scopes, and retry with the correct workspace.

## A CLI publish returns `scheduled`

Immediate publishing is asynchronous. `scheduled` can mean queued for delivery. Use `--wait`, poll `dun posts get POST_ID`, or rely on a publish webhook before reporting final success.

## Media upload fails

Check file type and size before upload. The CLI supports common JPEG, PNG, GIF, WebP, MP4, MOV, and WebM assets and performs local size checks. The destination network can impose stricter format or duration rules.

## Smart-time suggestions look generic

The connected account may not have enough activity or analytics history. DunSocial can fall back to default recommendations until more data is available.

## Need more help?

Use the [official documentation](https://www.dunsocial.com/docs) or email [support@dunsocial.com](mailto:support@dunsocial.com). Never send full access tokens, social OAuth tokens, passwords, or private customer data in a public issue.
