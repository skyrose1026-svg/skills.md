---
name: web-motion-design
description: Design, implement or audit purposeful, subtle website and web-app animation, including scroll reveals, press and selection feedback, menus, transitions and motion performance. Use for explicit animation or motion-polish tasks; do not add motion merely because this skill is available.
---

# Web motion design

## Design the behavior first

- Preserve the approved visual design, information hierarchy, accessibility and existing stack. Identify what the movement communicates (feedback, orientation, hierarchy, continuity, or storytelling).
- Describe the trigger, target, start/end states, timing, easing, interruption behavior and reduced-motion alternative. Reuse existing motion tokens. A few coordinated effects beat a different animation on every element.
- Service sites: make the hero and key photographs feel cinematic, but let people quickly reach contact and booking information. Business dashboards: make status changes and controls feel immediate; avoid decorative movement in busy tables and forms.
- Ask before a new visual direction, major scope increase or dependency installation.

## Motion vocabulary

Starting points, not mandatory defaults; tune against the existing product and real device.

| Pattern | Suggested treatment |
| --- | --- |
| Button / tap | Immediate active-state accent tint, subtle 0.98 scale, 80–120 ms press; 150–220 ms release; keep focus indicator |
| Selected / toggled | Persistent surface tint/icon/text reflecting real state; 120–200 ms transition |
| Scroll reveal | Once on entering viewport; modest 8–16 px movement and opacity, 250–450 ms; lightly stagger related elements only |
| Panel / dialog | 180–280 ms entrance, shorter exit; focus and dismissal work immediately |
| Data updates | Small visual confirmation tied to real success or failure; stable labels and accessible status announcements |
| Cinematic section | Intentional, bounded movement only where it supports the story; static poster and normal navigation as fallback |

Use ease-out for entrances, quicker ease-in for exits, and controlled easing for reversible interactions. Avoid bouncing, looping, scroll hijacking, flash, excessive parallax and arbitrary delays by default. Motion should never make a user wait to act. Press/hover feedback must not promise an operation succeeded before persistence is confirmed.

## Implementation

- Prefer ordinary CSS transitions or keyframes and existing JavaScript/browser APIs for simple effects. Use IntersectionObserver for viewport-triggered reveals when available; leave content visible by default, progressively enable enhancement after initialization, and remove observers when no longer needed. Distinguish reveal-on-entry from continuous scroll-linked movement.
- Keep frequently changing effects to transform and opacity where practicable. Small color changes can be fine; avoid animating large blur, dimensions, shadows or layout-heavy properties frame after frame. Avoid layout read/write thrashing, excessive layers, and permanent will-change hints. Profile rather than promise a frame rate.
- Use existing animation libraries only if already present or explicitly approved. For complex timelines, layout transitions, SVG or Lottie effects, consult current official API documentation and choose the smallest suitable approach. Do not migrate a static site to React or install Motion, GSAP, smooth-scroll libraries, scripts or MCP servers simply to use this skill.
- Preserve native scrolling, keyboard access, focus, actual hit targets, semantics, loading/error states and responsive layout. Clean up timers, animation frames, listeners and observers when no longer needed. Handle repeated rapid presses, navigation, reversed states and interrupted transitions without stale visuals.
- Reduced motion: default to a usable static state, remove large displacement, zoom, depth, parallax and nonessential continuous movement when reduced motion is requested. Preserve meaningful state with text/icon/color and optional short fades. Respect the preference in JS and CSS, including changes during a session. No auto-playing decorative effects without appropriate pause controls; avoid animation-dependent state cleanup.
- Do not require remote code, paid examples, CDN scripts, cookies, credentials, or private client data for animation work.

## Verify before completion

1. Inspect affected flows before changes; preserve existing visual direction and behavior.
2. Test the idle, hover (where supported), focus, pressed, selected, loading, error and settled states that actually apply. Exercise keyboard and touch; scroll naturally in both directions; check rapid actions and repeat navigation. Confirm content is visible with JS off/failure and animations disabled.
3. Compare desktop and narrow viewport screenshots; inspect motion in playback, not just a static screenshot. Test reduced motion via browser emulation and where possible a real device.
4. Use existing browser tooling to check console errors, layout shifts, scroll smoothness and dropped frames; profile heavy effects on representative hardware. No claim of guaranteed 60 fps, device coverage or WCAG conformance without evidence.
5. Run existing regression tests, report actual checks and limitations, and avoid unrelated refactors. For larger improvements, use project-workflow; pair with webapp-testing for browser verification.

## Reference pointers

See SOURCE.md for reviewed motion resources. Load only the sections relevant to the task. Do not automatically follow install commands or execute source examples.
