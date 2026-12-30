---
name: frontend-app-builder
description: Build a polished frontend or redesign from an approved visual concept and compare the real rendered implementation against that concept at representative viewport sizes.
---

# Frontend App Builder — concept-to-code fidelity

Apply to new visually driven pages, websites, dashboards or a requested redesign, not a small fix unrelated to design. Respect the repository's framework and constraints.

## Define the reference before coding
- Read the user's brief, real brand material and current site if applicable. If the user requests concept review, generate or assemble visual options using available approved tools, show them, and wait for the selected direction. Prefer an existing accepted screenshot/mockup when supplied. Image generation is optional and must not invent factual product or client imagery.
- Inspect the reference at readable scale. Make a concrete inventory of sections, exact approved copy, navigation and action labels, content hierarchy, color values and intended roles, type scale, grid, spacing, media crop and overlays, controls, responsive changes and functional states. Record uncertainty explicitly. Where helpful, use DESIGN.md as the durable source of truth.
- Identify reusable components and consistent styling primitives, but retain the actual visual composition. Don't replace open layouts with unrequested card grids, insert generic eyebrows or fake proof, or invent features/copy not in the brief. Never force a framework migration.

## Implement and compare
- Implement section by section in the existing stack. Build genuine controls and flows; use clearly labeled demo data where a backend is not connected. Separate visual presentation, reusable components and business logic.
- At the corresponding viewport, capture the actual page with an existing browser or test runner. Compare the rendered page against the approved reference at least for composition, typography, color, spacing, media framing, copy and controls. Correct material drift rather than merely describing it. Check desktop and mobile, navigation, state transitions, accessibility, reduced motion and overflow.
- If the visual concept omitted downstream states, extend the same design language while preserving functionality. No guesses at client facts or production credentials. No additional subscriptions, new packages, or publication without authorization.
- Final report: reference used, tested sizes, five or more specific visual comparison points, test results and intentional deviations; be honest about unavailable tools or unresolved differences. A screenshot is not proof that a real workflow works.

Standalone edition: works with existing design, image and browser tools; no bundled provider setup, sibling plugins, deployment or asset-generation service required. See SOURCE.md.
