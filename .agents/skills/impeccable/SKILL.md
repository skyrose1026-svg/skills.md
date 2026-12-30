---
name: impeccable
description: Improve or critique a frontend's visual craft, hierarchy, layout, typography, color, motion, UX copy and responsive behavior while preserving the approved brand and scope.
---

# Impeccable — standalone design critique and polish

Use for visual quality work, not backend-only changes. Read the project's AGENTS.md, brand brief, DESIGN.md if present, and relevant screens. Decide whether this is a refinement (preserve the existing visual identity and functionality) or an expressly requested redesign.

1. Identify the surface's primary job: persuade a visitor, support an operational task, communicate information, or immerse a visitor in a visual experience. Pick a distinct, evidence-backed visual direction only for new work or an approved redesign. Keep business facts and imagery authentic.
2. Capture the current page at representative desktop and mobile sizes before changing it. If a browser is unavailable, inspect the available code and label findings as unverified. For new work, use an approved mockup or references before writing implementation.
3. Prioritize the most visible problems: unclear hierarchy, typography without contrast or rhythm, inconsistent alignment/gutters, repetitive generic card grids, decorative UI labels, unrelated accent colors, unnecessary blur or gradients, fake metrics, unresolved real content, and interaction clutter. Treat these as design risks, not unconditional bans: a purposeful existing visual language takes precedence.
4. Choose a targeted improvement pass: critique (evidence and priorities only), typeset (type hierarchy and readable measures), layout (space/alignment/section rhythm), colorize (semantic color and contrast), distill (remove redundant decoration), animate (purposeful motion and reduced-motion alternative), polish (small refinements; never a concealed redesign).
5. For implementation, make the smallest coherent changes, keeping navigation, data and business logic intact. Prefer real project assets and properly licensed fonts/icons; avoid introducing libraries or external requests just for visual effects.
6. Re-render and compare with the reference and baseline. Inspect actual desktop and narrow mobile layouts, keyboard focus, readable contrast (WCAG AA as baseline), long text, empty/loading/error/disabled states where relevant, touch interaction and reduced-motion support. Run existing tests and report changed files, concrete visual improvements, screenshots if available, and remaining issues.

Use existing browser/Playwright or screenshot capabilities. No upstream executable, telemetry, installer, local server, agent delegation or network update is required or included. Do not auto-run optional tools. For a feedback-only request, do not edit code. See SOURCE.md.
