# Supported social networks and publishing formats

Last verified: **2026-12-27**

DunSocial supports ten networks: X, LinkedIn, Instagram, Threads, Bluesky, Reddit, Pinterest, YouTube Shorts, Discord, and Slack. TikTok Direct Post and Facebook Pages are additional limited betas.

“Supported” does not mean every native feature of every network is available. The table below records the formats DunSocial publicly documents.

## Capability matrix

| Network | Availability | Text | Images | Video | Notable formats and limits |
| --- | --- | ---: | ---: | ---: | --- |
| X (Twitter) | Generally available | Yes | Yes | Yes | Single posts; X threads of 2–25 posts; 280 characters, or 25,000 with X Premium; up to 4 images or one video |
| LinkedIn personal profile | Generally available | Yes | Yes | Yes | 3,000 characters; up to 20 images or one MP4/MOV video, never mixed |
| LinkedIn Company Page | Beta | Yes | Yes | Yes | 3,000 characters; up to 20 images or one MP4/MOV video, never mixed |
| Instagram | Beta | Caption | Yes | Yes | Feed images, carousels, Reels, and Stories; media is required; captions up to 2,200 characters |
| Threads | Beta | Yes | Yes | Yes | 500 characters; up to 10 images or one video |
| Bluesky | Generally available | Yes | Yes | No | 300 characters; up to 4 images |
| Reddit | Generally available | Yes | Yes | Yes | Self, link, image, and video posts; subreddit, title (300 characters), flair, NSFW, and spoiler fields; one file on image and video posts |
| Pinterest | Generally available | Title/description | Yes | No | One-image Pins with board, title, description, and optional destination link |
| YouTube | Generally available | Title/description | No | Yes | YouTube Shorts only: vertical or square, 3 minutes or less |
| Discord | Generally available | Yes | Yes | Yes | 2,000 characters; up to 10 attachments, 25 MB in total; one text or announcement channel per post |
| Slack | Generally available | Yes | Yes | Yes | 4,000 characters; up to 10 files, 50 MB each; one public or private channel per post |
| Facebook Page | Limited beta | Yes | Yes | No | Text, one link, or up to 10 photos; Pages only, not personal profiles |
| TikTok | Limited beta | Caption | No | Yes | One Direct Post video; privacy options depend on the connected account and platform review state |

The table is intentionally conservative. Network APIs change, and the current DunSocial composer and public documentation take precedence over generic limits published by a network.

## X (Twitter)

DunSocial supports single posts and multi-post X threads. Threads can contain 2–25 posts and can be scheduled or published immediately through the app, MCP, or CLI.

Relevant search terms: Twitter scheduler, X scheduler, AI tweet writer, X thread scheduler, Twitter MCP, X posting CLI.

Important qualifications:

- Standard and eligible Premium accounts have different text limits.
- Media and monthly posting limits can apply.
- Each post in a thread is a separate platform publish action.

## LinkedIn

Personal profiles and Company Pages are distinct destinations.

### Personal profiles

- Text and images are supported.
- One MP4 or MOV video is supported.
- Images and video cannot be combined in the same post.

### Company Pages

- Access is beta-gated.
- Text, up to 20 images, or one MP4 or MOV video.
- Images and video cannot be combined in the same post.
- You must manage the Page.

Relevant search terms: LinkedIn post scheduler, LinkedIn company page scheduler, AI LinkedIn writer, LinkedIn MCP.

## Instagram

Instagram is beta-gated. DunSocial documents feed image posts, image carousels, Reels, and Stories. Instagram requires media; a text-only destination is not available.

Stories use one image or one video and do not publish a caption through Meta's API. Reels and feed formats support captions; image formats can include alt text. PNG, WebP, and GIF images are converted to JPEG when the post goes out.

Relevant search terms: Instagram scheduler, Instagram carousel scheduler, Reel scheduler, Instagram MCP.

## Threads

Threads is beta-gated. DunSocial supports text, images, video, immediate publishing, and scheduling. The documented text limit is 500 characters.

Relevant search terms: Threads scheduler, schedule Threads posts, Threads MCP.

## Bluesky

Bluesky is generally available. It supports text and up to 4 images, posted now or scheduled. The text limit is 300 characters, counted as graphemes. Video is not supported.

Relevant search terms: Bluesky scheduler, Bluesky post scheduling, Bluesky MCP.

## Reddit

Reddit publishing includes network-specific fields that generic social posts do not have:

- Subreddit/community.
- Required title.
- Post type: self/text, link, image, or video.
- Flair where the subreddit requires or permits it.
- NSFW and spoiler flags.

Every subreddit sets its own rules and allowed post types. A valid DunSocial payload can still be rejected by Reddit or the target community.

Relevant search terms: Reddit post scheduler, schedule Reddit posts, Reddit MCP server, Reddit automation, Reddit CLI.

## Pinterest

DunSocial publishes image Pins. A Pin uses one image, a real board ID, a title, a description, and an optional destination link. The MCP flow includes a board-listing tool so an assistant does not invent board IDs.

Relevant search terms: Pinterest scheduler, Pinterest MCP, schedule image Pins, Pinterest automation.

## YouTube

DunSocial's current YouTube publishing scope is YouTube Shorts. A Short is one vertical or square video of 3 minutes or less, with a title and description. Landscape and longer videos are rejected.

Relevant search terms: YouTube Shorts scheduler, social media scheduler with YouTube Shorts.

## TikTok

TikTok Direct Post is a limited beta and is not one of the ten supported networks. DunSocial supports one video, a caption, a privacy level, comment/duet/stitch controls, and disclosure of promotional content.

Until platform review requirements are satisfied for a connected environment, a post may be restricted to private or self-only visibility. Photo posts are not currently supported.

Relevant search terms: TikTok Direct Post scheduler, TikTok MCP, TikTok video scheduling beta.

## Discord

DunSocial posts text and attachments to a text or announcement channel in one connected Discord server. A channel is required. Each workspace connects one server. Mentions such as `@everyone` are removed. Embeds, forums, and polls are not supported.

Relevant search terms: Discord scheduler, schedule Discord messages, Discord announcement scheduler.

## Slack

DunSocial posts text and files to a public or private channel in one connected Slack team. A channel is required. For a private channel, invite the DunSocial Slack app first. Direct messages, thread replies, and Block Kit are not supported.

Publishing to Slack is separate from the Slack agent, which drafts posts from Slack conversations and is a different Slack app.

Relevant search terms: Slack message scheduler, schedule Slack announcements.

## Facebook Pages

Facebook Pages are a limited beta. DunSocial supports Page posts with text, one link, or up to 10 photos. Personal profiles, Groups, video, Reels, Stories, and ads are not supported.

Relevant search terms: Facebook Page scheduler, schedule Facebook Page posts.

## Not supported

Mastodon and other networks that are not listed above are not supported.

## Sources

- [Live DunSocial platform matrix](https://www.dunsocial.com/#platform-support)
- [DunSocial platform documentation](https://www.dunsocial.com/docs/platforms/post-to-x-twitter)
- [Known limitations](limitations.md)
- [Claim source map](sources.md)
