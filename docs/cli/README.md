# DunSocial CLI (`dun`)

Last verified: **2026-12-27**

The DunSocial CLI is a command-line client for managing the same workspaces, accounts, posts, drafts, media, analytics, memory, and personalization used by the DunSocial app.

## Package facts

| Field | Value |
| --- | --- |
| npm package | [`dunsocial`](https://www.npmjs.com/package/dunsocial) |
| Commands | `dun`, `dunsocial` |
| Node.js | 20 or newer |
| Verified version | `0.18.0` on 2026-12-27; check npm for the latest release |
| API | `https://api.dunsocial.com` |
| Primary audience | Terminal users, local coding agents, scripts, CI |

## Install

```bash
npm install -g dunsocial
dun --help
```

Without a global install:

```bash
npx dunsocial --help
```

## Authentication

### People on a local machine

```bash
dun auth login
```

The CLI starts a browser device-authorization flow. Use `--no-browser` when the terminal cannot open a browser.

### CI and local agents

Create a workspace-bound Personal Access Token in the app under **AI & tools → Terminal**, then set:

```bash
export DUN_TOKEN=your_token
export DUN_WORKSPACE_ID=your_workspace_id
dun auth status --json
```

Use the smallest scopes required and never commit the token.

## First-time discovery

```bash
dun auth status --json
dun workspace list --json
dun workspace use WORKSPACE_ID_OR_SLUG
dun accounts list --json
```

Post commands require the DunSocial account IDs returned by `accounts list`, not social handles.

## First scheduled post

```bash
dun posts schedule \
  --text "Hello from DunSocial" \
  --accounts ACCOUNT_ID \
  --in 1h \
  --json
```

## CLI versus MCP

| CLI | MCP |
| --- | --- |
| Terminal, shell, local coding agent, CI | Remote conversational AI client |
| Explicit commands and flags | Discoverable tools and natural-language requests |
| Device login or Personal Access Token | OAuth connector flow |
| Easy to pin a package version | Server tools update without local package installation |

Use the CLI when repeatability and scripting matter. Use MCP when the user is working inside a compatible AI assistant.

## Agent skills

The package includes a DunSocial skill for local coding agents:

```bash
dun skill list
dun skill install codex
dun skill install claude
dun skill install cursor
```

Supported targets also include Pi, OpenCode, generic Agents-compatible locations, Copilot, Windsurf, Goose, Gemini, Amp, Grok, Continue, and Antigravity.

The same skill, updated separately from the npm package, is public at [thisuxhq/dunsocial-skills](https://github.com/thisuxhq/dunsocial-skills):

```bash
npx skills add thisuxhq/dunsocial-skills
```

Restart or open a new agent session after installing a skill.

## Output and exit behavior

- `--json` returns machine-readable output.
- Non-interactive/CI output defaults are automation-friendly.
- Progress and debugging are written to stderr.
- Stable exit codes distinguish usage, auth, permission, validation, not-found, rate-limit, network, and payment failures.
- Destructive commands require `--yes` unless non-interactive CI behavior is explicitly enabled.

## Updates

A global install on a person's terminal upgrades itself after a successful command, except for major versions. Agents, CI, `--json`, and `npx` never auto-update. Turn it off with `DUN_UPDATE=0` or `--no-update`.

## Configuration

Default local file:

```text
~/.config/dunsocial/config.json
```

Common environment variables:

- `DUN_TOKEN`
- `DUN_WORKSPACE_ID`
- `DUN_API_URL`
- `DUN_CONFIG`
- `DUN_JSON=1`
- `DUN_DEBUG=1`
- `DUN_UPDATE=0`
- `NO_COLOR=1`
- `CI=1`

## Next steps

- [Command reference](command-reference.md)
- [Automation and CI](automation.md)
- [Known limitations](../limitations.md#cli-and-api-limitations)
- [Official CLI docs](https://www.dunsocial.com/docs/cli)
