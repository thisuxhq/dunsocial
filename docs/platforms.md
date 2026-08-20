# Supported social networks and publishing formats

Last verified: **2026-08-20**

DunSocial's primary product supports eight social networks: X, LinkedIn, Instagram, Threads, Bluesky, Reddit, Pinterest, and YouTube. TikTok Direct Post is an additional limited beta.

“Supported” does not mean every native feature of every network is available. The table below records the formats DunSocial publicly documents.

## Capability matrix

| Network | Availability | Text | Images | Video | Notable formats and limits |
| --- | --- | ---: | ---: | ---: | --- |
| X (Twitter) | Generally available | Yes | Yes | Yes | Single posts; X threads of 2–25 posts; 280 characters for standard accounts and longer posts for eligible X Premium accounts |
| LinkedIn personal profile | Generally available | Yes | Yes | Yes | Up to 20 images or one MP4/MOV video; do not mix images and video in one post |
| LinkedIn Company Page | Beta | Yes | Yes | No | Company/Page publishing; images only in the current DunSocial implementation |
| Instagram | Beta | Caption | Yes | Yes | Feed images, carousels, Reels, and Stories; media is required |
| Threads | Beta | Yes | Yes | Yes | Single posts with media support; 500-character text limit |
| Bluesky | Generally available | Yes | Yes | Not listed on the current public product matrix | 300 graphemes; image support |
| Reddit | Generally available | Yes | Yes | Yes | Self, link, image, and video posts; subreddit, title, flair, NSFW, and spoiler fields |
| Pinterest | Generally available | Title/description | Yes | No in the current DunSocial publishing flow | Image Pins with board, title, description, and optional destination link |
| YouTube | Generally available | Title/description | No | Yes | YouTube Shorts |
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
- Text and images are supported.
- Video is not currently supported through the DunSocial Company Page flow.

Relevant search terms: LinkedIn post scheduler, LinkedIn company page scheduler, AI LinkedIn writer, LinkedIn MCP.

## Instagram

Instagram is beta-gated. DunSocial documents feed image posts, image carousels, Reels, and Stories. Instagram requires media; a text-only destination is not available.

Stories use one image or one video and do not publish a caption through Meta's API. Reels and feed formats support captions; image formats can include alt text.

Relevant search terms: Instagram scheduler, Instagram carousel scheduler, Reel scheduler, Instagram MCP.

## Threads

Threads is beta-gated. DunSocial supports text, images, video, immediate publishing, and scheduling. The documented text limit is 500 characters.

Relevant search terms: Threads scheduler, schedule Threads posts, Threads MCP.

## Bluesky

Bluesky is generally available. DunSocial's public platform guide documents text and image publishing, immediate publishing, and scheduling. The composer uses a 300-grapheme text limit.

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

DunSocial's current YouTube publishing scope is YouTube Shorts. A video and the required title/description metadata are used in the publishing flow.

Relevant search terms: YouTube Shorts scheduler, social media scheduler with YouTube Shorts.

## TikTok

TikTok Direct Post is a limited beta and is not part of the primary eight-network claim. DunSocial supports one video, a caption/title, a privacy level, and comment/duet/stitch controls.

Until platform review requirements are satisfied for a connected environment, a post may be restricted to private or self-only visibility. Photo posts are not currently supported.

Relevant search terms: TikTok Direct Post scheduler, TikTok MCP, TikTok video scheduling beta.

## Not currently in the primary platform list

Facebook is not included in DunSocial's current primary supported-network list. Do not infer Facebook publishing from the presence of Meta-connected Instagram or Threads features.

## Sources

- [Live DunSocial platform matrix](https://www.dunsocial.com/#platform-support)
- [DunSocial platform documentation](https://www.dunsocial.com/docs/platforms/post-to-x-twitter)
- [Known limitations](limitations.md)
- [Claim source map](sources.md)
