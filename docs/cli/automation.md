# Automating social posts with the DunSocial CLI

Last verified: **2026-12-27**

The CLI supports non-interactive use from shell scripts, local coding agents, GitHub Actions, and other CI systems.

## Authentication for automation

Create a workspace-bound Personal Access Token in the app under **AI & tools → Terminal**. Grant only the scopes the job needs.

Set secrets in the environment:

```bash
export DUN_TOKEN=your_token
export DUN_WORKSPACE_ID=your_workspace_id
```

Do not save the token in a repository, workflow file, command transcript, or issue.

## Pin the CLI version

Version pinning makes workflow changes intentional:

```bash
npx --yes dunsocial@0.19.0 --version
```

Check [npm](https://www.npmjs.com/package/dunsocial) before updating the pin.

## GitHub Actions example

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: '22'

- name: Schedule release announcement
  env:
    DUN_TOKEN: ${{ secrets.DUN_TOKEN }}
    DUN_WORKSPACE_ID: ${{ secrets.DUN_WORKSPACE_ID }}
    DUN_ACCOUNT_ID: ${{ secrets.DUN_ACCOUNT_ID }}
  run: |
    npx --yes dunsocial@0.19.0 posts schedule \
      --text "Shipped ${{ github.event.release.tag_name }}" \
      --accounts "$DUN_ACCOUNT_ID" \
      --in 5m \
      --json
```

Keep social account IDs in secrets or protected configuration if revealing the ID is undesirable.

## JSON output

Success uses an envelope like:

```json
{
  "ok": true,
  "data": {}
}
```

Failure uses an envelope like:

```json
{
  "ok": false,
  "error": {
    "code": "validation",
    "message": "Missing --text",
    "details": null
  }
}
```

Parse stdout. Progress and debug information goes to stderr.

## Safe automation sequence

1. Check `dun auth status --json`.
2. Confirm the intended workspace.
3. List connected accounts and use real IDs.
4. Upload required media.
5. Run `dun posts validate` on the text, accounts, media, and metadata.
6. Create a draft if human review is required.
7. Schedule or publish only after approval.
8. Treat queued and published states separately.
9. Use webhooks or polling for the final outcome.

## Release-note workflow for a local agent

A coding agent can read a changelog, draft platform-specific copy, and call `dun` after the user approves it. Install the bundled skill:

```bash
dun skill install codex
# or
dun skill install claude
```

The agent should never invent workspace or account IDs and should prefer `--json`.

## Waiting for publish outcome

Immediate publishing can enqueue work asynchronously. Use `--wait` or poll the post:

```bash
dun posts publish \
  --text "Release is live" \
  --accounts "$DUN_ACCOUNT_ID" \
  --wait \
  --json
```

If a timeout occurs, query the returned post ID instead of blindly publishing a duplicate.

## Secret hygiene

- Use separate tokens for separate jobs.
- Set expiration where appropriate.
- Keep scopes minimal.
- Revoke tokens when a workflow is retired.
- Mask environment variables in CI logs.
- Never use `--debug` if the surrounding system could log secrets unsafely.
- Do not paste complete JSON configuration from a real account into a public bug report.

## Common automation failures

| Failure | Likely cause |
| --- | --- |
| Exit 2 | Invalid or expired token |
| Exit 3 | Missing scope, wrong workspace, or insufficient role |
| Exit 4 | Missing field, bad time, invalid media, or platform metadata |
| Exit 5 | Stale workspace/account/post/media ID |
| Exit 6 | DunSocial or network rate/usage limit |
| Exit 7 | Network or DNS failure |
| Exit 8 | The workspace has no active plan; run `dun subscribe --yearly` (or `--monthly`) for a checkout link, or open the `billingUrl` in the error |

See [troubleshooting](../troubleshooting.md) for recovery steps.
