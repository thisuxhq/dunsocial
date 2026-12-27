# DunSocial CLI command reference

Last verified: **2026-12-27**

Use `dun <command> --help` for the current installed version. This page summarizes version `0.19.0` as verified on 2026-12-27.

## Authentication

```bash
dun auth login
dun auth login --no-browser
dun auth login --token "$DUN_TOKEN"
dun auth logout
dun auth whoami
dun auth status
```

## Workspaces

```bash
dun workspace list
dun workspace use WORKSPACE_ID_OR_SLUG
dun workspace current
```

`workspaces` is accepted as an alias of `workspace`.

## Start a plan

```bash
dun subscribe --yearly
dun subscribe --monthly --wait --json
```

Returns a checkout link with the price and the free trial. It never charges by itself: someone has to pay on that page. `--wait` ends when the plan is on. Owners and admins only; an access token needs the `workspace:write` scope.

## Connected accounts

```bash
dun accounts list
dun accounts list --platform x
dun accounts list --json
```

Platform filters: `x`, `linkedin`, `linkedin-business`, `bluesky`, `threads`, `reddit`, `pinterest`, `instagram`, `youtube`, `tiktok`, `discord`, `slack`, `facebook`. Use returned account IDs for later commands.

## Reddit discovery

```bash
dun reddit flairs SUBREDDIT --json
dun reddit requirements SUBREDDIT --json
```

These commands help discover real flair IDs and current community requirements before publishing.

## Pinterest, Discord, and Slack discovery

```bash
dun pinterest boards --json
dun pinterest create-board --name "Landing pages" --json
dun discord channels --json
dun slack channels --json
```

Use the returned board or channel ID in `--meta`:

```bash
dun posts publish --accounts ACCOUNT_ID --text "v2 is out" --meta '{"slack":{"channelId":"CHANNEL_ID"}}' --wait --json
```

## Posts

### List and inspect

```bash
dun posts list
dun posts list --status scheduled --sort scheduled_asc --limit 20 --json
dun posts list --from 2026-12-08 --to 2026-12-15 --json
dun posts get POST_ID --json
dun posts x-cap --json
```

### Validate

```bash
dun posts validate \
  --text "Example" \
  --accounts ACCOUNT_ID \
  --media MEDIA_ID \
  --meta '{"reddit":{"subreddit":"example","kind":"image","title":"Title"}}' \
  --json
```

Validation checks length, platform, and media rules, plus live subreddit rules for Reddit, without enqueueing a publish.

### Schedule

```bash
dun posts schedule \
  --text "Scheduled post" \
  --accounts ACCOUNT_ID \
  --in 2h \
  --json
```

Use `--in` for relative time or `--at` for an ISO 8601 timestamp, not both.

### Publish

```bash
dun posts publish \
  --text "Publish now" \
  --accounts ACCOUNT_ID \
  --wait \
  --json
```

Without `--wait`, the returned state can be queued/scheduled. Do not report final success until a later published result is available.

### X threads

```bash
dun posts schedule-thread --account X_ACCOUNT_ID --file thread.json --in 2h --json
dun posts publish-thread --account X_ACCOUNT_ID --file thread.json --json
```

The file can contain an array of post objects or an object with a `tweets` array. Threads take 2 to 25 items.

### Instagram and TikTok

These build the platform options, so no `--meta` is needed:

```bash
dun instagram schedule --account ACCOUNT_ID --format reel --media MEDIA_ID --caption "Launch day" --in 2h --json
dun tiktok publish --account ACCOUNT_ID --media MEDIA_ID --privacy private --title "Behind the scenes" --wait --json
```

Instagram `--format` is `feed_image`, `carousel`, `reel`, or `story`. TikTok `--privacy` is `public`, `friends`, `followers`, or `private`.

### Manage an existing post

```bash
dun posts update POST_ID --text "Fixed a typo"
dun posts reschedule POST_ID --in 3h
dun posts cancel POST_ID
dun posts delete POST_ID --yes
```

`update` keeps the scheduled time. `reschedule` can also retry a failed post.

## Analytics

```bash
dun analytics --days 30 --json
```

Shows followers, totals, and top posts per account. Networks without analytics return a reason instead of numbers.

## Drafts

```bash
dun drafts list --json
dun drafts list --team --json
dun drafts get DRAFT_ID --json
dun drafts create --text "Idea for later" --name "Launch"
dun drafts update DRAFT_ID --text "Revised copy"
dun drafts delete DRAFT_ID --yes
```

Draft creation does not schedule or publish.

## Media

```bash
dun media upload ./photo.png --alt "Product screenshot" --json
dun media list --json
dun media get MEDIA_ID --json
dun media alt MEDIA_ID --text "Product screenshot, dark mode"
dun media delete MEDIA_ID --yes
```

Upload media first, then pass its asset ID with `--media` to a post command. Upload limits are 8 MB for images and 16 GB for video; networks can be stricter.

## Memory

```bash
dun memory collections list --json
dun memory collections create --name "Brand facts" --color blue
dun memory collections create --name "Private notes" --private
dun memory collections update COLLECTION_ID --name "Renamed"
dun memory collections delete COLLECTION_ID --yes
dun memory list --collection COLLECTION_ID --json
dun memory save --collection COLLECTION_ID --text "We launch on Fridays."
dun memory search --prompt "When do we launch?" --collections COLLECTION_ID --top-k 5 --json
dun memory delete MEMORY_ID --collection COLLECTION_ID --yes
```

## Personalization

```bash
dun personalization get --json
dun personalization set --description "Concise, direct, and factual." --json
dun personalization set --file ./voice.md --json
dun personalization set --clear --json
```

`voice` is an alias for `personalization`. Updating personalization requires an authorized owner/admin and the necessary token scope.

## Agent skills

```bash
dun skill list
dun skill path
dun skill install codex
dun skill install all
```

## Update

```bash
dun update
dun update --check
dun update --force
```

Aliases include `upgrade` and `self-update`.

## Global flags

| Flag | Purpose |
| --- | --- |
| `--json`, `-j` | Machine-readable output |
| `--workspace`, `-w` | Override the workspace |
| `--api-url` | Override the API base |
| `--token` | Override the bearer token for one command |
| `--debug` | Write HTTP diagnostics to stderr |
| `--quiet`, `-q` | Suppress human success output |
| `--yes`, `-y` | Skip destructive confirmation |
| `--no-update` | Skip auto-update this time |
| `--help`, `-h` | Show help |
| `--version`, `-v` | Show version |

## Exit codes

| Code | Meaning |
| ---: | --- |
| 0 | Success |
| 1 | Usage or unknown command |
| 2 | Authentication |
| 3 | Forbidden or missing scope |
| 4 | Validation |
| 5 | Not found |
| 6 | Rate limited |
| 7 | Network failure |
| 8 | Payment required: the workspace has no active plan |
