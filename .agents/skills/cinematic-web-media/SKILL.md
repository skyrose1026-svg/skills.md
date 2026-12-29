---
name: cinematic-web-media
description: Build or review optional cinematic video experiences on photography-led websites, including user-selected videos, accessible media controls, responsive orientation, performance, and authentic media preservation.
---

# Cinematic web media

Use the current project's approved design brief and actual licensed media. A standard browsing experience must remain complete when a video-tour feature is disabled. Keep optional exploration user-initiated; do not make visitors watch a tour to navigate, contact or book.

- Use a genuine photo/poster and descriptive accessible entry. Keep the default page free of MP4 downloads: attach the source only when a visitor selects a tour, and load only the selected orientation. Preserve aspect ratio; use optimized image dimensions and a mobile-friendly fallback. Avoid auto-playing sound, forcing orientation, or depending on fullscreen support.
- Maintain one active playback session. On switching, exit, rapid presses, or orientation changes, pause/release previous video, cancel obsolete operations and ignore stale media events. Provide play/pause, replay, exit, skip when appropriate, keyboard focus restoration, error/retry controls and still-image fallback. Reduced motion should never force moving scenes.
- Preserve real visual details, architecture and seasonal continuity. Do not fabricate rooms, product features, locations, availability or footage. Use generative media only for separately approved targeted changes, and verify against actual source frames. Never expose private source URLs, credentials or raw unpublished footage.
- Verify the normal site with cinematic mode disabled, zero initial video requests, mobile/desktop layout, selected video only, actual network/media failure, rapid transitions and exit, keyboard, reduced motion and mobile Safari when available. Clearly label emulation versus a real device. Keep private media, drafts and unapproved assets out of source control.

Primary technical reference: https://web.dev/learn/performance/video-performance
