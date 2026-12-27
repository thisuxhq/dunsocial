# DunSocial mobile app

Last verified: **2026-12-27**

DunSocial has a native Android app on [Google Play](https://www.dunsocial.com/mobile), connected to the same DunSocial account and workspaces as the web product.

The mobile client is intended for mobile access to core DunSocial resources and workflows, including workspaces, connected accounts, posts, drafts, media, memory, AI-assisted content, and analytics where available. There is no iPhone app in the App Store yet; the web app works in a phone browser.

## Shared workspace model

Mobile content is not a separate copy. It uses the same workspace concepts as the web app, MCP, CLI, and API:

- Workspaces and roles.
- Connected social accounts.
- Drafts and posts.
- Media assets.
- AI Memory collections.
- Publishing and synchronization state.

## Offline-aware behavior

The Android implementation includes local entities and synchronization state for major workspace resources. This supports an offline-aware experience, but the final publish action still depends on network access and the connected social platform.

Do not describe offline composition as guaranteed offline publishing.

## Where to learn more

- [DunSocial on Google Play](https://www.dunsocial.com/mobile)
- [Product overview](product-overview.md)
- [Scheduling and publishing](scheduling-and-publishing.md)
